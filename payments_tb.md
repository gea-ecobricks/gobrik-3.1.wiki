# Payments & Cash Transactions

## The Understaking

We're setting up our new Course registration flow on GoBrik.  In so doing we need to connect up to the Stripe and Midtrans payment processing APIs.  Stripe for international payments.  Midtrans for Indonesian payments (and maybe in the near future at UK processor?).  Our new payments_tb must not only work with the specs for these APIs, it must also connect with the GEA's open books system-- and our long established cash_trans_tb which underlies it.

Whereas the cash_trans records will be an archive of stamped bills and receipts for accounting, the payments records is what the actual setup and processing of a payment for a GEA product, service, offset, training, etc. will interface with.

## Uses
The primary use of payments will be:
* Registrations for GEA courses
* Sale of GEA products
* Sale of other courses and products by trainers in a marketplace (possibly?)
* Sale of AES offsets


## GoBrik Table Connections

### Primary

In addition, the payments_tb must connect to several of our existing GoBrik tables.  Like:

* Ecobricker
* Cash Transactions
* Ecobricks (maybe for ecobrick exchanges later?)
* Projects (maybe? but probabbly not)
* Trainings (for sure)
* Brikcoin transactions (for AES offsetting?)

### Secondary 

Connections to Global Buwana Tables:

* Buwana_id?
* Continents
* Countries
* Bioregion
* COmmunities?


## Base modal:

```sql

CREATE TABLE `payments_tb` (
  `payment_id` bigint unsigned NOT NULL AUTO_INCREMENT,
  `user_id` int NOT NULL,
  `subscription_id` bigint unsigned DEFAULT NULL,
  `plan_id` bigint unsigned DEFAULT NULL,
  `gateway` enum('stripe', 'midtrans', 'manual', 'coupon') COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'manual',
  `gateway_payment_id` varchar(255) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `amount_cents` int unsigned NOT NULL DEFAULT '0',
  `currency` char(3) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'USD',
  `status` enum(
    'pending',
    'succeeded',
    'failed',
    'refunded',
    'cancelled'
  ) COLLATE utf8mb4_unicode_ci NOT NULL DEFAULT 'pending',
  `receipt_url` varchar(512) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `coupon_code` varchar(64) COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `created_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  `confirmed_at` datetime DEFAULT NULL,
  `updated_at` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`payment_id`),
  KEY `user_id` (`user_id`),
  KEY `subscription_id` (`subscription_id`),
  KEY `plan_id` (`plan_id`),
  CONSTRAINT `payments_tb_ibfk_1` FOREIGN KEY (`user_id`) REFERENCES `users_tb` (`buwana_id`) ON DELETE CASCADE,
  CONSTRAINT `payments_tb_ibfk_2` FOREIGN KEY (`subscription_id`) REFERENCES `user_subscriptions_tb` (`subscription_id`) ON DELETE SET NULL,
  CONSTRAINT `payments_tb_ibfk_3` FOREIGN KEY (`plan_id`) REFERENCES `plans_tb` (`plan_id`) ON DELETE SET NULL
) ENGINE = InnoDB DEFAULT CHARSET = utf8mb4 COLLATE = utf8mb4_unicode_ci

```

## Historical Tables

```sql

CREATE TABLE `cash_transactions_tb` (
  `cash_tran_id` int(11) NOT NULL AUTO_INCREMENT,
  `sender_ecobricker` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `datetime_sent_ts` datetime DEFAULT NULL,
  `type_of_transaction` varchar(40) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `tran_name_desc` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `native_ccy_amt` decimal(20,2) DEFAULT NULL,
  `currency_code` char(3) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `native_ccy_amt_display` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `exchange_ratio` float DEFAULT NULL,
  `usd_amount` decimal(20,2) DEFAULT NULL,
  `idr_amount` int(20) DEFAULT NULL,
  `product` varchar(250) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `product_cost` decimal(10,2) DEFAULT NULL,
  `transaction_date_dt` date DEFAULT NULL,
  `shipping_cost` decimal(10,2) DEFAULT NULL,
  `shipping_cost_+ccy_display` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `total_product_cost_+ccy_display` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `receiving_gea_acct` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `sender_for_display` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `receiver_for_display` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `receiver_gea_account` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `expense_vendor` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `purchase_method` varchar(30) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `recurring_trans_period` varchar(15) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `expense_accounting_type` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `revenue_accounting_type` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `tran_processor` varchar(50) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `connected_brk_tran_name` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `aes_to_usd_rate` float DEFAULT NULL,
  `aes_plastic_offset_purchase_kg` decimal(10,2) DEFAULT NULL,
  `usd_payment_for_aes` decimal(20,2) DEFAULT NULL,
  `gbp_payment_for_aes` decimal(20,2) DEFAULT NULL,
  `native_conversion_of_aes` decimal(20,2) DEFAULT NULL,
  `brk_cost_of_aes_display` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `credited_catalyst` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `brikcoins_purchased_display` varchar(20) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `usd_paid_for_brk_+ccy_display` varchar(30) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `connected_brk_trans` varchar(100) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `paymt_record_url` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  PRIMARY KEY (`cash_tran_id`)
) ENGINE=MyISAM AUTO_INCREMENT=5934 DEFAULT CHARSET=latin1 COLLATE=latin1_swedish_ci	

```