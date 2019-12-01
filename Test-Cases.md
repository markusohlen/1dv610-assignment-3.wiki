Test case 1.1, Navigate to Page
-------------------------------

Normal navigation to page, page is shown.

Todays date is shown as: [Day of week], the [day of month numeric]th of [Month as text] [year 4 digits]. The time is [Hour]:[minutes]:[Seconds]. Example: "Monday, the 8th of July 2015, The time is 10:59:21".

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input)Input:

-   Clear existing cookies
-   Navigate to site.

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output)Output:

-   The text "Not logged in", is shown.
-   A form for login is shown
-   Todays date and time is shown in correct format.

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/notLoggedIn.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/notLoggedIn.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-12-failed-login-without-any-entered-fields)Test case 1.2: Failed login without any entered fields
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure login cannot happen without entering any fields

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-1)Input:

-   Testcase 1.1
-   Make sure both username and password is empty
-   Press "login" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-1)Output:

-   The text "Not logged in", is shown.
-   Feedback: "Username is missing" is shown
-   A form for login is shown

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/usernameIsMissing.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/usernameIsMissing.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-13-failed-login-with-only-username)Test case 1.3: Failed login with only username
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure login cannot happen without entering both fields

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-2)Input:

-   Testcase 1.1
-   Enter a username "Admin" and let password be empty
-   Press "login" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-2)Output:

-   The text "Not logged in", is shown.
-   Feedback: "Password is missing" is shown
-   A form for login is shown.
-   "Admin" is filled in as username

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/MissingPassword.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/MissingPassword.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-14-failed-login-with-only-password)Test case 1.4: Failed login with only password
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure login cannot happen without entering both fields

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-3)Input:

-   Testcase 1.1
-   Enter a password "Password" and let UserName be empty
-   Press "login" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-3)Output:

-   The text "Not logged in", is shown.
-   Feedback: "Username is missing" is shown
-   A form for login is shown.
-   Password is empty

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/usernameIsMissing.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/usernameIsMissing.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-15-failed-login-with-wrong-password-but-existing-username)Test case 1.5: Failed login with wrong password but existing username
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure login cannot happen without correct password

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-4)Input:

-   Testcase 1.1
-   Enter a password "password" <-(NOTE THE LITTLE 'p') and let UserName be "Admin"
-   Press "login" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-4)Output:

-   The text "Not logged in", is shown.
-   Feedback: "Wrong name or password" is shown
-   A form for login is shown.
-   Password is empty
-   "Admin" is filled in as username

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/WrongNameOrPass.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/WrongNameOrPass.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-16-failed-login-with-existing-password-but-wrong-username)Test case 1.6: Failed login with existing password but wrong username
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure login cannot happen without correct username even if some user has that password

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-5)Input:

-   Testcase 1.1
-   Enter a password "Password" and let UserName be "admin" <-[Note the little 'a']
-   Press "login" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-5)Output:

-   The text "Not logged in", is shown.
-   Feedback: "Wrong name or password" is shown
-   A form for login is shown.
-   Password is empty
-   "admin" is filled in as username

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/WrongUserName.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/WrongUserName.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-17-successful-login-with-correct-username-and-password)Test case 1.7: Successful login with correct Username and Password
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure login will happen if correct username and password is used

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-6)Input:

-   Testcase 1.1
-   Enter a password "Password" and let UserName be "Admin"
-   Press "login" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-6)Output:

-   The text "Logged in", is shown.
-   Feedback: "Welcome" is shown
-   A button for logout is shown.
-   (No login form)

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/LoginCorrect.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/LoginCorrect.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-18-still-logged-in-after-reload)Test case 1.8: Still logged in after reload
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure we are kept logged in after a reload of the page

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-7)Input:

-   Testcase 1.7
-   Reload the page without entering any information. (Select URL and press enter)

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-7)Output:

