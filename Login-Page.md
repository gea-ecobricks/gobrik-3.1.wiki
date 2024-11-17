We have a single login page for GoBrik.  This page is loaded with functionality!  It may look simple but lots is happening behind the scenes.

Here's what happens:

### 1.  Login Load

When the login page first loads it grabs potential variables from its URL.  If the URL is login.php, that's fine, it loads a generic login page!  However, if the user has been directed to the login page from other pages (for example logout.php), the previous page may have included variables like 'status' (i.e. loggedout) and 'id' (the buwana id) in the URL.  Using these variables, the javascript will populated the page's heading, subheading and credential fields with appropriate text (for example: 'You've been logged out, login again when you're ready.")

### 2.  Login choice

The user can choose whether they wish to login using their password or a 2FA code. 

### 3.  Login Processing

When the user hits submit the form data is sent to either login_code_processing.php or to login_processing.php (depending on their login choice).  If their are problems with the login, the error is sent back to login.php and the page html is updated with the appropriate messages.

### 4.  Login Success

Upon a successful password confirmation, the login process updates three different records (users_tb, credentials_tb, and tb_ecobrickers) across two databases (Buwana and GoBrik). Here is a summary of how each record is updated:

1. users_tb Table (Buwana Database):

    Fields Updated:
        last_login: Updated with the current date and time to reflect the user's most recent login.
        login_count: Incremented by 1 to track the total number of times the user has logged in.

    Purpose:
        This update tracks user activity, particularly the last time they logged in and how many times they have logged into the system.

2. credentials_tb Table (Buwana Database):

    Fields Updated:
        last_login: Updated with the current date and time, similar to users_tb.
        times_used: Incremented by 1 to track how many times this particular credential has been used for login.

    Purpose:
        This update helps maintain the history of credential usage, ensuring that multiple logins can be tracked by the credential key (such as email or phone).

3. tb_ecobrickers Table (GoBrik Database):

    Fields Updated:
        last_login: Updated with the current date and time to mark the latest login activity for the user.
        login_count: Incremented by 1 to track the number of times the user has logged into the GoBrik account.

    Purpose:
        Similar to users_tb, this update is used to track user activity in the GoBrik system. It allows for consistency between the GoBrik platform and the Buwana database records, ensuring all login events are accounted for across both platforms.

### 5.  Redirection

Once the user's account tables are successfully updated the user's session is started using their buwana id:

                $_SESSION['user_logged_in'] = true;
                $_SESSION['user_id'] = $buwana_id;
                $_SESSION['buwana_id'] = $buwana_id; // Consistent session variable usage 

They are then directed to dashboard.php

### Additional Notes:

The login sequence ensures that the user is redirected to the appropriate page depending on the status of their account:

        Activation Required: If the user's GoBrik account (tb_ecobrickers) is not activated, they are redirected to an activation page.

        Password Verification: If the password matches the hash stored in the users_tb, further updates are applied.
    The session is updated to log in the user ($_SESSION['buwana_id']), and the user is redirected to the dashboard (dashboard.php).

## Overall Purpose:

This flow ensures a unified login experience across the Buwana and GoBrik platforms, syncing user activity while maintaining security and providing necessary redirects and error handling for various edge cases (like unactivated accounts, invalid credentials, etc.).