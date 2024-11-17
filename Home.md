## Welcome to the Gobrik 3.0 wiki!

Here we document the way our app's code works in order to maintain and develop GoBrik into the future according to our 2024 [road map](Road-Map).

GoBrik 3.0 is built upon our own Buwana account credential system using the earthenAuth database.  For the moment, the core functionality of the system is included here in the GoBrik 3 repository.  Here is a breakdown of the repository's main sections:

* **api** These are public facing PHP files that will provide us and our apps with functionality
* **en / es / id / fr** : These directories contain the active languages of the app
* **files**: Where we keep pdfs and text files (such as our terms of use) used on the app.
* **translations:** Here are the javascript const files containing the languages scripts for every pages
* **scripts**: These are the various php and javascript files that our pages use
* **stylesheets**: The various stylesheets used by the app
* **includes**: These are unique segments of code that are used by specific content pages at the start of the page.
* **briks**: This directory is not listed in github, but is on our server and contains all the brikchain photos
* **meta**: This page contains the page and language specific meta tags for our content pages
* **fonts**: GoBrik typographic files
* **pdfs**: this page is on the server with GEA documents
* **webp**: Our content page webps graphics
* **svgs**: Our content page svgs graphics
* **dials**: the image that make up our G2 plastic transition score meter.  Not yet impliment in G3.
* **Icons**: GoBrik core icons



## Buwana Login

The Buwana system is inspired by the unique challenges of serving our global movement and maintaining our principles.  After six years of operating our own social action platform, it is clear that moving forward, we need our own account system for login access to our websites and apps so that we're not dependent on corporate services.  

# Main database structure:

# GoBrik is using Buwana accounts.   

Buwana accounts are stored and managed in a database seperate from GoBrik.  Our vision is that this account system will be useable by other regenerative apps as a credential management system independent of GoBrik-- yet will allow connectivity along community and ecological core user data between these apps.

## Buwana Account Vision
A way to use open, non-proprietary credentials to login to regenerative apps.  A Buwana account with hold core community, geographical and ecological data that are transfereable between such apps.  Buwana accounts will not just be breach-secure but also secure from data-minining as the platform will be presided over by a not-for-profit, for-earth enterprise.  

## EarthenAuth Buwana Database

Buwana accounts use a database seperate from GoBrik.  This is the EarthenAuth Database which holds the accounts for users to use GoBrik (and in the future our other apps!). 

### Table: `apps_tb`
- Description: Stores information about applications registered in the system, including registration date and login activity.

### Table: `ayyew_score_tb`
- Description: Holds data related to users' Ayyew scores, including their consumption and plastic usage metrics.

### Table: `communities_tb`
- Description: Stores details of communities, such as their name, country, type, and other metadata.

### Table: `continents_tb`
- Description: Contains information about continents, including their codes, names in different languages, and geographical data.

### Table: `conversations_tb`
- Description: Manages conversation data, including creation and update timestamps and associated message data.

### Table: `countries_tb`
- Description: Contains data about countries, including population, consumption rates, and geographical information.

### Table: `credentials_tb`
- Description: Stores user credentials, including keys, types, and login-related data for authentication purposes.

### Table: `languages_tb`
- Description: Contains information about languages, including their names in various languages, codes, and locale data.

### Table: `messages_tb`
- Description: Holds the content of messages, their associated conversation ID, and media information.

### Table: `message_status_tb`
- Description: Tracks the status of messages, including whether they are sent, delivered, or read.

### Table: `participants_tb`
- Description: Manages participants in conversations, including their membership status and activity in specific conversations.

### Table: `users_tb`
- Description: Stores user information, such as personal details, login credentials, and geographical data.

### Table: `watersheds_countries`
- Description: Links watersheds to the countries they span.

### Table: `watersheds_tb`
- Description: Contains information about watersheds, including their names, geographical data, and related environmental information.




