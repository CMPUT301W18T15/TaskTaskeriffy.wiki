### User Registration

|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | Register for using TaskTaskeriffy|
|Trigger | User would like to request/provide assistance on a task |
|PreCondition| User has not already registered|
|PostCondition |User is registered to use the app|
|Flow | 1.User fills the username, password, contact information fields <br> 2. User clicks register <br> 3.  User is registered to use TaskTaskeriffy |
|Exceptions | 1. User does not fill out mandatory field <br> 2. System is unable to save the registration |
|Include | Login |
|Extends | |
|Related Artifacts | |

<br>
<br>

### User Login

|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | Log in to use TaskTaskeriffy|
|Trigger | User would like to access his TaskTaskeriffy account |
|PreCondition| User has registered|
|PostCondition |User is logged in to use the app|
|Flow | 1.User registers <br> 2. User enters the  correct username and password to log in <br> 3.   User is logged in|
|Exceptions | 1. User does not fill out mandatory fields <br> 2. User does not fill out correct username password combination |
|Include | |
|Extends | |
|Related Artifacts | |

<br>
<br>

### View Profile


|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | View profile of other users|
|Trigger | user click a user to view profile|
|PreCondition| Owner knows the user name or has the user added.|
|PostCondition | System presents user the profile.|
|Flow | 1. user searches user by name or click a selected user’s name. <br> 2. System displays profile showing the selected user’s info.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.  
|Include | |	
|Extends | |
|Related Artifacts | US 03.03.01<br>As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.|


### Update Profile

|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | Update contact information|
|Trigger | User would like to keep his contact information up to date |
|PreCondition|1. User has registered<br> 2. User has logged in |
|PostCondition |User’s contact information is updated|
|Flow | 1.User registers or clicks “log in” <br> 2. User enters correct username and password on “log in” screen <br> 3. User goes to update fields <br> 4. User enters new contact information <br> 5. User’s contact information is updated and saved |
|Exceptions | System is unable to save the updated contact information |
|Include | |
|Extends | |
|Related Artifacts | |

<br>
<br>

### Add A Picture

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | To add an image to a task the Task Requester has posted. |
|Trigger | Task Requester thinks an image would help another user to understand the task. |
|PreCondition| Task Requester would need to have have the picture related to the task ready and have a task already posted.|
|PostCondition | Picture is added to the corresponding task; both the Task Requester and the Task Provider should be able to see this image. |
|Flow | 1.Task Requester indicated that they would like to add a photo. <br> 2. The system prompts the Task Requester to load the image into the app. <br> 3. The Task Requester uploads the image. <br> 4. The system checks that the picture is under the maximum (65536 bytes). <br> 5. System saves this image and attaches it to the corresponding task. <br> |
|Exceptions | 3. File size is too big. <br> 3.1 System prompts the Task Requester to enter a smaller picture. <br> 3.2 Task Requester uploads an appropriate photo. <br> 3.3 System saves photo and attaches it to file.<br> 5. Photo is not correctly stored and presents an error to the Task Requester. <br> |
|Include | |
|Extends | |
|Related Artifacts | |

<br>
<br>

### Search For Tasks

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | To search the available tasks (requested or bidded) that match the keywords entered. |
|Trigger | Task Provider is looking for a specific type of task that they would like to perform. |
|PreCondition| Task Provider would need to know what kind of task they were searching for. |
|PostCondition | A list of tasks that match the keywords entered by the Task Provider would be displayed on screen.|
|Flow | 1.Task Provider would click on the search bar and type keywords into it. <br> 2. The system would look for and return the task entries that contained these keywords. <br> 3. The system would display these tasks on the screen. <br> 4. The Task Provider may then pick a task if they wish. |
|Exceptions | 2. The system may crash while searching for tasks matching the keywords. |
|Include | |
|Extends | |
|Related Artifacts | |

<br>
<br>

### Placing A Bid

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | To place a bid on an available task of their choosing. |
|Trigger | Task Provider locates a task they would like to provide. |
|PreCondition| Task Provider should know what task they wish to provide and the task have a status of available or bidded. |
|PostCondition | The task should know be updated to reflect the new bid.|
|Flow | 1.Task Provider should select a task and place their bid. <br> 2. The system should update the task to reflect this information. <br> 3. The new information should be displayed on the app. <br> |
|Exceptions | 2. The system may crash while searching for tasks matching the keywords. |
|Include | |
|Extends | |
|Related Artifacts | |

<br>
<br>

### Accept a Bid

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requestor |
|Goal | Task requestor agrees with the money requested by the task provider for a particular task and would like to assign them the task|
|Trigger | User would like to keep his contact information up to date |
|PreCondition|1. Task Requestor has logged in <br> 2. Task Requestor has created tasks <br> 3. Task Requestor has at least 1 bid on the task |
|PostCondition | 1. Task Requestor has succesfully accepted the bid <br> 2. The task changes status to Assigned|
|Flow | 1. Task Requestor registers or logs in <br> 2. Task Requestor goes to main page to see his tasks <br> 3. Task Requestor clicks on the task (list item) to go to the view page <br> 4. Task Requestor can see all the bids on the view page of the particular task <br> 5. Task Requestor accepts a bid <br> 6. The bid is accepted and the status is changed to assigned |
|Exceptions |  |
|Include | |
|Extends | |
|Related Artifacts | |

<br>
<br>

### Reject a Bid

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requestor |
|Goal | To reject a bid if unhappy with the price requested or have lower bids |
|Trigger | Task requestor disagrees with the money requested by the task provider for a particular task and would like to reject their bid |
|PreCondition| 1. Task Requestor has logged in <br> 2.Task Requestor has created tasks <br> 3. Task Requestor has at least 1 bid on the task |
|PostCondition | Task Requestor has successfully rejected the bid|
|Flow | 1. Task Requestor registers or logs in <br> 2. Task Requestor goes to main page to see his tasks <br> 3. Task Requestor clicks on the task (list item) to go to the view page <br> 4. Task Requestor can see all the bids <br> 5. Task Requestor rejects a bid <br> 6. The bid is succesfully rejected |
|Exceptions |  |
|Include | |
|Extends | |
|Related Artifacts | |

<br>
<br>

### Make Offline Changes

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider, Task Requester |
|Goal | To add, edit, delete or bid on tasks while not connect to the internet and have those changes be saved when the User reconnects to the network. |
|Trigger | The User would like to edit, create, delete or bid on tasks while not connected to the internet|
|PreCondition| The user would need to not be connected to the internet and want to make changes to their tasks|
|PostCondition | The changes made while offline should be saved when reconnected to the internet. |
|Flow | 1.The user may make changes to tasks while offline. <br> 2. The system should save the changes locally while not connected to the internet. <br> 3. The changes should then be saved in the database when reconnected to the internet.. <br> |
|Exceptions | 2. The user may input information incorrectly. <br> 2.1. The system should prompt the user to enter correct information. <br> 2.2 The system will then save these changes locally. <br> 2b. The system may not save the information correctly. |
|Include | |
|Extends | |
|Related Artifacts | |

### Add task

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | Add a new task to the task list. |
|Trigger | Task requester has a task need to be done. |
|PreCondition| Task requester knows title, brief description and initial status for the task.|
|PostCondition | Task is added to an my task list.|
|Flow | 1.Task Requester indicates that wanting to add a task. <br> 2. System prompts for Title, Description, and initial status for the task, with option of attaching photos. <br> 3. Requester will enter details of the task.<br> 4. Requester will decide to cancel adding or save it.<br> 5. System will save details and add item to task list, if Requester decide to save. <br> 6. System will cancel and return to the main page, if Requester decide to cancel the adding.|
|Exceptions | 1. Requester does not fill out mandatory fields or Input doesn’t meet the requirement.<br> 2. System prompts again for details. <br> 3. Requester enters details.<br> 4. System saves details or cancel and return back to main page.<br> 5. <br> 6. System will cancel and return to the main page, if Requester decide to cancel the adding.|
|Include | |	
|Extends | |
|Related Artifacts | US 01.01.01<br>As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested. <br>US 01.01.02 (added 2018-02-14) <br>As a task requester, I want the maximum length of the task title to be at least 30 characters. <br>US 01.01.03 (added 2018-02-14) <br>As a task requester, I want the maximum length of the task description to be at least 300 characters. <br>US 09.01.01<br>As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine. <br>US 09.03.01<br>As a sys admin, I want each photograph to be under 65536 bytes in size. <br>|

<br>
<br>

### Delete task


|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | Remove task from task list.|
|Trigger | Task Requester chooses delete the task. |
|PreCondition| Task Requester has a task and is viewing the task.|
|PostCondition | On success, task is removed.
|Flow | 1. Task Requester chooses delete option . <br> 2. System asks Task Requester to confirm. <br> 3. Task Requester confirms or cancels .<br> 4. System deletes task.|
|Exceptions | 1. System fails to delete task<br> 2. Task Requester is notified. |
|Include | |	
|Extends | |
|Related Artifacts |US 01.04.01.<br> As a task requester, I want to delete a task of mine|

<br>
<br>

### View task


|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | Task Requester is able to see the detailed attributes of a task in their task list.|
|Trigger |Task Requester click to see details of task in their list. |
|PreCondition| Task Requester holds a task in their list and is aware of which task they would like to view.|
|PostCondition | System displays attributes of task.|
|Flow | 1. Task Requester click task from task list . <br> 2. System pull information from database. <br> 3. System displays detail about the task.<br> |
|Exceptions | 1. Database fails to fetch item.<br> 2. task is not displayed.|
|Include | |	
|Extends | |
|Related Artifacts | US 01.02.01.<br> As a task requester, I want to view a list of my tasks, with their titles and statuses.<br>US 09.02.01.<br>As a task requester or provider, I want to view any attached photograph for a task.|

