# UC1 Authenticate user
### Main scenario
1. Starts when a user wants to authenticate.
2. System asks for username, password, and if system should save the user
credentials
3. User provides username and password
4. System authenticates the user and presents that authentication succeeded
### Alternative Scenarios
* 3a. User wants the system to keep user credentials for easier login.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; a. The system authenticates the user and presents that the
authentication succeeded and that the user credentials was
saved.

● 4a. User could not be authenticated

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. System presents an error message

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ii. Step 2 in main scenario
***
# UC2 Logging out an authenticated user
### Preconditions
A user is authenticated. Ex. UC1, UC3
### Main scenario
1. Starts when a user no longer wants to be logged in
2. The system present a logout choice
3. User tells the system he wants to log out.
4. The system logs the user out and presents a feedback message
***

# UC3 Authentication with saved credentials
### Precondition
UC1. 3a User wants the system to keep user credentials for easier login.
### Main scenario
1. Starts when a user wants to authenticate with saved credentials
2. System authenticated the user and presents that the authentication
succeeded and that it happened with saved credentials.
### Alternative Scenarios
● 2a. The user could not be authenticated (to old credentials > 30 days) (Wrong
credentials), Manipulated credentials
1. System presents error message
2. Step 2 in UC1.
***

# UC4. Register a new user
### Main scenario
1. Starts when a user wants to create login-credentials
2. System ask for username and password
3. User provides username and password
4. System saves the credentials and presents a success message
### Alternative Scenarios
● 4a. Credentials could not be registered (Username already used, wrong
username format, Wrong password format.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. System presents an error message

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ii. Step 2 in main scenario.

***
# UC5 Select new month
### Preconditions
A user is authenticated. Ex. UC1, UC3
### Main scenario
1. Starts when a user has logged in.
2. System asks for month
3. User selects desired month
4. System prints all days in the selected month
### Alternative Scenarios
● 3a. User wants to keep current month

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. System selects current month as default
***

# UC6 Add event to day
### Preconditions
A user is authenticated. Ex. UC1, UC3 and has correct month UC5
### Main scenario
1. User presses desired day
2. System shows a form with title, message and a save button
3. User adds desired text to title and message, then save
4. System saves the form to a database
5. User returns to the view where all days are shown
### Alternative Scenarios
● 4a. System cannot save (inappropriate charters in the form)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. System shows error message

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ii. Step 2 in Main scenario

***

# UC7 Change an event
### Preconditions
A user is authenticated. Ex. UC1, UC3 and has added an event UC6
### Main scenario
1. User presses a day where an event has been added
2. System shows a form with title, message and an update button
3. User changes the form
4. User presses update
5. System updates the event
### Alternative Scenarios
● 5a. System cannot update (bad input for title or message)

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. System shows error message

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ii. Step 2 in Main scenario

***

# UC8 Delete an event
### Preconditions
A user is authenticated. Ex- UC1, UC3 and has a correct month UC5
### Main scenario
1. User presses desired day
2. System shows a form with title, message, delete and a save button
3. User presses delete
4. System prompts for confirmation
5. User accepts confirmation
6. System deletes the event
### Alternative Scenarios
* 5a. User declines confirmation

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; i. System doesn't delete the event
