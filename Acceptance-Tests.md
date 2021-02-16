Per CS 2263 Moodle Instructions:

##### Acceptance Tests

The next step after writing your use case is to determine how you will know that you have successfully implemented this use case in your system. For this, we need to define the acceptance criteria (which will later be used for acceptance testing). The idea here is to work through the Use Case via an example and to consider what it means for this to be acceptable in the user's view. Towards this end we need three things:



1. A set of initial circumstances (GIVEN) - the starting condition of the use case
2. The event that occurs (WHEN) - this is the starting event of the use case
3. The expected result as per the defined behavior of the system (THEN) - this is the expected outcome of the use case
4. If you need more lines for GIVEN, WHEN, or THEN, you can also use the conjunctions AND and BUT.

You then construct a series of these GIVEN-WHEN-THEN statements, for example:

**GIVEN:** A starting balance of $200<br>
**WHEN:** User attempts to withdraw $20<br>
**THEN:** Machine outputs $20 and the user's balance is updated to $180<br>

Thus, you will need to construct several examples for each use case, including for those cases when exceptions or conditions other than the main flow of the use case can occur.

You will need to document your Acceptance Test on a separate wiki page titled "Acceptance Tests". This page should be subdivided into sections where each section corresponds to a single use case (noted by an identifier). The content of the sections should be comprised of the acceptance tests for that use case.

***

Acceptance tests, sub divided by use case and denoted with unique ID same as use case.

***

Use Case: 2263-01 User1 registers with the platform.

**GIVEN:** User has existing account.<br>
**WHEN:** User tries to re-register with the same email.<br>
**THEN:** User receives error message and sent to login.<br>

**GIVEN:** User has no existing account.<br>
**WHEN:** User attempts registration and enters proper information.<br>
**THEN:** Site changes to User Login page.<br>

**GIVEN:** User has no existing account.<br>
**WHEN:** User attempts registration and enters improper information.<br>
**THEN:** Error message displayed and Site returns to form.<br>

***

Use Case: 2263-04 User1 creates task with a name, priority, description, due date(default is today), a label(from a set?) and assigns it to a list(or project)

**GIVEN:** User wishes to create task.<br>
**WHEN:** User fills out form correctly with all required info.<br>
**THEN:** List is displayed with new task included along with edit button.<br>

**GIVEN:** User wishes to create task.<br>
**WHEN:** User fills out form incorrectly with missing required info.<br>
**THEN:** Error message is displayed and User is sent back to info input.<br>

***

Use Case: 2263-07 User1 creates a new list or project.

**GIVEN:** User wishes to create new list.<br>
**WHEN:** User enters name for new list and clicks "Create".<br>
**THEN:** Site changes to inside new empty list with option to "Add Task".<br>

**GIVEN:** User wishes to create new list.<br>
**WHEN:** User does not enter name and hits "Create".<br>
**THEN:** Error message is displayed and user remains at Create list name input.<br>

**GIVEN:** User wishes to create new list.<br>
**WHEN:** User does not enter name and hits "Cancel".<br>
**THEN:** Site changes back to User Homepage.<br>

***

Use Case: 2263-10  User1 moves item from one section in a list to another.

**GIVEN:** User is in list and wishes to move an item from one section to another.<br>
**WHEN:** User follows prompts correctly.<br>
**THEN:** Item is moved to new list and site changes to that location. <br>

**GIVEN:** User is in list and wishes to move an item from one section to another.<br>
**WHEN:** User follows prompts correctly, when presented with confirmation, selects "NO". <br>
**THEN:** Site changes to starting list location with no changes made.. <br>

***

Use Case: 2263-13 Admin login.

**GIVEN:** Admin has account.<br>
**WHEN:** Admin enters login information correctly.<br>
**THEN:** Site changes to Admin Homepage.<br>

**GIVEN:** Admin has account.<br>
**WHEN:** Admin enters login information incorrectly.<br>
**THEN:** Error message is displayed and site remains at login. <br>

(Is email recovery an option here?)

(Should account be locked after number of tries?)

***

Use Case: 2263-16 User1 filters or sorts list by:

a.   labels (user-created tags associated with items)

b.   priority

c.   due date

**GIVEN:** User has existing non-empty list.<br>
**WHEN:** User follows prompts correctly.<br>
**THEN:** List is filtered/sorted by user choices and Site reloads to new sorted list.<br>

***