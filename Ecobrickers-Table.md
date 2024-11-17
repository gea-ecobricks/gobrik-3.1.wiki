## tb_ecobrickers

Our core GoBrik user account table.  This interacts intimately with the [Buwana users_tb](Buwana-Users-Table).



| Field Name                    | Type              | Length  | Keys                  | Status |
|-------------------------------|-------------------|---------|-----------------------|--------|
| **ecobricker_id**             | int               | 11      | PRIMARY KEY           | -      |
| **legacy_gobrik_user_id**     | int               | 11      |                       | -      |
| **maker_id**                  | char              | 24      | KEY (`maker_id`)      | -      |
| **buwana_id**                 | mediumint         | 9       | KEY (`fk_ecobrick`)   | -      |
| **name**                      | varchar           | 50      | KEY (`name`)          | -      |
| **first_name**                | varchar           | 25      |                       | -      |
| **last_name**                 | varchar           | 25      |                       | -      |
| **full_name**                 | varchar           | 255     | KEY (`Bricker_name`)  | -      |
| **user_roles**                | varchar           | 255     |                       | -      |
| **gea_status**                | varchar           | 20      |                       | -      |
| **community**                 | varchar           | 100     |                       | -      |
| **email_addr**                | varchar           | 100     | KEY (`email_addr`)    | -      |
| **email_confirm_dt**          | datetime          |         |                       | -      |
| **earthen_registered**        | tinyint           | 1       |                       | -      |
| **date_registered**           | varchar           | 20      |                       | -      |
| **date_registered_YMD**       | date              |         |                       | -      |
| **phone_no**                  | varchar           | 20      |                       | -      |
| **ecobricks_made**            | smallint          | 6       |                       | -      |
| **brk_balance**               | decimal           | 10,2    |                       | -      |
| **aes_balance**               | varchar           | 20      |                       | -      |
| **aes_purchased**             | varchar           | 20      |                       | -      |
| **country_txt**               | varchar           | 100     |                       | -      |
| **region_txt**                | varchar           | 100     |                       | -      |
| **city_txt**                  | varchar           | 100     |                       | -      |
| **location_full_txt**         | varchar           | 100     |                       | -      |
| **household_txt**             | varchar           | 100     |                       | -      |
| **gender**                    | varchar           | 100     |                       | -      |
| **personal_catalyst**         | varchar           | 100     |                       | -      |
| **trainer_availability**      | varchar           | 100     |                       | -      |
| **pronoun**                   | varchar           | 10      |                       | -      |
| **ecobrick_weight_avg**       | decimal           | 10,2    |                       | -      |
| **ecobrick_density_avg**      | decimal           | 10,2    |                       | -      |
| **household_generation**      | decimal           | 10,2    |                       | -      |
| **country_per_capita_consumption** | decimal       | 10,2    |                       | -      |
| **my_consumption_estimate**   | decimal           | 10,2    |                       | -      |
| **household_members**         | int               | 11      |                       | -      |
| **household**                 | tinyint           | 1       |                       | -      |
| **buwana_activated**          | tinyint           | 1       |                       | -      |
| **buwana_activation_dt**      | datetime          |         |                       | -      |
| **last_login**                | datetime          |         |                       | -      |
| **login_count**               | int               | 11      |                       | -      |
| **language_pref**             | varchar           | 10      |                       | -      |
| **birth_date**                | date              |         |                       | -      |
| **gobrik_migrated**           | tinyint           | 1       |                       | -      |
| **account_notes**             | varchar           | 255     |                       | -      |
| **gobrik_migrated_dt**        | datetime          |         |                       | -      |
| **activation_code**           | varchar           | 25      |                       | -      |
| **location_full**             | varchar           | 254     |                       | -      |
| **location_lat**              | decimal           | 10,8    |                       | -      |
| **location_long**             | decimal           | 11,8    |                       | -      |
| **community_id**              | int               | 11      | KEY (`fk_community`)  | -      |
| **country_id**                | int               | 11      |                       | -      |
| **legacy_knack_id**           | char              | 24      |                       | -      |


**Nomenclature note:** In the GoBrik table we write table names with tb_ at the start of the table name (using a plural noun i.e. ecobricks, ecobrickers, etc) if it is only used on GoBrik. On the buwana database we add the _tb at the end of the name (using a plural nound i.e. users, countries, watershed, etc.). On the GoBrik database, if a table is mirrored on Buwana, we name it the same as on the Buwana database (i.e. communities_tb, languages_tb, countries_tb etc.)