# tb_cash_trans

This is the central table behind our open books accounting system.  

| Field Name                      | Field Type     | Default Value                      | Description                                                       |
|----------------------------------|----------------|------------------------------------|-------------------------------------------------------------------|
| knack_record_id                  | char(24)       | '000000000000000000000000'         | The legacy knack unique identifier for each transaction (from Knack system).        |
| cash_tran_id                     | int(11)        | None                               | Primary key, auto-incremented ID for the cash transaction.          |
| sender_ecobricker                | varchar(50)    | NULL                               | ID or name of the user who sent money in the transaction.  This is usually the GEA but can be individual users in the case of an offset purchase.                     |
| datetime_sent_ts                 | datetime       | None                               | Timestamp for when the transaction was sent.                       |
| type_of_transaction              | varchar(40)    | None                               | Type of the transaction (e.g., deposit, withdrawal).               |
| tran_name_desc                   | varchar(255)   | NULL                               | Description or name of the transaction.                            |
| native_ccy_amt                   | decimal(20,2)  | None                               | Amount in native currency.                                         |
| currency_code                    | char(3)        | None                               | 3-letter currency code (e.g., USD, GBP).                           |
| native_ccy_amt_display           | varchar(50)    | NULL                               | Display value of the native currency amount.                       |
| exchange_ratio                   | float          | None                               | Exchange ratio for currency conversion.                            |
| usd_amount                       | decimal(20,2)  | NULL                               | Equivalent amount in USD.                                          |
| total_product_cost_incl_shipping | decimal(20,2)  | None                               | Total product cost including shipping in native currency.           |
| product                          | varchar(250)   | NULL                               | Name or type of the product.                                       |
| product_cost                     | decimal(10,2)  | NULL                               | Cost of the product.                                               |
| transaction_date_dt              | date           | None                               | Transaction date.                                                  |
| shipping_cost                    | decimal(10,2)  | NULL                               | Shipping cost.                                                     |
| shipping_cost_+ccy_display       | varchar(50)    | NULL                               | Display value of the shipping cost.                                |
| total_product_cost_+ccy_display  | varchar(100)   | NULL                               | Display value of total product cost including shipping.             |
| receiving_gea_acct               | varchar(20)    | NULL                               | Account of the receiving GEA (Global Ecobrick Alliance).           |
| sender_for_display               | varchar(50)    | NULL                               | Display name of the sender.                                        |
| receiver_for_display             | varchar(50)    | NULL                               | Display name of the receiver.                                      |
| receiver_gea_account             | varchar(20)    | NULL                               | Receiver's GEA account.                                            |
| expense_vendor                   | varchar(50)    | NULL                               | Vendor for expense transactions.                                   |
| purchase_method                  | varchar(30)    | NULL                               | Method used for the purchase.                                      |
| recurring_trans_period           | varchar(15)    | NULL                               | Recurring transaction period (if applicable).                      |
| expense_accounting_type          | varchar(50)    | NULL                               | Type of accounting used for expenses.                              |
| revenue_accounting_type          | varchar(50)    | NULL                               | Type of accounting used for revenue.                               |
| tran_processor                   | varchar(50)    | NULL                               | Processor of the transaction.                                      |
| connected_brk_tran_name          | varchar(100)   | NULL                               | Connected BRK transaction name.                                    |
| aes_to_usd_rate                  | float          | NULL                               | AES (Authenticated Ecobrick Standard) to USD conversion rate.       |
| aes_plastic_offset_purchase_kg   | decimal(10,2)  | NULL                               | Plastic offset purchase in kilograms.                              |
| usd_payment_for_aes              | decimal(20,2)  | NULL                               | USD payment made for AES.                                          |
| gbp_payment_for_aes              | decimal(20,2)  | NULL                               | GBP payment made for AES.                                          |
| native_conversion_of_aes         | decimal(20,2)  | NULL                               | Native currency conversion for AES.                                |
| brk_cost_of_aes_display          | varchar(100)   | NULL                               | Display value of BRK (Brikcoin) cost for AES.                      |
| credited_catalyst                | varchar(255)   | NULL                               | Credited catalyst for the transaction.                             |
| brikcoins_purchased_display      | varchar(20)    | NULL                               | Display value of brikcoins purchased.                              |
| usd_paid_for_brk_+ccy_display    | varchar(30)    | NULL                               | Display value of USD paid for BRK.                                 |
| connected_brk_trans              | varchar(100)   | NULL                               | Connected BRK transactions.                                        |
| paymt_record_url                 | varchar(255)   | NULL                               | URL to the payment record.                                         |