-   The text "Logged in", is shown.
-   No feedback is shown
-   A button for logout is shown.

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/StillLoggedIn.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/StillLoggedIn.png)

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-181-still-logged-in-after-reload-with-resend-of-information-f5)Test case 1.8.1: Still logged in after reload with resend of information (f5)
--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure we are kept logged in after a reload of the page

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-8)Input:

-   Testcase 1.7
-   Reload the page without entering any information. (Resend POST information with f5)

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-8)Output:

-   The text "Logged in", is shown.
-   No feedback is shown
-   A button for logout is shown.

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/StillLoggedIn.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/StillLoggedIn.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-19-logged-in-in-another-window)Test case 1.9: Logged in in another Window
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure we are logged in all windows and tabs of the same browser

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-9)Input:

-   Testcase 1.7
-   Open another browser window or tab and enter the same adress as in Test case 1.1

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-9)Output:

-   The text "Logged in", is shown.
-   No feedback is shown
-   A button for logout is shown.

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/TwoTabsLoggedIn.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/TwoTabsLoggedIn.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-21-logout)Test case 2.1: Logout
-------------------------------------------------------------------------------------------------------------------------------

Make sure we are logged out after pressing logout

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-10)Input:

-   Testcase 1.7
-   Press "logout" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-10)Output:

-   The text "Not logged in", is shown.
-   The feedback "Bye bye!" is shown
-   An empty form for login is shown.

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/LoggedOut.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/LoggedOut.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-22-logout-by-closing-the-browser)Test case 2.2: Logout by closing the browser
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure we are logged out after closing the browser

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-11)Input:

-   Testcase 1.7
-   Close the browser (every tab)
-   Restart the browser
-   Navigate to the URL

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-11)Output:

-   See testcase 1.1

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/notLoggedIn.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/notLoggedIn.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-23-logged-out-in-every-window)Test case 2.3: Logged out in every window
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure that we are REALLY logged out...

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-12)Input:

-   Testcase 1.9
-   press logout in one window/tab
-   go to the other window/tab and reload (by selecting URL and press enter)

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-12)Output:

-   First tab: "Bye bye!"
-   second tab: "No feedback"
-   Both tabs: login form is shown
-   Both tabs: "Not logged in"

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#tab-1)Tab 1

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/LoggedOut.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/LoggedOut.png)

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#tab-2)Tab 2

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/notLoggedIn.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/notLoggedIn.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-24-logout-cannot-happen-if-not-logged-in)Test case 2.4: Logout cannot happen if not logged in
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure we are logged out after closing the browser

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-13)Input:

-   Testcase 1.7
-   Press logout
-   Resend the POST information by reloading with F5

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-13)Output:

-   See testcase 1.1
-   No message is shown

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-31-login-with-keep-me-logged-in)Test case 3.1, Login with "Keep me logged in"
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Normal navigation to page, page is shown.

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-14)Input:

-   Clear existing cookies
-   Navigate to site.
-   Test case 1.1 Navigate to page
-   Enter Username "Admin"
-   Enter Password "Password"
-   Select "Keep me logged in"

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-14)Output:

-   The text "Logged in", is shown.
-   The feedback "Welcome and you will be remembered" is shown
-   A logout button is shown
-   Client has cookies for username and password, username is "Admin", password is a random string, unreadable

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/loginwithkeep.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/loginwithkeep.png) [![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/cookies.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/cookies.png)

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-32-reload-removes-feedback)Test case 3.2, Reload removes feedback
-----------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-15)Input:

-   Test case 3.1
-   Reload page

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-15)Output:

-   The text "Logged in", is shown.
-   No feedback is shown
-   A logout button is shown
-   Client has cookies for username and password, username is "Admin", password is a random string, unreadable

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/StillLoggedIn.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/StillLoggedIn.png) [![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/cookies.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/cookies.png)

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-33-login-by-cookies)Test case 3.3, Login by cookies
---------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-16)Input:

