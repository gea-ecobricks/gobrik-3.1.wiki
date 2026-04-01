# users_tb

This is the primary table for Buwana user accounts. It is linked to by GoBrik through the `buwana_id` on the `tb_ecobrickers` object.

| Field                   | Type               | Description                                                                                              |
|-------------------------|--------------------|----------------------------------------------------------------------------------------------------------|
| `buwana_id`             | `int(11)`          | **Primary Key**: A unique identifier for each user in the system, with `AUTO_INCREMENT`.                 |
| `username`              | `varchar(255)`     | The user's chosen unique username. This value must be unique across the table.                           |
| `first_name`            | `varchar(255)`     | The first name of the user, stored using UTF-8 encoding.                                                 |
| `last_name`             | `varchar(255)`     | The last name of the user, stored using UTF-8 encoding.                                                  |
| `full_name`             | `varchar(255)`     | The full name of the user, combining their first and last names.                                         |
| `email`                 | `varchar(100)`     | The user's email address, used for login and communication.                                              |
| `password_hash`         | `varchar(255)`     | A hash of the user's password for authentication purposes.                                               |
| `account_status`        | `varchar(100)`     | The status of the user's account, indicating if it's active, suspended, or otherwise.                    |
| `created_at`            | `datetime`         | The date and time when the user account was created.                                                     |
| `last_login`            | `datetime`         | The date and time of the user's most recent login.                                                       |
| `role`                  | `varchar(255)`     | The role assigned to the user, defining access levels and permissions. Default is `'user'`.              |
| `failed_login_attempts` | `int(11)`          | The count of unsuccessful login attempts, used for security purposes. Default is `0`.                    |
| `password_reset_token`  | `varchar(255)`     | A token used for resetting the user's password.                                                          |
| `password_reset_expires`| `datetime`         | The expiration date and time of the password reset token.                                                |
| `password_last_reset_dt`| `datetime`         | The date and time when the user's password was last reset.                                               |
| `is_two_factor_enabled` | `tinyint(1)`       | Indicates whether two-factor authentication is enabled for the user. Default is `0`.                     |
| `brikcoin_balance`      | `decimal(10,5)`    | The balance of Brikcoins associated with the user. Default is `0.00000`.                                 |
| `gea_status`            | `varchar(255)`     | The status of the user's GEA (Global Ecobrick Alliance) membership. Default is `'null'`.                 |
| `terms_of_service`      | `tinyint(1)`       | Indicates whether the user has accepted the terms of service. Default is `0`.                            |
| `notes`                 | `text`             | Internal notes related to the user. Default is `'null'`.                                                 |
| `flagged`               | `tinyint(1)`       | Indicates if the user has been flagged for review. Default is `0`.                                       |
| `suspended`             | `tinyint(1)`       | Indicates if the user's account is suspended. Default is `0`.                                            |
| `validation_credits`    | `int(11)`          | The number of validation credits available to the user. Default is `3`.                                  |
| `profile_pic`           | `varchar(255)`     | The URL of the user's profile picture. Default is `'null'`.                                              |
| `country_id`            | `int(11)`          | **Foreign Key**: Links to the `country_id` in `countries_tb`, representing the user's country.           |
| `language_id`           | `varchar(11)`      | **Foreign Key**: Links to the `language_id` in `languages_tb`, representing the user's preferred language.|
| `earthen_newsletter_join`| `tinyint(1)`      | Indicates if the user is subscribed to the Earthen newsletter. Default is `1`.                           |
| `legacy_unactivated`    | `tinyint(1)`       | Indicates if the user's account is a legacy account that has not been activated. Default is `0`.         |
| `login_count`           | `smallint(6)`      | The number of times the user has logged into the system. Default is `0`.                                 |
| `birth_date`            | `date`             | The user's birth date.                                                                                   |
| `deleteable`            | `tinyint(1)`       | Indicates whether the user's account can be deleted. Default is `1`.                                     |
| `watershed_id`          | `int(11)`          | **Foreign Key**: Links to the `watershed_id` in `watersheds_tb`, representing the user's associated watershed. |
| `continent_code`        | `varchar(5)`       | **Foreign Key**: Links to the `continent_code` in `continents_tb`, representing the user's continent.     |
| `location_full`         | `varchar(254)`     | The user's full location, as a textual description.                                                      |
| `location_watershed`    | `varchar(254)`     | The user's location related to a specific watershed.                                                     |
| `location_lat`          | `decimal(10,8)`    | The latitude coordinate of the user's location.                                                          |

