## tb_ecobricks

One of the most important tables in our GoBrik database and in the Brikchain is our ecobricks table. Here, the essential information of each ecobrick that is made is stored. The following is a breakdown of the fields and the views contained in this table.

### Fields

| Field Name                   | Type             | Description                                                                                                                                                                                                                          |
|------------------------------|------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **date_published_ts**        | datetime         | The timestamp when the ecobrick was officially published or added to the system.                                                                                                             |
| **knack_record_id**          | char(24)         | OBSOLETE! Legacy ecobrick ID identifier from the old Knack database. Most likely can be deleted (15/10/24).                                                                                   |
| **maker_id**                 | char(24)         | OBSOLETE! Legacy unique identifier linking ecobrick records to makers. Replaced by `ecobricker_id`.                                                                                          |
| **ecobrick_unique_id**       | int(11)          | AUTO_INCREMENT primary key for the ecobrick, providing a unique identifier for each ecobrick.                                                                                                |
| **serial_no**                | varchar(10)      | Serial number assigned to the ecobrick for tracking. Currently matches `unique_id`.                                                                                                          |
| **owner**                    | varchar(50)      | Current owner of the ecobrick.                                                                                                                                                                |
| **ecobricker_maker**         | varchar(50)      | Name of the ecobricker who physically made the ecobrick.                                                                                                                                     |
| **status**                   | varchar(255)     | Current status of the ecobrick (e.g., validated, in progress, submitted).                                                                                                                    |
| **ecobrick_thumb_photo_url** | varchar(255)     | URL of the thumbnail image for the ecobrick on GoBrik.com.                                                                                                                                   |
| **ecobrick_full_photo_url**  | varchar(255)     | URL of the full-size image for the ecobrick on GoBrik.com.                                                                                                                                   |
| **selfie_thumb_url**         | varchar(255)     | URL of the thumbnail selfie of the ecobricker with their ecobrick.                                                                                                                           |
| **selfie_photo_url**         | varchar(255)     | URL of the full-size selfie photo of the ecobricker with their ecobrick.                                                                                                                     |
| **volume_ml**                | int(11)          | Volume of the ecobrick in milliliters.                                                                                                                                                        |
| **universal_volume_ml**      | float            | Standardized volume of the ecobrick for consistent comparisons.                                                                                                                              |
| **weight_g**                 | int(11)          | Weight of the ecobrick in grams.                                                                                                                                                              |
| **density**                  | decimal(10,2)    | Density of the ecobrick (weight per volume).                                                                                                                                                 |
| **date_logged_ts**           | datetime         | Timestamp when the ecobrick was logged in the system.                                                                                                                                        |
| **CO2_kg**                   | decimal(10,2)    | Amount of CO2 sequestered by the ecobrick, in kilograms.                                                                                                                                     |
| **sequestration_type**       | varchar(100)     | Type of ecobrick (e.g., regular, ocean, cigbrick).                                                                                                                                           |
| **last_validation_ts**       | datetime         | Timestamp of the ecobrick's last validation.                                                                                                                                                 |
| **validator_1**              | varchar(50)      | Name of the first validator who reviewed the ecobrick.                                                                                                                                       |
| **validator_2**              | varchar(50)      | Name of the second validator who reviewed the ecobrick.                                                                                                                                      |
| **validator_3**              | varchar(50)      | Name of the third validator who reviewed the ecobrick.                                                                                                                                       |
| **validation_score_avg**     | decimal(10,2)    | Average validation score after review.                                                                                                                                                       |
| **final_validation_score**   | decimal(10,2)    | Final score after all validations.                                                                                                                                                           |
| **vision**                   | varchar(1024)    | Vision recorded by the maker during logging.                                                                                                                                                 |
| **last_ownership_change**    | date             | Date of the last ownership transfer of the ecobrick.                                                                                                                                         |
| **non_registered_maker_name**| varchar(30)      | Name of the maker if not registered in the system (legacy).                                                                                                                                  |
| **actual_maker_name**        | varchar(50)      | Actual name of the maker, if different from the registered user (legacy).                                                                                                                    |
| **weight_authenticated_kg**  | float            | Authenticated weight of the ecobrick in kilograms (set only for authenticated ecobricks).                                                                                                    |
| **location_country**         | varchar(35)      | Country where the ecobrick was made or logged.                                                                                                                                               |
| **location_watershed**       | varchar(100)     | Watershed region where the ecobrick was created.                                                                                                                                             |
| **location_region**          | varchar(50)      | Region or state where the ecobrick was created (legacy).                                                                                                                                     |
| **location_city**            | varchar(100)     | City where the ecobrick was created (legacy).                                                                                                                                                |
| **location_municipality**    | varchar(60)      | Municipality where the ecobrick was created (legacy).                                                                                                                                        |
| **location_full**            | varchar(254)     | Full location where the ecobrick was created.                                                                                                                                                |
| **community_name**           | varchar(50)      | Name of the community or group involved in making the ecobrick.                                                                                                                              |
| **brand_name**               | varchar(30)      | Brand of bottle used for the ecobrick.                                                                                                                                                       |
| **bottom_colour**            | varchar(20)      | Color of the bottom of the ecobrick.                                                                                                                                                         |
| **plastic_from**             | varchar(30)      | Source of the plastic used in the ecobrick.                                                                                                                                                  |
| **ecobrick_brk_display_value**| varchar(20)      | BRK value assigned to the ecobrick for display purposes.                                                                                                                                     |
| **ecobrick_dec_brk_val**     | decimal(10,2)    | Precise BRK value of the ecobrick.                                                                                                                                                           |
| **ecobrick_brk_amt**         | float            | Total BRK amount assigned to the ecobrick.                                                                                                                                                   |
| **photo_choice**             | varchar(100)     | User's choice of photo type to log.                                                                                                                                                          |
| **location_lat**             | decimal(10,8)    | Latitude of the ecobrick's location.                                                                                                                                                         |
| **location_long**            | decimal(11,8)    | Longitude of the ecobrick's location.                                                                                                                                                        |
| **project_id**               | int(11)          | ID of the associated project.                                                                                                                                                                |
| **training_id**              | int(11)          | ID of the associated training event.                                                                                                                                                         |
| **catalyst**                 | varchar(50)      | Catalyst for creating the ecobrick (legacy).                                                                                                                                                 |
| **brik_notes**               | varchar(255)     | Notes associated with the ecobrick.                                                                                                                                                          |
| **community_id**             | int(11)          | ID of the associated community.                                                                                                                                                              |
| **country_id**               | int(11)          | ID of the associated country.                                                                                                                                                                |