-   Test case 3.1
-   Stop the session by closing the browser window (or remove the session cookie called "PHPSESSID" )
-   (Re)load the page before the cookies end date

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-16)Output:

-   The text "Logged in", is shown.
-   Feedback "Welcome back with cookie" is shown
-   A logout button is shown
-   Client still has cookies for username and password, username is "Admin", password is a random string, unreadable

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/LoginByCookies.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/LoginByCookies.png) [![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/cookies.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/cookies.png)

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-34-failed-login-by-manipulated-cookies)Test case 3.4, Failed login by manipulated cookies
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure login attempts fail if cookies are manipulated.

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-17)Input:

-   Test case 3.1
-   Remove the PHPSESSID cookie
-   Change the content of the password cookie (For example by FireBug plugin for Firefox)
-   Reload the page by selecting URL and press Enter

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-17)Output

-   Feedback "Wrong information in cookies"
-   The text "Not logged in" is shown
-   Cookies for login is removed (only PHPSESSID cookie is left)

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/WrongInformationInCookies.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/WrongInformationInCookies.png)

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-35-failed-login-by-manipulated-to-old-cookie)Test case 3.5, Failed login by manipulated "to old" cookie
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure login attempts fail if cookies are manipulated to last longer.

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-18)Input:

-   Test case 3.1
-   Remove the PHPSESSID cookie
-   Change the expiration-time of the username and password cookies (For example by FireBug plugin for Firefox)
-   Wait until the original expiration time has gone out.
-   Reload the page by selecting URL and press Enter

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-18)Output

-   Feedback "Wrong information in cookies"
-   The text "Not logged in" is shown
-   Cookies for login is removed (only PHPSESSID cookie is left)

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/WrongInformationInCookies.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/WrongInformationInCookies.png)

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-36-stop-session-hijacking)Test case 3.6, Stop session hijacking
---------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure a session cookie is not valid in another browser.

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-19)Input:

-   Start two different browsers (B1 and B2), for example one FireFox and one Chrome browser.
-   B1. Test case 1.7 (Login)
-   B2. Test case 1.1 (Navigate to page)
-   B1. Copy the PHPSESSID cookie values
-   B2. Create a copy of the PHPSESSID cookie from B2 by changing its value to the same line
-   B2. Reload the page in B2

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-19)Output

-   B2. No Feedback given
-   B2. The text "Not logged in" is shown
-   B1. Still logged in...

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-37-cookies-are-randomly-generated)Test case 3.7, Cookies are randomly generated
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure a cookie-password are not based on the true users password.

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-20)Input:

-   Test case 3.1, Login with "Keep me logged in"

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-20)Output

-   Check the password cookie, it should look random and may not contain the true password

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-38-cookie-passwords-are-temporary)Test case 3.8, Cookie Passwords are temporary
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

Make sure a cookie password are not the same every time...

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-21)Input:

-   Test case 3.1, Login with "Keep me logged in"
-   Make note of the first cookie password value
-   Logout, remove all cookies
-   Test case 3.1, Login with "Keep me logged in"
-   Make note of the second cookie password value

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-21)Output

-   The two password cookie values should not be the same

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-41-show-register-form)Test case 4.1, Show Register Form
-------------------------------------------------------------------------------------------------------------------------------------------------------

When user wants to register a registration form should be shown.

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-22)Input:

-   Test Case 1.1 Navigate to site.
-   Press "Register a new user"

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-22)Output:

-   The text "Not logged in", is shown.
-   A form for Registration of a new user is shown
-   A button/link with text "Back to login" is shown.

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.1.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.1.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-42-back-to-login)Test case 4.2 Back to login
--------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-23)Input:

-   Test case 4.1. Show Register Form
-   Click "Back to login"

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-23)Output:

-   No feedback message
-   The text "Not logged in", is shown.
-   Form for login is shown

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.2.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.2.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#testfall-43-register-without-any-credentials-fails)Testfall 4.3: Register without any credentials fails
---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-24)Input:

