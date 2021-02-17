To document use cases and use case diagram. 

Actors on the system include: Admin, User1, User2

1.	User1 -> Register
2.	User1 -> Login
3.	User1 -> Logout
4.	User1 -> Creates task with a name, priority, description, due date(default is today), a label(from a set?) and assigns it to a list(or project)
a.	Schedule the task for:
    i.	A specific date
    ii.	The following day(tomorrow)
    iii.	The coming weekend
    iv.	One week later
    v.	Or remove the date completely
b.	Set the priority for:
    i.	Highest
    ii.	High
    iii.	Medium
    iv.	Low
5.	User1 -> Creates a subtask for previously set task.
6.	User1 -> Creates a sublist/project of an existing list. (Forming a tree)
7.	User1 -> Attempts to edit User2’s list. (not allowed)
8.	User1 -> Adds a comment to an existing list. (e.g., as a reminder)
9.	User1 -> Divides list into sections, adds title and description to section.
10.	User1 -> Moves item from one section to another in the list. 
11.	User1 -> Archives a list. (No longer appears)
12.	User1 -> Requests an archived list.
13.	Admin -> Login
14.	Admin -> Goes to list and resets User1 password. (Cannot see their lists)
15.	User1 -> Searches:
a.	tasks, subtasks, etc.
b.	sections of a list/project
c.	lists/projects, sublists/projects
d.	labels
16.	 User1 -> filters or sorts list by:
a.	labels (user-created tags associated with items)
b.	priority
c.	due date
17.	

***

***
Use Cases:

Use Case: 2263-01 User1 registers with the platform.

|     	| Action   performed by User1 	|     	| Response from   the system                                                                                                                          	|
|:---:	|-----------------------------	|:---:	|-----------------------------------------------------------------------------------------------------------------------------------------------------	|
| 1.) 	| Clicks [Register]   button  	|     	|                                                                                                                                                     	|
|     	|                             	| 2.) 	| Goes   to Registration page, <br>     displays registration form.                                                                                   	|
| 3.) 	| Enters requested   info.    	|     	|                                                                                                                                                     	|
|     	|                             	| 4.) 	| Verifies   info. If email <br>     already in use, displays <br>     error msg. Else, goes to <br>     login page and displays <br>     login form. 	|
| 5.) 	| Enters requested   info.    	|     	|                                                                                                                                                     	|
|     	|                             	| 6.) 	| Verifies   info. If incorrect,<br>     displays error msg and returns to step 4. Else,<br>     goes to main page.                                                         	|

***

| Use Case: 2263-02 User logs in. |                                                                                                                         |   |   |   |
|---------------------------------|-------------------------------------------------------------------------------------------------------------------------|---|---|---|
| Action Performed by User1       | Response from the system                                                                                                |   |   |   |
| 1. ) Clicks [Login] button      |                                                                                                                         |   |   |   |
|                                 | 2.) Requests user name and password                                                                                     |   |   |   |
| 3.) Enters requested info.      |                                                                                                                         |   |   |   |
|                                 | 4.) Verifies info. If incorrect, alerts the user, and requests correct   info, else logs in and displays the main page. |   |   |   |

***

Use Case: 2263-04   User1 creates task with a name, priority, description, due date(default is today), a label(from a set?) and assigns it to a list(or project)

a.   Schedule the task for:

​                          i.   A specific date

​                          ii.   The following day(tomorrow)

​                         iii.   The coming weekend

​                         iv.   One week later

​                          v.   Or remove the date completely

b.   Set the priority for:

​                          i.   Highest

​                          ii.   High

​                         iii.   Medium

​                         iv.   Low

|     	| Action   performed by User1           	|     	| Response from   the system                                                                                                                                                            	|
|:---:	|---------------------------------------	|-----	|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------	|
| 1.) 	| From   Homepage, clicks "Create Task" 	|     	|                                                                                                                                                                                       	|
|     	|                                       	| 2.) 	| Loads   table with choices for Name; Priority <br>(From Dropdown) options = Highest, High, Medium,<br>Low; Description(textbox); Due date (default = <br>today); Label (From a set);  	|
| 3.) 	| User1 inputs all   relevant data.     	|     	|                                                                                                                                                                                       	|
|     	|                                       	| 4.) 	| Checks   User1 input for validity and completeness<br>if not valid, gives error message and highlights<br>issue for user to retry. If valid, creates task                             	|
|     	|                                       	| 5.) 	| AND assigns it to   list given by user.                                                                                                                                               	|
|     	|                                       	| 6.) 	| Presents   new list view with new task. Edit <br>button presented as well.                                                                                                            	|

***

Use Case: 2263-07   User1 creates a new list or project.

|     	| Action   performed by User1                	|     	| Response from   the system                                                                                  	|
|:---:	|--------------------------------------------	|-----	|-------------------------------------------------------------------------------------------------------------	|
| 1.) 	| From homepage, clicks   "Create New List". 	|     	|                                                                                                             	|
|     	|                                            	| 2.) 	| Loads   table with space to name new list and a<br>     "Create" or "Cancel" button.                        	|
| 3.) 	| Enters name and hits   "Create" button.    	|     	|                                                                                                             	|
|     	|                                            	| 4.) 	| Checks   name != null. Creates new empty list, <br>     changes to inside list with options to "add task".  	|

***

Use Case: 2263-10 User1 moves item from one section in a list to another.

|     	| Action   performed by User1                                                                                                  	|      	| Response from   the system                                                                                	|
|:---:	|------------------------------------------------------------------------------------------------------------------------------	|------	|-----------------------------------------------------------------------------------------------------------	|
| 1.) 	| Starting   in list to be altered. User1 navigates to <br>     section, locates item to be moved and selects <br>     item.   	|      	|                                                                                                           	|
|     	|                                                                                                                              	|  2.) 	| Loads table with   options to edit, delete or move.                                                       	|
| 3.) 	| Selects option to   move item.                                                                                               	|      	|                                                                                                           	|
|     	|                                                                                                                              	|  4.) 	| Dropdown   menu appears with options for <br>     different lists to move it to.                          	|
| 5.) 	| Selects the current   list.                                                                                                  	|      	|                                                                                                           	|
|     	|                                                                                                                              	| 6.)  	| Subsequent   dropdown menu appears with <br>     different sections available to move to.                 	|
| 7.) 	| Selects location to   move item to.                                                                                          	|      	|                                                                                                           	|
|     	|                                                                                                                              	|  8.) 	| Presents   the move about to be performed with<br>     verification request: "Is this correct? YES or NO" 	|
| 9.) 	| Confirms move by   clicking YES.                                                                                             	|      	|                                                                                                           	|
|     	|                                                                                                                              	| 10.) 	| Moves   the item to new section and changes <br>     to that location.                                    	|

***

Use Case: 2263-13 Admin login.

|     	| Action   performed by User1             	|     	| Response from   the system                                                                                                      	|
|:---:	|-----------------------------------------	|-----	|---------------------------------------------------------------------------------------------------------------------------------	|
| 1.) 	| From Homepage, Clicks   "Login" button. 	|     	|                                                                                                                                 	|
|     	|                                         	| 2.) 	| Displays   box requesting "Username" and <br>     "Password".                                                                    	|
| 3.) 	| Enters Username and   Password          	|     	|                                                                                                                                 	|
|     	|                                         	| 4.) 	| Checks   info for validity. If valid, continues to step <br>     5, else returns to step 2 and presents error <br>     message. 	|
|     	|                                         	| 5.) 	| Changes to Admin   users Homepage.                                                                                              	|

***

Use Case: 2263-16 User1 filters or sorts list by:

a.   labels (user-created tags associated with items)

b.   priority

c.   due date

|     	| Action   performed by User1                                                     	|     	| Response from   the system                                                                                   	|
|:---:	|---------------------------------------------------------------------------------	|-----	|--------------------------------------------------------------------------------------------------------------	|
| 1.) 	| Starting in list to be   filtered/sorted. Selects<br>     "Filter/Sort" button. 	|     	|                                                                                                              	|
|     	|                                                                                 	| 2.) 	| Presented with drop down choices   to filter/<br>      sort by: Labels, Priority, Due Date.                  	|
| 3.) 	| Selects method which to filter/sort by.                                         	|     	|                                                                                                              	|
|     	|                                                                                 	| 4.) 	| Filters/sorts list by given   parameter and changes <br>     screen to reflect the new filtered/sorted list. 	|