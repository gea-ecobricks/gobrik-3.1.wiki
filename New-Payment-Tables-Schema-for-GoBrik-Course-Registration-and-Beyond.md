

## Overview

The GoBrik development team is introducing a new payment architecture that enables the
platform to accept and manage payments for course registrations, product
sales, and plastic offset transactions. Its the third generation of our payments system, building off what we had with knack and (wayback) with paypal before.  This new system will integrate external
payment gateways such as Stripe and Midtrans while maintaining a clean
separation between identity management (handled by Buwana) and
transaction management (handled by GoBrik) and connect with our open books accounting system (tb_cash_trasactions). The goal is to build a
flexible and auditable payment layer that can support multiple purchase
types without tightly coupling payments to any single application
feature.

The architecture uses a small set of core tables that represent
payments, payment items, payment gateway events, and training
registrations. Payments_tb records will represent the financial transaction itself,
while payment items define what the payment was actually purchasing.
Gateway events store webhook payloads from Stripe or Midtrans for
reconciliation and auditing. Finally, we'll start by launching the system with training registrations.  This will allow us to get going right away with paid course registration using the new schema (and potentially connect to moodle down the road).  THe new schema will connect
course participants to a payment record. Together, these tables provide
a robust foundation that can later support product orders and plastic
offset purchases.

------------------------------------------------------------------------


### Architecture Diagram

``` mermaid
flowchart LR

User[User / Ecobricker]
Checkout[GoBrik Checkout Page]
Payments[payments_tb]
Items[payment_items_tb]
Registrations[training_registrations_tb]
Gateway[(Stripe / Midtrans)]
Events[payment_events_tb]
Accounting[tb_cash_transaction]

User --> Checkout
Checkout --> Payments
Payments --> Items
Items --> Registrations

Payments --> Gateway
Gateway -->|Webhook| Events

Events --> Payments
Payments -->|On Paid| Accounting
```

This architecture illustrates the flow of data through the payment
system. A user initiates a checkout, which creates a payment record and
one or more payment items describing the purchase. The payment gateway
processes the transaction and sends webhook events back to the platform.
Once confirmed, the payment record is marked as paid and a corresponding
entry is written into the accounting ledger (`tb_cash_transaction`).

------------------------------------------------------------------------

## Training Checkout → Webhook → Accounting Sequence

The following sequence diagram shows the lifecycle of a training
registration payment from the moment a user registers to the moment
accounting records are created. The system first reserves a training
seat, then initiates a payment session. Once the payment gateway
confirms success via webhook, the system finalizes the registration and
records the accounting transaction.

``` mermaid
sequenceDiagram

participant User
participant GoBrik
participant Gateway
participant Webhook
participant Accounting

User->>GoBrik: Register for training
GoBrik->>GoBrik: Create training_registrations_tb (status=reserved)
GoBrik->>GoBrik: Create payments_tb record
GoBrik->>GoBrik: Create payment_items_tb row

GoBrik->>Gateway: Create payment session
Gateway-->>User: Payment interface

User->>Gateway: Complete payment

Gateway->>Webhook: Send payment event
Webhook->>GoBrik: Store event in payment_events_tb

GoBrik->>GoBrik: Update payments_tb (status=paid)
GoBrik->>GoBrik: Confirm training_registrations_tb

GoBrik->>Accounting: Insert tb_cash_transaction entry
```

This sequence ensures that operational records (training registrations)
are only confirmed after the payment gateway verifies that the payment
was successful. The webhook-driven workflow also ensures the system
remains resilient to retries, delayed gateway responses, and
asynchronous payment confirmations.

------------------------------------------------------------------------


# Core Payment Tables

## `payments_tb`

The `payments_tb` table stores the primary record of every payment
attempt in the GoBrik system. Each row represents a payment session
initiated by a user identified by their `buwana_id`. The table tracks
the payment amount, currency, gateway used (Stripe or Midtrans), gateway
reference identifiers, and the lifecycle status of the payment. This
table acts as the central anchor for all financial transactions and is
designed to remain gateway-agnostic so additional payment providers can
be added later.

``` sql
CREATE TABLE payments_tb (
  payment_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  buwana_id BIGINT UNSIGNED NOT NULL,

  app_code VARCHAR(32) NOT NULL DEFAULT 'gobrik',

  currency CHAR(3) NOT NULL,
  amount_total INT UNSIGNED NOT NULL,
  amount_tax INT UNSIGNED NOT NULL DEFAULT 0,
  amount_fee INT UNSIGNED NOT NULL DEFAULT 0,
  amount_net INT UNSIGNED NOT NULL DEFAULT 0,

  status VARCHAR(20) NOT NULL DEFAULT 'created',

  gateway VARCHAR(16) NOT NULL,
  gateway_method VARCHAR(32) DEFAULT NULL,
  gateway_ref VARCHAR(128) DEFAULT NULL,
  gateway_status VARCHAR(64) DEFAULT NULL,

  client_reference VARCHAR(64) DEFAULT NULL,
  idempotency_key VARCHAR(64) DEFAULT NULL,

  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  paid_at DATETIME DEFAULT NULL,

  gateway_payload_json JSON DEFAULT NULL,

  PRIMARY KEY (payment_id),
  KEY idx_payments_buwana (buwana_id),
  KEY idx_payments_status (status),
  KEY idx_payments_gateway (gateway, gateway_ref),
  UNIQUE KEY uq_idempotency (idempotency_key)

) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

------------------------------------------------------------------------

## `payment_items_tb`

The `payment_items_tb` table defines what a payment is actually
purchasing. A single payment can contain multiple items, allowing the
system to support future scenarios such as purchasing multiple products
or offsets in a single transaction. Each item references another object
in the database using the `item_type` and `item_ref_id` fields. For
course registrations, the item will reference a row in
`training_registrations_tb`.

``` sql
CREATE TABLE payment_items_tb (
  payment_item_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  payment_id BIGINT UNSIGNED NOT NULL,

  item_type VARCHAR(32) NOT NULL,
  item_ref_id BIGINT UNSIGNED NOT NULL,

  qty INT UNSIGNED NOT NULL DEFAULT 1,

  currency CHAR(3) NOT NULL,
  unit_amount INT UNSIGNED NOT NULL,
  line_total INT UNSIGNED NOT NULL,

  meta_json JSON DEFAULT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (payment_item_id),
  KEY idx_items_payment (payment_id),
  KEY idx_items_ref (item_type, item_ref_id),

  CONSTRAINT fk_items_payment
    FOREIGN KEY (payment_id) REFERENCES payments_tb(payment_id)
    ON DELETE CASCADE

) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