-   Test case 4.1. Show Register Form
-   Click "Register" button without filling in any fields

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-24)Output:

-   Message "Username has too few characters, at least 3 characters. Password has too few characters, at least 6 characters."
-   The text "Not logged in", is shown.
-   Still shows the register form

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.3.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.3.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-44-register-with-empty-passwords-should-fail)Test case 4.4: Register with empty passwords should fail
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-25)Input:

-   Test case 4.1. Show Register Form
-   Enter a valid name with at least 3 characters not entered before like "admina"
-   Click "Register" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-25)Output:

-   Message: "Password has too few characters, at least 6 characters."
-   The text "Not logged in", is shown.
-   Shows the register form with the name filled in.

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.4.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.4.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-45-register-with-a-short-username-should-fail)Test case 4.5: Register with a short username should fail
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-26)Input:

-   Test case 4.1. Show Register Form
-   Enter an invalid name with 2 characters like "ad"
-   Enter a valid password like "Password"
-   Enter the same repeat password like "Password"
-   Click "Register" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-26)Output:

-   Message: "Username has too few characters, at least 3 characters."
-   The text "Not logged in", is shown.
-   Shows the register form with the name filled in, like "ad".

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.5.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.5.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-46-register-with-a-short-password-should-fail)Test case 4.6: Register with a short password should fail
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-27)Input:

-   Test case 4.1. Show Register Form
-   Enter a valid name with at least 3 characters not entered before like "admina"
-   Enter a invalid password like "Passw"
-   Enter the same repeat password like "Passw"
-   Click "Register" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-27)Output:

-   Message: "Password has too few characters, at least 6 characters."
-   The text "Not logged in", is shown.
-   Shows the register form with the name filled in, like "admina".

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.6.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.6.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-47-register-with-a-different-passwords-should-fail)Test case 4.7: Register with a different passwords should fail
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-28)Input:

-   Test case 4.1. Show Register Form
-   Enter a valid name with at least 3 characters not entered before like "admina"
-   Enter a valid password like "Password"
-   Enter another valid repeat password like "Losenord"
-   Click "Register" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-28)Output:

-   Message: "Passwords do not match."
-   The text "Not logged in", is shown.
-   Shows the register form with the name filled in, like "admina".

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.7.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.7.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-48-register-with-an-existing-user-fails)Test case 4.8: Register with an existing user fails
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-29)Input:

-   Test case 4.1. Show Register Form
-   Enter a valid name with at least 3 characters that is already registered like "Admin"
-   Enter a valid password like "Password"
-   Enter the same valid repeat password like "Password"
-   Click "Register" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-29)Output:

-   Message: "User exists, pick another username."
-   The text "Not logged in", is shown.
-   Shows the register form with the name filled in, like "Admin".

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.8.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.8.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-49-register-with-not-allowed-characters-fails)Test case 4.9: Register with not allowed characters fails
-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-30)Input:

-   Test case 4.1. Show Register Form
-   Enter a username with at least 3 characters and add a html tag around it like, abc
-   Enter a valid password like "Password"
-   Enter the same valid repeat password like "Password"
-   Click "Register" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-30)Output:

-   Message: "Username contains invalid characters."
-   The text "Not logged in", is shown.
-   Shows the register form with the name filled in but without the tag, like "abc".

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.9.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.9.png)

* * * * *

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-410-successful-registration)Test case 4.10: Successful registration
-------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-31)Input:

-   Test case 4.1. Show Register Form
-   Enter a username with at least 3 characters not registered before like, abc
-   Enter a valid password like "Password"
-   Enter the same valid repeat password like "Password"
-   Click "Register" button

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-31)Output:

-   Message: "Registered new user."
-   The text "Not logged in", is shown.
-   Shows the login form with the name filled in.