``` sql
CREATE TABLE `users_tb` (
  `buwana_id` int(11) NOT NULL AUTO_INCREMENT,
  `open_id` varchar(255) DEFAULT NULL,
  `username` varchar(255) DEFAULT NULL,
  `first_name` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NOT NULL,
  `last_name` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `full_name` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci NOT NULL,
  `email` varchar(100) DEFAULT NULL,
  `password_hash` varchar(255) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `account_status` varchar(100) DEFAULT NULL,
  `created_at` datetime DEFAULT NULL,
  `last_login` datetime DEFAULT NULL,
  `signup_timetaken` int(10) unsigned DEFAULT NULL,
  `honeypotted` tinyint(1) DEFAULT NULL,
  `js_enabled_catch` tinyint(1) DEFAULT NULL COMMENT '1 if JS was enabled during signup, 0 if not',
  `bot_score` tinyint(3) unsigned DEFAULT NULL,
  `role` varchar(255) NOT NULL DEFAULT 'user',
  `failed_login_attemptsXXX` int(11) DEFAULT 0,
  `password_reset_token` varchar(255) DEFAULT NULL,
  `password_reset_expires` datetime DEFAULT NULL,
  `password_last_reset_dt` datetime DEFAULT NULL,
  `is_two_factor_enabled` tinyint(1) NOT NULL DEFAULT 0,
  `brikcoin_balance` decimal(10,5) NOT NULL DEFAULT 0.00000,
  `gea_status` varchar(255) NOT NULL DEFAULT 'null',
  `terms_of_service` tinyint(1) NOT NULL DEFAULT 0,
  `notes` text NOT NULL DEFAULT 'null',
  `flagged` tinyint(1) NOT NULL DEFAULT 0,
  `suspended` tinyint(1) NOT NULL DEFAULT 0,
  `validation_credits` int(11) NOT NULL DEFAULT 3,
  `profile_pic` varchar(255) NOT NULL DEFAULT 'null',
  `country_id` int(11) DEFAULT NULL,
  `language_id` varchar(11) DEFAULT 'en',
  `earthen_newsletter_join` tinyint(1) DEFAULT 1,
  `legacy_unactivated` tinyint(1) NOT NULL DEFAULT 0,
  `login_count` smallint(6) NOT NULL DEFAULT 0,
  `birth_date` date DEFAULT NULL,
  `deleteable` tinyint(1) NOT NULL DEFAULT 1,
  `watershed_id` int(11) DEFAULT NULL,
  `continent_code` varchar(5) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `location_full` varchar(254) CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci DEFAULT NULL,
  `location_watershed` varchar(254) CHARACTER SET utf8mb3 COLLATE utf8mb3_general_ci DEFAULT NULL,
  `location_lat` decimal(10,8) DEFAULT NULL,
  `location_long` decimal(11,8) DEFAULT NULL,
  `community_id` int(11) DEFAULT NULL,
  `connected_app_ids` text DEFAULT NULL,
  `earthling_emoji` varchar(4) CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci DEFAULT NULL,
  `time_zone` varchar(50) NOT NULL DEFAULT 'Etc/GMT',
  `test_sent` tinyint(1) NOT NULL DEFAULT 0,
  `test_sent_date_time` datetime DEFAULT NULL,
  `validated` tinyint(1) NOT NULL DEFAULT 0,
  `processing` tinyint(1) DEFAULT NULL,
  PRIMARY KEY (`buwana_id`),
  UNIQUE KEY `username` (`username`),
  UNIQUE KEY `open_id` (`open_id`) USING BTREE,
  KEY `users_tb_fk20` (`country_id`),
  KEY `users_tb_fk22` (`language_id`),
  KEY `idx_users_buwana_id` (`buwana_id`),
  KEY `fk_user_watershed` (`watershed_id`),
  KEY `fk_user_continent` (`continent_code`),
  KEY `fk_users_community` (`community_id`)
) ENGINE=InnoDB AUTO_INCREMENT=5269 DEFAULT CHARSET=latin1 COLLATE=latin1_swedish_ci