``` sql
CREATE TABLE `tb_cash_transaction` (
  `knack_record_id` char(24) DEFAULT '000000000000000000000000',
  `cash_tran_id` int(11) NOT NULL AUTO_INCREMENT,
  `payment_id` bigint(20) unsigned DEFAULT NULL,
  `sender_ecobricker` varchar(50) DEFAULT NULL,
  `datetime_sent_ts` datetime DEFAULT NULL,
  `type_of_transaction` varchar(40) DEFAULT NULL,
  `tran_name_desc` varchar(255) DEFAULT NULL,
  `native_ccy_amt` decimal(20,2) DEFAULT NULL,
  `currency_code` char(3) DEFAULT NULL,
  `native_ccy_amt_display` varchar(50) DEFAULT NULL,
  `exchange_ratio` float DEFAULT NULL,
  `usd_amount` decimal(20,2) DEFAULT NULL,
  `idr_amount` int(20) DEFAULT NULL,
  `total_product_cost_incl_shipping` decimal(20,2) DEFAULT NULL,
  `product` varchar(250) DEFAULT NULL,
  `product_cost` decimal(10,2) DEFAULT NULL,
  `transaction_date_dt` date DEFAULT NULL,
  `shipping_cost` decimal(10,2) DEFAULT NULL,
  `shipping_cost_+ccy_display` varchar(50) DEFAULT NULL,
  `total_product_cost_+ccy_display` varchar(100) DEFAULT NULL,
  `receiving_gea_acct` varchar(20) DEFAULT NULL,
  `sender_for_display` varchar(50) DEFAULT NULL,
  `receiver_for_display` varchar(50) DEFAULT NULL,
  `receiver_gea_account` varchar(20) DEFAULT NULL,
  `expense_vendor` varchar(50) DEFAULT NULL,
  `purchase_method` varchar(30) DEFAULT NULL,
  `recurring_trans_period` varchar(15) DEFAULT NULL,
  `expense_accounting_type` varchar(50) DEFAULT NULL,
  `revenue_accounting_type` varchar(50) DEFAULT NULL,
  `tran_processor` varchar(50) DEFAULT NULL,
  `gateway_ref` varchar(128) DEFAULT NULL,
  `connected_brk_tran_name` varchar(100) DEFAULT NULL,
  `aes_to_usd_rate` float DEFAULT NULL,
  `aes_plastic_offset_purchase_kg` decimal(10,2) DEFAULT NULL,
  `usd_payment_for_aes` decimal(20,2) DEFAULT NULL,
  `gbp_payment_for_aes` decimal(20,2) DEFAULT NULL,
  `native_conversion_of_aes` decimal(20,2) DEFAULT NULL,
  `brk_cost_of_aes_display` varchar(100) DEFAULT NULL,
  `credited_catalyst` varchar(255) DEFAULT NULL,
  `brikcoins_purchased_display` varchar(20) DEFAULT NULL,
  `usd_paid_for_brk_+ccy_display` varchar(30) DEFAULT NULL,
  `connected_brk_trans` varchar(100) DEFAULT NULL,
  `paymt_record_url` varchar(255) DEFAULT NULL,
  PRIMARY KEY (`cash_tran_id`),
  KEY `tran_date_idx` (`transaction_date_dt`),
  KEY `idx_cash_payment` (`payment_id`),
  KEY `idx_cash_gateway` (`tran_processor`,`gateway_ref`)
) ENGINE=MyISAM AUTO_INCREMENT=5944 DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci