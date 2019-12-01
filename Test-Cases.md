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
* Test case 1.7
* Press on different days until you find one that is empty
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