[![After Input](https://github.com/dntoll/1dv610/raw/master/assignments/A2_resources/images/tc4.10.png)](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/images/tc4.10.png)

[](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#test-case-411-successful-login-with-newly-registered-user)Test case 4.11: Successful login with newly registered user
-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#input-32)Input

-   Test case 4.10
-   Test case 1.7, but with registered user credentials

### [](https://github.com/dntoll/1dv610/blob/master/assignments/A2_resources/TestCases.md#output-32)Output

-   See TC1.7

***

# Test case 5.1, Generated default month
Make sure the month generated is the same as now
### Input:
* Test case 1.7
### Output:
* The days in the current month is generated
![](https://i.gyazo.com/f8fad26d53f77f6e2107ef5b883fffaf.png)

***

# Test case 5.2, Select new month
### Input:
* Test case 1.7
* Select "June"
* Press Change month
### Output:
* The days in June is generated
![](https://i.gyazo.com/35dea667d78cdcd0c8532f1df37f58f2.png)

***
# Test case 6.1, Show create new event form
### Input:
* Test case 1.7
* Press on different days until you find one that is empty
### Output:
* Shows an empty form

![](https://i.gyazo.com/009925912f6e086ae959a927cd7fe2f2.png)

***

# Test case 6.2, Saving event with too short title
### Input:
* Test case 6.1
* Write "" (nothing) in Title
* Write "This is my note" in Note
* Press Save
### Output:
* Message: "Title is too short, should be at least 1 characters long"
* Shows the form with Note filled in, like "This is my note"

![](https://i.gyazo.com/f7dd93ab6e535be95da3f9582514e6fb.png)

***

# Test case 6.3, Saving note with too short note
### Input:
* Test case 6.1
* Write "Title" in Title
* Write "" (nothing) in Note
* Press Save
### Output:
* Message: "Note is too short, should be at least 1 characters long"
* Shows the form with Title filled in, like "Title"

![](https://i.gyazo.com/1d73bf251a2c735dcbd4b625d550a43c.png)

***

# Test case 6.4, Saving an event is successful
Make sure to remember what day you are adding an event to
### Input:
* Test case 6.1
* Write "Title" in Title
* Write "This is my note" in Note
* Press Save
* Go into the day that you recently added a note to
### Output:
* There should be a form with Title "Title" and Note with "This is my note"

![](https://i.gyazo.com/5357ddcbc34804e3a265f63c2da714df.png)

***

# Test case 7.1, editing an event should create an update button
### Input:
* Test case 6.4
* Go into the same note as you recently created
### Output:
* Shows the form with Title filled in with "Title"
* Shows the form with Note filled in with "This is my note"
* There is a button named "Update"

![](https://i.gyazo.com/f598791f8bfaf5c029f7378680737699.png)

***

# Test case 7.2, successful change of an event
### Input:
* Test case 7.1
* Change Title to "Changed title"
* Change Note to "This is my changed note"
* Press Update
* Go into the same note as you recently changed
### Output:
* Shows the form with Title filled in with "Changed title"
* Shows the form with Note filled in with "This is my changed note"

![](https://i.gyazo.com/52481d617a4ee511aaef5b86bfe49d5c.png)

***

# Test case 7.3, Updating event with too short title
### Input:
* Test case 7.1
* Write "" (nothing) in Title
* Write "This is my changed note" in Note
* Press Update
### Output:
* Message: "Title is too short, should be at least 1 characters long"
* Shows the form with Note filled in, like "This is my changed note"

![](https://i.gyazo.com/0175c2e07d84743469b1642763e0c48a.png)

***

# Test case 7.4, Updating event with too short note
### Input:
* Test case 7.1
* Write "Changed title" in Title
* Write "" (nothing) in Note
* Press Update
### Output:
* Message: "Note is too short, should be at least 1 characters long"
* Shows the form with Title filled in, like "Changed title"

![](https://i.gyazo.com/5953cf3c843b009f0981f95fbda9b436.png)

***