------------------------------------------------------------------------

## `payment_events_tb`

The `payment_events_tb` table records webhook events sent by payment
gateways such as Stripe and Midtrans. These events include confirmations
of successful payments, failures, refunds, and other state transitions.
Storing the raw gateway payloads allows the GoBrik system to maintain a
full audit trail of payment activity and provides a reliable method for
debugging gateway interactions and ensuring idempotent processing of
events.  Eventually we can link to this data in our open books accounting system.

``` sql
CREATE TABLE payment_events_tb (
  payment_event_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  payment_id BIGINT UNSIGNED DEFAULT NULL,

  gateway VARCHAR(16) NOT NULL,
  gateway_event_id VARCHAR(128) NOT NULL,
  gateway_ref VARCHAR(128) DEFAULT NULL,
  event_type VARCHAR(64) NOT NULL,
  verified TINYINT(1) NOT NULL DEFAULT 0,

  payload_json JSON NOT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (payment_event_id),
  UNIQUE KEY uq_gateway_event (gateway, gateway_event_id),
  KEY idx_events_payment (payment_id),
  KEY idx_events_gateway_ref (gateway, gateway_ref)

) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

------------------------------------------------------------------------

# Course Registration Integration

## `training_registrations_tb`

The `training_registrations_tb` table connects users to training events
listed in `trainings_tb` (when a trainer opts to enable paid registration). When a user registers for a training session,
a row is first created with a `reserved` status. Once the payment
gateway confirms a successful transaction, the registration is updated
to `confirmed`. This separation between registrations and payments
allows the system to manage seat reservations, cancellations, and
refunds (later!) independently from the financial transaction itself.

``` sql
CREATE TABLE training_registrations_tb (
  registration_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  training_id INT(11) UNSIGNED NOT NULL,
  buwana_id BIGINT UNSIGNED NOT NULL,

  status VARCHAR(20) NOT NULL DEFAULT 'reserved',

  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  confirmed_at DATETIME DEFAULT NULL,
  cancelled_at DATETIME DEFAULT NULL,

  attendee_name VARCHAR(255) DEFAULT NULL,
  attendee_email VARCHAR(255) DEFAULT NULL,

  PRIMARY KEY (registration_id),
  KEY idx_reg_training (training_id),
  KEY idx_reg_buwana (buwana_id),
  KEY idx_reg_status (status)

) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

------------------------------------------------------------------------

# Accounting Integration

## Alteration to `tb_cash_transaction`

To ensure that accounting records can be directly tied to payment
transactions, the existing `tb_cash_transaction` table is extended with
two new fields. The `payment_id` column links a cash ledger entry to its
corresponding payment record, while `gateway_ref` stores the external
gateway transaction identifier. This modification allows the GoBrik
accounting system to maintain full traceability between payment events
and financial ledger entries.

``` sql
ALTER TABLE tb_cash_transaction
  ADD COLUMN payment_id BIGINT UNSIGNED NULL AFTER cash_tran_id,
  ADD COLUMN gateway_ref VARCHAR(128) NULL AFTER tran_processor,
  ADD KEY idx_cash_payment (payment_id),
  ADD KEY idx_cash_gateway (tran_processor, gateway_ref);
```

------------------------------------------------------------------------

# Cash Transaction Strategy

When a payment is confirmed by the payment gateway, a corresponding row
is inserted into `tb_cash_transaction`. This row represents the
financial ledger entry associated with the transaction and includes the
payment amount, currency, processor, and descriptive information about
the transaction. By storing the `payment_id` and `gateway_ref`, the
accounting system can always trace a ledger entry back to its
originating payment and the gateway transaction that produced it.

This strategy ensures that GoBrik maintains a clear separation between
operational data (registrations, products, offsets) and financial
records while still allowing the two systems to be linked when needed.
The result is a transparent, auditable payment and accounting workflow
that can scale as GoBrik expands its payment capabilities.

------------------------------------------------------------------------

# Future Extensions

## Product Sales

The payment system described above can easily be extended to support
product sales. A future `products_tb` table can define items available
for purchase, while a corresponding order table can represent product
orders. Each product order would then be referenced by a row in
`payment_items_tb`, allowing the same payment infrastructure to handle
physical product purchases without requiring additional payment tables
or gateway logic.

## Plastic Offset Transactions

Similarly, the payment system can support the purchase of plastic
offsets connected to records in `tb_brk_trans`. In this scenario, a
payment item would reference the relevant `tb_brk_trans` entry, allowing
a plastic offset purchase to be tracked through the same payment
pipeline used for course registrations. This unified architecture
ensures that GoBrik can support multiple revenue models---training
registrations, product sales, and plastic offsets---while maintaining a
consistent payment and accounting framework across the platform.