### Views

| View Name                    | Description                                                                                  |
|------------------------------|----------------------------------------------------------------------------------------------|
| **vw_brk_by_year**           | Summarizes ecobrick data by year.                                                            |
| **vw_brk_pool**              | Shows a pool of ecobrick transactions.                                                       |
| **vw_brk_tranid_asc**        | Displays ecobrick transactions in ascending order by transaction ID.                         |
| **vw_brk_tranid_desc**       | Displays ecobrick transactions in descending order by transaction ID.                        |
| **vw_brk_tran_ledgerid_asc** | Displays ecobrick transaction ledgers in ascending order by ledger ID.                       |
| **vw_brk_tran_ledgerid_desc**| Displays ecobrick transaction ledgers in descending order by ledger ID.                      |
| **vw_calc_weight_by_year**   | Calculates total weight of ecobricks per year.                                               |
| **vw_cash_tran_asc**         | Displays cash transactions in ascending order.                                               |
| **vw_cash_tran_desc**        | Displays cash transactions in descending order.                                              |
| **vw_detail_sums_by_year**   | Summarizes ecobrick and cash transaction data by year.                                       |
| **vw_ecobricks_count_by_year**| Summarizes total count of ecobricks produced each year.                                      |
| **vw_ecobricks_desc**        | Lists ecobricks in descending order by creation/logging date.                                |
| **vw_ecobrick_tran_desc**    | Lists ecobrick transactions in descending order by transaction date.                         |
| **vw_exp_by_year_category**  | Displays expenditures by year and category.                                                  |
| **vw_exp_cash_tran_desc**    | Lists cash expenditure transactions in descending order.                                     |
| **vw_gallery_feed**          | Provides a gallery feed of ecobricks for visual display.                                     |
| **vw_rev_by_year_category**  | Displays revenues by year and category.                                                      |

