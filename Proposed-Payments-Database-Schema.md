-- ============================================================
-- GoBrik 3P System Schema
-- Pledge, Proceed, and Pay for Trainings
-- ============================================================


-- ------------------------------------------------------------
-- payments_tb
-- Actual payment records only (not pledges)
-- ------------------------------------------------------------
CREATE TABLE IF NOT EXISTS payments_tb (
  payment_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  buwana_id BIGINT UNSIGNED NOT NULL,

  training_id INT(11) UNSIGNED DEFAULT NULL,
  pledge_id BIGINT UNSIGNED DEFAULT NULL,
  registration_id BIGINT UNSIGNED DEFAULT NULL,

  app_code VARCHAR(32) NOT NULL DEFAULT 'gobrik',
  payment_purpose VARCHAR(32) NOT NULL DEFAULT 'training_registration',

  currency CHAR(3) NOT NULL,
  amount_total INT UNSIGNED NOT NULL,      -- minor units recommended
  amount_tax   INT UNSIGNED NOT NULL DEFAULT 0,
  amount_fee   INT UNSIGNED NOT NULL DEFAULT 0,
  amount_net   INT UNSIGNED NOT NULL DEFAULT 0,

  status VARCHAR(20) NOT NULL DEFAULT 'created',
  -- Suggested values:
  -- 'created', 'pending', 'paid', 'failed', 'expired', 'cancelled', 'refunded'

  gateway VARCHAR(16) NOT NULL,            -- 'stripe' | 'midtrans'
  gateway_method VARCHAR(32) DEFAULT NULL,
  gateway_ref VARCHAR(128) DEFAULT NULL,
  gateway_status VARCHAR(64) DEFAULT NULL,

  client_reference VARCHAR(64) DEFAULT NULL,
  idempotency_key VARCHAR(64) DEFAULT NULL,

  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  payment_requested_at DATETIME DEFAULT NULL,
  expires_at DATETIME DEFAULT NULL,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  paid_at DATETIME DEFAULT NULL,

  gateway_payload_json JSON DEFAULT NULL,

  PRIMARY KEY (payment_id),

  KEY idx_payments_buwana (buwana_id),
  KEY idx_payments_training (training_id),
  KEY idx_payments_pledge (pledge_id),
  KEY idx_payments_registration (registration_id),
  KEY idx_payments_purpose (payment_purpose),
  KEY idx_payments_status (status),
  KEY idx_payments_gateway (gateway, gateway_ref),

  UNIQUE KEY uq_idempotency (idempotency_key)

  -- Optional foreign keys later if all tables/engines/types match:
  -- ,CONSTRAINT fk_payments_pledge
  --   FOREIGN KEY (pledge_id) REFERENCES training_pledges_tb(pledge_id)
  --   ON DELETE SET NULL
  -- ,CONSTRAINT fk_payments_registration
  --   FOREIGN KEY (registration_id) REFERENCES training_registrations_tb(registration_id)
  --   ON DELETE SET NULL

  -- NOTE:
  -- Not adding UNIQUE(gateway, gateway_ref) day-1 because some flows create
  -- rows before the gateway reference exists.
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


-- ------------------------------------------------------------
-- payment_items_tb
-- Line items for each actual payment
-- ------------------------------------------------------------
CREATE TABLE IF NOT EXISTS payment_items_tb (
  payment_item_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  payment_id BIGINT UNSIGNED NOT NULL,

  item_type VARCHAR(32) NOT NULL,
  -- Suggested day-1:
  -- 'training_registration'

  item_ref_id BIGINT UNSIGNED NOT NULL,
  -- For training payments: registration_id

  qty INT UNSIGNED NOT NULL DEFAULT 1,

  currency CHAR(3) NOT NULL,
  unit_amount INT UNSIGNED NOT NULL,
  line_total  INT UNSIGNED NOT NULL,

  meta_json JSON DEFAULT NULL,
  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,

  PRIMARY KEY (payment_item_id),
  KEY idx_items_payment (payment_id),
  KEY idx_items_ref (item_type, item_ref_id),

  CONSTRAINT fk_items_payment
    FOREIGN KEY (payment_id) REFERENCES payments_tb(payment_id)
    ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


-- ------------------------------------------------------------
-- payment_events_tb
-- Gateway webhook / event log
-- ------------------------------------------------------------
CREATE TABLE IF NOT EXISTS payment_events_tb (
  payment_event_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  payment_id BIGINT UNSIGNED DEFAULT NULL,

  gateway VARCHAR(16) NOT NULL,
  gateway_event_id VARCHAR(128) NOT NULL,
  gateway_ref VARCHAR(128) DEFAULT NULL,
  event_type VARCHAR(64) NOT NULL,
  verified TINYINT(1) NOT NULL DEFAULT 0,

  payload_json JSON NOT NULL,

  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  processed_at DATETIME DEFAULT NULL,
  processing_status VARCHAR(24) DEFAULT NULL,
  -- Suggested:
  -- 'pending', 'processed', 'ignored', 'failed'

  PRIMARY KEY (payment_event_id),
  UNIQUE KEY uq_gateway_event (gateway, gateway_event_id),
  KEY idx_events_payment (payment_id),
  KEY idx_events_gateway_ref (gateway, gateway_ref)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


-- ------------------------------------------------------------
-- training_registrations_tb
-- Enrollment state for a user in a training
-- ------------------------------------------------------------
CREATE TABLE IF NOT EXISTS training_registrations_tb (
  registration_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  training_id INT(11) UNSIGNED NOT NULL,
  buwana_id BIGINT UNSIGNED NOT NULL,
  pledge_id BIGINT UNSIGNED DEFAULT NULL,

  status VARCHAR(20) NOT NULL DEFAULT 'reserved',
  -- Suggested values:
  -- 'reserved', 'pledged', 'awaiting_payment', 'confirmed', 'cancelled', 'expired'

  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  confirmed_at DATETIME DEFAULT NULL,
  invited_to_pay_at DATETIME DEFAULT NULL,
  payment_due_at DATETIME DEFAULT NULL,
  payment_completed_at DATETIME DEFAULT NULL,
  cancelled_at DATETIME DEFAULT NULL,

  attendee_name VARCHAR(255) DEFAULT NULL,
  attendee_email VARCHAR(255) DEFAULT NULL,

  PRIMARY KEY (registration_id),
  KEY idx_reg_training (training_id),
  KEY idx_reg_buwana (buwana_id),
  KEY idx_reg_pledge (pledge_id),
  KEY idx_reg_status (status)

  -- Optional FK if tb_trainings is InnoDB and types match:
  -- ,CONSTRAINT fk_reg_training
  --   FOREIGN KEY (training_id) REFERENCES tb_trainings(training_id)
  --   ON DELETE RESTRICT
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


-- ------------------------------------------------------------
-- training_pledges_tb
-- Pledge commitments before actual payment is collected
-- ------------------------------------------------------------
CREATE TABLE IF NOT EXISTS training_pledges_tb (
  pledge_id BIGINT UNSIGNED NOT NULL AUTO_INCREMENT,
  training_id INT(11) UNSIGNED NOT NULL,
  buwana_id BIGINT UNSIGNED NOT NULL,

  pledge_currency CHAR(3) NOT NULL DEFAULT 'IDR',
  pledged_amount_idr INT UNSIGNED NOT NULL,

  display_currency VARCHAR(10) NOT NULL DEFAULT 'IDR',
  display_amount DECIMAL(12,2) DEFAULT NULL,

  suggested_amount_idr INT UNSIGNED DEFAULT NULL,

  pledge_status VARCHAR(24) NOT NULL DEFAULT 'active',
  -- Suggested values:
  -- 'active', 'invited', 'paid', 'cancelled', 'expired', 'failed'

  invited_to_pay_at DATETIME DEFAULT NULL,
  payment_due_at DATETIME DEFAULT NULL,
  payment_id BIGINT UNSIGNED DEFAULT NULL,

  confirmed_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  cancelled_at DATETIME DEFAULT NULL,
  expired_at DATETIME DEFAULT NULL,
  paid_at DATETIME DEFAULT NULL,

  note TEXT DEFAULT NULL,
  meta_json JSON DEFAULT NULL,

  created_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP,
  updated_at DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,

  PRIMARY KEY (pledge_id),
  KEY idx_training (training_id),
  KEY idx_buwana (buwana_id),
  KEY idx_status (pledge_status),
  KEY idx_training_status (training_id, pledge_status),
  KEY idx_payment_id (payment_id),

  UNIQUE KEY uq_training_user_active (training_id, buwana_id, pledge_status)

  -- Optional FK if table order / engine / types all align:
  -- ,CONSTRAINT fk_pledge_training
  --   FOREIGN KEY (training_id) REFERENCES tb_trainings(training_id)
  --   ON DELETE CASCADE
  -- ,CONSTRAINT fk_pledge_payment
  --   FOREIGN KEY (payment_id) REFERENCES payments_tb(payment_id)
  --   ON DELETE SET NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;


-- ------------------------------------------------------------
-- Alter tb_cash_transaction
-- Accounting linkage for actual money movement only
-- ------------------------------------------------------------
ALTER TABLE tb_cash_transaction
  ADD COLUMN payment_id BIGINT UNSIGNED NULL AFTER cash_tran_id,
  ADD COLUMN gateway_ref VARCHAR(128) NULL AFTER tran_processor,
  ADD KEY idx_cash_payment (payment_id),
  ADD KEY idx_cash_gateway (tran_processor, gateway_ref);