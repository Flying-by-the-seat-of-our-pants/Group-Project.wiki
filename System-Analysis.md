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
|     	|                             	| 6.) 	| Verifies   info. If incorrect,<br>     displays error msg. Else,<br>     goes to main page.                                                         	|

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