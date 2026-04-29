## Welcome to the Gobrik 3.1 wiki!

Here we document the way our app's code works in order to maintain and develop GoBrik into the future according to our 2024 [road map](Road-Map).

GoBrik 3.1 is built upon our GoBrik database and our own Buwana account credential system using the earthenAuth database.  For the moment, the core functionality of the system is included here in the GoBrik 3 repository.  

Here is a breakdown of the repository's directories:

| Directory        | Purpose                                                                 | Status  |
|------------------|-------------------------------------------------------------------------|---------|
| **api**          | These are public-facing PHP files that provide functionality for apps. | Active  |
| **en / es / id / fr** | These directories contain the active languages of the app.          | Active  |
| **files**        | Where we keep PDFs and text files (e.g., terms of use) used on the app. | Active  |
| **translations** | JavaScript const files containing the language scripts for every page. | Active  |
| **scripts**      | Various PHP and JavaScript files used by our pages.                    | Active  |
| **stylesheets**  | The various stylesheets used by the app.                               | Active  |
| **includes**     | Unique code segments used by specific content pages at the start of the page. | Active  |
| **briks**        | Not listed in GitHub; contains all the brikchain photos on the server. | Active  |
| **meta**         | Contains page and language-specific meta tags for our content pages.   | Active  |
| **fonts**        | GoBrik typographic files.                                             | Active  |
| **pdfs**         | Contains GEA documents on the server.                                 | Active  |
| **webp**         | Content page webp graphics.                                           | Active  |
| **svgs**         | Content page SVG graphics.                                            | Active  |
| **dials**        | Images for the G2 plastic transition score meter (not yet implemented in G3). | Active  |
| **Icons**        | GoBrik core icons.                                                    | Active  |



## GoBrik Ecobricker Database

The core of the goBrik app.



| Table Name                | Rows     | Type      | Collation           | Status  |
|---------------------------|----------|-----------|---------------------|---------|
| **communities_tb**        | 2,945    | MyISAM    | utf8mb4_general_ci  | Active  |
| **continents_tb**                    | 8        | InnoDB    | latin1_swedish_ci   | Active  |
| **countries_tb**                     | 149      | InnoDB    | utf8mb4_unicode_ci  | Active  |
| **dash_notices_tb**                  | ??       | InnoDB    | utf8mb4_unicode_ci  | Active  |
| **earthen_mailgun_events_tb**       | ??       | InnoDB    | utf8mb4_unicode_ci  | Active  |
| **load_brk_transaction**             | 150,726  | MyISAM    | utf8mb4_general_ci  | ??  |
| **load_cash_transaction**            | 1,389    | MyISAM    | utf8mb4_general_ci  | ??  |
| **[tb_brik_transaction](Brikcoin-transaction-table)**    | 164,328  | MyISAM    | utf8mb4_general_ci  | Used. Innactive  |
| **[tb_cash_transaction](Cash-Transaction-Table)**   | 1,389    | MyISAM    | utf8mb4_general_ci  | Used. Innactive  |
| **[tb_ecobrickers](Ecobrickers-Table)**        | 24,969   | InnoDB    | utf8mb4_general_ci  | Active  |
| **tb_ecobrickers_zero**              | 5,163    | MyISAM    | utf8mb4_general_ci  | ???  |
| **[tb_ecobricks](Ecobricks-Table)**          | ~122,105 | InnoDB    | utf8mb4_general_ci  | Active  |
| **tb_projects**                      | 63       | MyISAM    | utf8mb4_general_ci  | Not Active  |
| **tb_static_calc_data**              | 1        | MyISAM    | utf8mb4_general_ci  | ???  |
| **tb_temp_YMDT**                     | 136      | MyISAM    | utf8mb4_general_ci  | Not Active  |
| **tb_trainings**                     | 73       | MyISAM    | utf8mb4_general_ci  | Not Active  |