``` sql
CREATE TABLE `tb_ecobricks` (
  `date_published_ts` datetime DEFAULT NULL,
  `knack_record_id` char(24) DEFAULT '000000000000000000000000',
  `ecobricker_id` int(11) DEFAULT NULL,
  `maker_id` int(11) unsigned DEFAULT NULL,
  `ecobrick_unique_id` int(11) NOT NULL,
  `serial_no` varchar(10) DEFAULT NULL,
  `owner` varchar(50) DEFAULT '',
  `ecobricker_maker` varchar(50) DEFAULT '',
  `status` varchar(255) DEFAULT NULL,
  `ecobrick_thumb_photo_url` varchar(255) DEFAULT NULL,
  `ecobrick_full_photo_url` varchar(255) DEFAULT NULL,
  `selfie_thumb_url` varchar(255) DEFAULT NULL,
  `selfie_photo_url` varchar(255) DEFAULT NULL,
  `photo_version` int(11) DEFAULT 1,
  `volume_ml` int(11) DEFAULT NULL,
  `universal_volume_ml` float DEFAULT NULL,
  `weight_g` int(11) DEFAULT NULL,
  `density` decimal(10,2) DEFAULT NULL,
  `date_logged_ts` datetime DEFAULT NULL,
  `CO2_kg` decimal(10,2) DEFAULT NULL,
  `sequestration_type` varchar(100) DEFAULT 'missing type',
  `last_validation_ts` datetime DEFAULT NULL,
  `validator_1` varchar(50) DEFAULT 'Unknown',
  `validator_2` varchar(50) DEFAULT 'Unknown',
  `validator_3` varchar(50) DEFAULT 'Unknown',
  `validation_score_avg` decimal(10,2) DEFAULT 0.00,
  `final_validation_score` decimal(10,2) DEFAULT NULL,
  `vision` varchar(1024) DEFAULT ' ',
  `last_ownership_change` date DEFAULT NULL,
  `non_registered_maker_name` varchar(30) DEFAULT '',
  `actual_maker_name` varchar(50) DEFAULT '',
  `weight_authenticated_kg` float DEFAULT NULL,
  `location_country` varchar(35) DEFAULT NULL,
  `location_watershed` varchar(100) DEFAULT NULL,
  `location_region` varchar(50) DEFAULT '',
  `location_city` varchar(100) DEFAULT NULL,
  `location_municipality` varchar(60) DEFAULT NULL,
  `location_full` varchar(254) DEFAULT '',
  `community_name` varchar(50) DEFAULT '',
  `brand_name` varchar(30) DEFAULT '',
  `bottom_colour` varchar(20) DEFAULT 'Mixed',
  `plastic_from` varchar(30) DEFAULT 'home',
  `ecobrick_brk_display_value` varchar(20) DEFAULT 'Unknown',
  `ecobrick_dec_brk_val` decimal(10,2) DEFAULT 0.00,
  `ecobrick_brk_amt` float DEFAULT 0,
  `photo_choice` varchar(100) DEFAULT NULL,
  `location_lat` decimal(10,8) DEFAULT NULL,
  `location_long` decimal(11,8) DEFAULT NULL,
  `project_id` int(11) DEFAULT NULL,
  `training_id` int(11) DEFAULT NULL,
  `catalyst` varchar(50) DEFAULT NULL,
  `brik_notes` varchar(255) DEFAULT NULL,
  `community_id` int(11) DEFAULT NULL,
  `country_id` int(11) DEFAULT NULL,
  `feature` tinyint(1) DEFAULT 0,
  PRIMARY KEY (`ecobrick_unique_id`) USING BTREE,
  KEY `colour_idx` (`bottom_colour`),
  KEY `val_dt_idx` (`last_validation_ts`),
  KEY `fk_project` (`project_id`),
  KEY `fk_training` (`training_id`),
  KEY `fk_ecobrick_country` (`country_id`),
  KEY `fk_maker_id` (`maker_id`),
  KEY `idx_serial_no` (`serial_no`),
  KEY `fk_ecobricker_id` (`ecobricker_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_general_ci