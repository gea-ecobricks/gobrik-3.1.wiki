Buwana accounts are stored and managed in a database seperate from GoBrik.  

## Login Process
A new user landing on GoBrik, will have the option to access GoBrik by creating a Buwana account on GoBrik.  

## Buwana Account Creation

1.  The user will share their first name and choose their credential key.  To start only email will be supported, but we aspire to add:

a. SMS
b. Peer validation
c. Mail
d. Phone

2.  The user will set their specific credential.  We will make sure that there is no other credential of this type on this system (i.e. the email or phone number must be unique).  A user is then added to users_tb on the earthAuth database.

3.  The user will set their password.  Currently, this must be 6 digits.  Letter we will increase the security specs.

4.  The user must agree to our User Agreement Terms.

5.  The user has the option of signing up to the Earthen Newsletter.

6.  The user_tb buwana account record is updated.  A new linked record is also added to credentials_tb.  These two are linked by the buwana_id

7.  The user is then asked to sign in again.  The signup process generates their ecobricker account.