<br>
<br>

### Update task


|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | Change details about inventory task.|
|Trigger | Task Requester wants to edit task information or change task status.|
|PreCondition| Task Requester has at least one task.|
|PostCondition | task description and details are updated.|
|Flow | 1. Task Requester click an task to view and choose edit option . <br> 2. System prompts Task Requester to edit existing information. <br> 3. Task Requester enter new information .<br> 4. Task Requester choose to save the new data..<br> 5. System updates and displays new info. <br> |
|Exceptions | 1. Task Requester cancels modification.<br> 2. System closes prompt and does not edit data. <br> 3. System fails to save new data.<br> 4. System restores previous data.|
|Include | |	
|Extends | |
|Related Artifacts | US 01.03.01<br> As a task requester, I want to edit the details for any one of my tasks.<br> US 07.01.01<br> As a task requester, I want to set a task with status: assigned to have status: done, when it is completed. <br> US 07.02.01<br> As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.|

<br>
<br>

### View Tasks Within 5 km

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | To have a convenient map view to look at all the tasks with status “bidded” or “requested” within 5km of my current location|
|Trigger | Task provider wants to find tasks in his/her area which are geographically convenient and on which he may place a bid.|
|PreCondition| 1. Task Requestor has logged in <br> 2. There is at least 1 task that has the status ”bidded” or “requested” within 5 km of the task provider’s location|
|PostCondition | Task Requestor is able to see the tasks within 5 km of his location|
|Flow | 1. Task Requestor registers or logs in <br> 2. Task Requestor goes to map view <br> 3. Task Requestor is able to look at all the bidded and requested tasks within 5 km of his current location |
|Exceptions | |
|Include | |	
|Extends | |
|Related Artifacts | |

<br>
<br>

###  View List of Bided Tasks 

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | View the list of my tasks with status bided|
|Trigger | Task Requester click to view bided tasks list|
|PreCondition| Task Requester click view bided task list at main page.|
|PostCondition | System presents Task Requester’s list of bided task.|
|Flow | 1. Task Requester click view bided task list at main page. <br> 2. System presents Task Requester’s list of bided task.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.  
|Include | |	
|Extends | |
|Related Artifacts | US 05.04.01 <br> As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.|
<br>
<br>

###  View Bids on one task

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | View the bids on one of task.|
|Trigger | Task Requester click one task in my bided task list |
|PreCondition| In my bided task list, Task Requester click one task to view all bids.|
|PostCondition | System presents Task Requester with all bids on this task.|
|Flow | 1. In my bided task list, Task Requester click one task to view all bids. <br> 2. System presents Task Requester with all bids on this task.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.  
|Include | |	
|Extends | |
|Related Artifacts | US 05.05.01<br>As a task requester, I want to view the bids on one of my tasks.|


<br>
<br>

###  View Assigned Tasks

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | view a list of my tasks with status”assigned” and its task provider username, title, status, and accepted bid |
|Trigger | Task Requester click to view the assigned tasks in main page|
|PreCondition| In main page, Task Requester click to view the assigned tasks.|
|PostCondition | System presents Task Requester with a list of my tasks with status”assigned” and each task with its task provider username, title, status, and accepted bid.|
|Flow | 1. In main page, Task Requester click to view the assigned tasks. <br> 2. System presents Task Requester with a list of my tasks with status “assigned” and each task with its task provider username, title, status, and accepted bid.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.  
|Include | |	
|Extends | |
|Related Artifacts | US 06.02.01<br>As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.|



###  View myAssigned Tasks

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | View a list of tasks that assigned to me and each task’s requester’s username, title, status, and my accepted bid |
|Trigger | Task Provider click to view the assigned tasks in main page|
|PreCondition| In main page, Task Provider click to view the assigned tasks.|
|PostCondition | System presents Task Provider with a list of tasks assigned to me and each task with its Task Provider’s username, title, status, and my accepted bid.|
|Flow | 1. In main page, Task Provider click to view the assigned tasks. <br> 2. System presents Task Provider with a list of tasks assigned to me and each task with its Task Provider’s username, title, status, and my accepted bid.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.  
|Include | |	
|Extends | |
|Related Artifacts | US 06.01.01<br>As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.|





<br>
<br>


###  Add Geo Map


|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | Add a geo location on a map as a viewable detail to a task|
|Trigger | Task Requester click add location when adding or updating task|
|PreCondition| When adding or updating task, Task Requester click add location to specify a geolocation to a task.|
| PostCondition | Task’s geo location has been added to the task detail.|
|Flow | 1. Task Requester click add location. <br> 2. System presents Task Requester a map to choose where the task is.| <br> 3.User cancel or confirm adding.| <br> 4. System stores the location and return back or cancel adding and return back.|
|Exceptions | 1. System fails to load the map. <br> 2. System notify the user and return back. 
|Include | |	
|Extends | |
|Related Artifacts | US 10.01.01<br>As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.|

