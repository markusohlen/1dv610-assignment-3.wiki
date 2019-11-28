[create an anchor](#anchors-in-markdown)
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
* Select a new month that isn't now
* Press Change month
### Output:
* The days in the selected month is generated
![](https://i.gyazo.com/35dea667d78cdcd0c8532f1df37f58f2.png)

***
# Test case 6.1, Show create new note form
### Input:
* Test case 1.7
* Press on different days until you find one that is empty
* Write "" (nothing) in Title
* Write "This is my note" in Note
* Press Save
### Output:
* Message: "Title is too short, should be at least 1 characters long"
* Shows the form with Note filled in, like "This is my note"

![](https://i.gyazo.com/605a7786a7ec33c5280a4d81b9ba620a.png)

***

# Test case 6.2, Saving note with too short title
### Input:
* Test case 1.7
* Press on different days until you find one that is empty
* Write "" (nothing) in Title
* Write "This is my note" in Note
* Press Save
### Output:
* Message: "Title is too short, should be at least 1 characters long"
* Shows the form with Note filled in, like "This is my note"

![](https://i.gyazo.com/605a7786a7ec33c5280a4d81b9ba620a.png)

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

![](https://i.gyazo.com/605a7786a7ec33c5280a4d81b9ba620a.png)

***

# Test case 6.4, Saving a note is successful
Make sure to remember what day you are adding a note to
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

# Test case 7.2, successful change of a note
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

# Test case 7.2, Saving note with too short title
### Input:
* Test case 1.7
* Press on different days until you find one that is empty
* Write "" (nothing) in Title
* Write "This is my note" in Note
* Press Save
### Output:
* Message: "Title is too short, should be at least 1 characters long"
* Shows the form with Note filled in, like "This is my note"

![](https://i.gyazo.com/605a7786a7ec33c5280a4d81b9ba620a.png)

***

# Test case 7.3, Saving note with too short note
### Input:
* Test case 1.7
* Press on different days until you find one that is empty
* Write "Title" in Title
* Write "" (nothing) in Note
* Press Save
### Output:
* Message: "Note is too short, should be at least 1 characters long"
* Shows the form with Title filled in, like "Title"

![](https://i.gyazo.com/605a7786a7ec33c5280a4d81b9ba620a.png)

***

# Test case 7.4, Saving a note is successful
Make sure to remember what day you are adding a note to
### Input:
* Test case 6.1
* Write "Title" in Title
* Write "This is my note" in Note
* Press Save
* Go into the day that you recently added a note to
### Output:
* There should be a form with Title "Title" and Note with "This is my note"

![](https://i.gyazo.com/5357ddcbc34804e3a265f63c2da714df.png)