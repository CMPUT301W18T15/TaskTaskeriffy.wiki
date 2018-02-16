### 1. User Registration

|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | Register an account on TaskTaskeriffy |
|Trigger | User would like to request/provide assistance on a task |
|PreCondition| User has not already registered |
|PostCondition | User is registered to use the app and has an account |
|Flow | 1. User indicated that they would like to create an account. <br> 2. System prompts user to enter information: username, password, and contact information. <br> 3. User submits requested information. <br> 4. System created account and saves corresponding information. <br> 4. User is now registered for TaskTaskeriffy. <br> |
|Exceptions | 3. User does not fill out mandatory field/inputs incorrect data <br> 3.1. The System prompts the user to enter data correctly. <br> 3.2 The system saves this information accordingly. <br> 4. System is unable to save the registration |
|Include | [User Login](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#user-login) |
|Extends | N/A |
|Related Artifacts | [US 03.01.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#user-profile) |

<br>
<br>

### 2. User Login

|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | Log into personal TaskTaskeriffy account |
|Trigger | User would like to access their TaskTaskeriffy account |
|PreCondition| User has registered an account with TaskTaskeriffy |
|PostCondition | User is logged in to use the app |
|Flow | 1.User indicates that they would like to log in. <br> 2. System prompts the user to enter their username and password. <br> 3. User enters their username and password to log in. <br> 4. System processes their request and retrieves account information. <br> 5. User is logged in |
|Exceptions | 3. User does not fill out mandatory fields/fills out incorrect information. <br> 3.1 The system prompts the user to enter/reenter information correctly. <br> 3.2. The system processes their request and retrieves account information. <br> 4. The system does not correctly retrieve their information. <br> |
|Include | N/A |
|Extends | [User Registration](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#1-user-registration) |
|Related Artifacts | [US 03.01.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#user-profile) |

<br>
<br>

### 3. Update Profile

|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | Update contact information in my own profile |
|Trigger | User would like to update his contact information. |
|PreCondition| User is logged into their account |
|PostCondition | User’s account has updated contact information |
|Flow | 1. User indicates that they would like to edit their profile. <br> 2. The system prompts them to edit their contact information. <br> 3. System updates their contact information on their account. |
|Exceptions | 3. System is unable to save the updated contact information |
|Include | [View Contact Information](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#view-contact-information) |
|Extends | N/A |
|Related Artifacts | [US 03.02.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#user-profile) |

<br>
<br>

### 4. View Contact Information


|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | Click on username and view the corresponding contact information |
|Trigger | Click on username displayed in app |
|PreCondition| Owner is in the app and would has a username visible to them |
|PostCondition | The user can see the corresponding contact information |
|Flow | 1. The user can see a username on screen and clicks it. <br> 2. The system processes the request and retrieves corresponding contact information. <br> 3. The user can know see the contact information on their screen. <br> |
|Exceptions | 2. System fails to retrieve data. <br> |
|Include | N/A |	
|Extends | N/A |
|Related Artifacts | [US 03.03.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#user-profile)|

<br>
<br>

### 5. Add Task

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | Add a new task to the task list. |
|Trigger | Task requester has a task need to be done. |
|PreCondition| Task requester knows title, brief description and initial status for the task.|
|PostCondition | Task is added to their task list.|
|Flow | 1.Task Requester indicates that they want to add a task. <br> 2. System prompts for Title, Description, and initial status for the task, with option of attaching photos. <br> 3. Requester will enter details of the task.<br> 4. Requester will decide to cancel adding or save it.<br> 5. System will save details and add item to task list, if Requester decide to save. <br> 6. System will cancel and return to the main page, if Requester decide to cancel the adding.|
|Exceptions | 1. Requester does not fill out mandatory fields or Input doesn’t meet the requirement.<br> 2. System prompts again for details. <br> 3. Requester enters details.<br> 4. System saves details or cancel and return back to main page.<br> 5. <br> 6. System will cancel and return to the main page, if Requester decide to cancel the adding.|
|Include | |	
|Extends | [View List of All Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#15-view-list-of-all-tasks) |
|Related Artifacts | [US 01.01.01 - 01.01.03](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-basics), [US 09.01.01 - 09.03.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#photographs)|

<br>
<br>

### 6. Add A Photo

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | To add an image to a task the Task Requester has posted. |
|Trigger | Task Requester thinks an image would help another user to understand the task. |
|PreCondition| Task Requester would need to have have the picture related to the task ready and have a task already posted.|
|PostCondition | Picture is added to the corresponding task; both the Task Requester and the Task Provider should be able to see this image. |
|Flow | 1.Task Requester indicated that they would like to add a photo. <br> 2. The system prompts the Task Requester to load the image into the app. <br> 3. The Task Requester uploads the image. <br> 4. The system checks that the picture is under the maximum (65536 bytes). <br> 5. System saves this image and attaches it to the corresponding task. <br> |
|Exceptions | 3. File size is too big. <br> 3.1 System prompts the Task Requester to enter a smaller picture. <br> 3.2 Task Requester uploads an appropriate photo. <br> 3.3 System saves photo and attaches it to file.<br> 5. Photo is not correctly stored and presents an error to the Task Requester. <br> |
|Include | N/A |
|Extends | [Update Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#update-task) |
|Related Artifacts | [US 09.01.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#photographs) |

<br>
<br>

###  7. View Photo


|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider, Task Requester |
|Goal | View a photograph from the task detail page as a viewable detail to a task|
|Trigger | Task Provider or Requester click See Picture when viewing task details|
|PreCondition| In task detail page, Task Provider or Requester click see picture button.|
|PostCondition | Task’s attached photograph displays in a new page.|
|Flow | 1. Task Provider or Requester click See Picture. <br> 2. System presents Task Provider or Requester a image as a viewable detail to a task. <br> 3.User can see the photograph or back to the detail page.|
|Exceptions | 2. System fails to load the photograph. <br> 2.1 System display an error <br> 2.2 System return to step 1 (task detail page).
|Include | N/A |	
|Extends | [View Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#view-task) |
|Related Artifacts |[US 09.02.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#photographs)|

<br>
<br>

### 8. View task

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | Task Requester is able to see the detailed attributes of a task in their task list.|
|Trigger |Task Requester click to see details of task in their list. |
|PreCondition| Task Requester holds a task in their list and is aware of which task they would like to view.|
|PostCondition | System displays attributes of task.|
|Flow | 1. Task Requester click task from task list . <br> 2. System pull information from database. <br> 3. System displays detail about the task.<br> |
|Exceptions | 1. Database fails to fetch item.<br> 2. task is not displayed.|
|Include | [View Photo](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#7-view-photo) |	
|Extends | [View List of All Taks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#15-view-list-of-all-tasks), [View List of Bidded Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#16-view-list-of-bidded-tasks), [View Assigned Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#18-view-assigned-tasks), [View myAssigned Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#19-view-myassigned-tasks) |
|Related Artifacts | [US 01.02.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-basics), [US 09.02.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#photographs)|

<br>
<br>

### 9. Delete task


|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | Remove task from task list.|
|Trigger | Task Requester chooses delete the task. |
|PreCondition| Task Requester has a task and is viewing the task.|
|PostCondition | On success, task is removed.
|Flow | 1. Task Requester chooses delete option . <br> 2. System asks Task Requester to confirm. <br> 3. Task Requester confirms or cancels .<br> 4. System deletes task.|
|Exceptions | 1. System fails to delete task<br> 2. Task Requester is notified. |
|Include | [View Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#view-task) |	
|Extends | [View List of All Taks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#15-view-list-of-all-tasks), [View List of Bidded Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#16-view-list-of-bidded-tasks), [View Assigned Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#18-view-assigned-tasks), [View myAssigned Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#19-view-myassigned-tasks) |
|Related Artifacts | [US 01.04.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-basics)|

<br>
<br>


### 10. Update task


|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | Change details about inventory task.|
|Trigger | Task Requester wants to edit task information or change task status.|
|PreCondition| Task Requester has at least one task.|
|PostCondition | task description and details are updated.|
|Flow | 1. Task Requester click an task to view and choose edit option . <br> 2. System prompts Task Requester to edit existing information. <br> 3. Task Requester enter new information .<br> 4. Task Requester choose to save the new data..<br> 5. System updates and displays new info. <br> |
|Exceptions | 1. Task Requester cancels modification.<br> 2. System closes prompt and does not edit data. <br> 3. System fails to save new data.<br> 4. System restores previous data.|
|Include | [View Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#view-task) |	
|Extends | N/A |
|Related Artifacts | [US 01.03.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-basics), [US 07.01.01 - 07.02.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-done) |

<br>
<br>

### 11. Search For Tasks

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | To search the available tasks (requested or bidded) that match the keywords entered. |
|Trigger | Task Provider is looking for a specific type of task that they would like to perform. |
|PreCondition| Task Provider would need to know what kind of task they were searching for. |
|PostCondition | A list of tasks that match the keywords entered by the Task Provider would be displayed on screen.|
|Flow | 1.Task Provider would click on the search bar and type keywords into it. <br> 2. The system would look for and return the task entries that contained these keywords. <br> 3. The system would display these tasks on the screen. <br> 4. The Task Provider may then pick a task if they wish. |
|Exceptions | 2. The system may crash while searching for tasks matching the keywords. |
|Include | N/A |
|Extends | [View myAssigned Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#19-view-myassigned-tasks) |
|Related Artifacts | [US 04.01.01, US 04.02.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#searching) |

<br>
<br>

### 12. Place A Bid

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | To place a bid on an available task of their choosing. |
|Trigger | Task Provider sees a task they would like to provide. |
|PreCondition| Task Provider should know what task they wish to provide and the task have a status of available or bidded. |
|PostCondition | The task should know be updated to reflect the new bid.|
|Flow | 1.Task Provider should select a task and place their bid. <br> 2. The system should update the task to reflect this information. <br> 3. The new information should be displayed on the app. <br> |
|Exceptions | 2. The system may crash while searching for tasks matching the keywords. |
|Include | N/A |
|Extends | [View List of Bidded Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#16-view-list-of-bidded-tasks) |
|Related Artifacts | [US 05.01.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-bidding) |

<br>
<br>

### 13. Accept A Bid

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requestor |
|Goal | Task requester agrees with the money requested by the task provider for a particular task and would like to assign them the task |
|Trigger |Task Requester has been offered a satisfactory bid and would like to accept it |
|PreCondition| 1. Task Requester has logged in <br> 2. Task Requester has created tasks <br> 3. Task Requester has at least 1 bid on the task |
|PostCondition | The bid has been successfully accepted and the task changes status to Assigned.|
|Flow | 1. The Task Requester clicks on a task to view all the bids made. <br> 2. The Task Requester selects the best bid and accepts this one. <br> 3. The system saves the new status of the task and removed all the other bids on this task. <br> 4. The status of the task is changed as the bid has been accepted. |
|Exceptions |  |
|Include | |
|Extends | [View List of Bidded Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#16-view-list-of-bidded-tasks) |
|Related Artifacts | [US 05.06.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-bidding) |

<br>
<br>

### 14. Reject A Bid

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requestor |
|Goal | To reject a bid if unhappy with the price requested or have lower bids |
|Trigger | Task requestor disagrees with the money requested by the task provider for a particular task and would like to reject their bid |
|PreCondition| 1. Task Requestor has logged in <br> 2.Task Requestor has created tasks <br> 3. Task Requestor has at least 1 bid on the task |
|PostCondition | Task Requester has successfully rejected the bid |
|Flow | 1. Task Requester registers or logs in/ <br> 2. Task Requester goes to main page to see their tasks <br> 3. Task Requester clicks on the task to go to the view page <br> 4. Task Requester can see all the bids <br> 5. Task Requester rejects a bid <br> 6. The bid is successfully rejected |
|Exceptions |  |
|Include | N/A |
|Extends | [View List of Bidded Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#16-view-list-of-bidded-tasks) |
|Related Artifacts | [US 05.07.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-bidding) |

<br>
<br>

###  15. View List of All Tasks 

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | View the list of My Tasks |
|Trigger | Task Requester wants to see all of their tasks |
|PreCondition| Task Requester has logged in |
|PostCondition | System presents Task Requester’s list of tasks |
|Flow | 1. Task Requester logs in. <br> 2. Task requester is taken to a list of all their tasks. <br> |
|Exceptions | 2. System fails to retrieve data. <br> 2.1 System notify the user.  
|Include | N/A |	
|Extends | [User Login](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#2-user-login) |
|Related Artifacts | [US 05.04.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-bidding) |
<br>
<br>

###  16. View List of Bidded Tasks 

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | View the list of my tasks with status bided|
|Trigger | Task Requester click to view bided tasks list|
|PreCondition| Task Requester click view bided task list at main page.|
|PostCondition | System presents Task Requester’s list of bided task.|
|Flow | 1. Task Requester click view bided task list at main page. <br> 2. System presents Task Requester’s list of bided task.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.  
|Include | N/A |	
|Extends | [View List of All Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#15-view-list-of-all-tasks) |
|Related Artifacts | [US 05.04.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-bidding) |
<br>
<br>

###  17. View Bids on One Task

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | View the bids on one of task.|
|Trigger | Task Requester click one task in my bided task list |
|PreCondition| In my bided task list, Task Requester click one task to view all bids.|
|PostCondition | System presents Task Requester with all bids on this task.|
|Flow | 1. In my bided task list, Task Requester click one task to view all bids. <br> 2. System presents Task Requester with all bids on this task.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.  
|Include | N/A |	
|Extends | [View Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#8-view-task) |
|Related Artifacts | [US 05.05.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-bidding) |


<br>
<br>

###  18. View Assigned Tasks

|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | view a list of my tasks with status”assigned” and its task provider username, title, status, and accepted bid |
|Trigger | Task Requester click to view the assigned tasks in main page|
|PreCondition| In main page, Task Requester click to view the assigned tasks.|
|PostCondition | System presents Task Requester with a list of my tasks with status”assigned” and each task with its task provider username, title, status, and accepted bid.|
|Flow | 1. In main page, Task Requester click to view the assigned tasks. <br> 2. System presents Task Requester with a list of my tasks with status “assigned” and each task with its task provider username, title, status, and accepted bid.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.  
|Include | N/A |	
|Extends | N/A |
|Related Artifacts | [US 06.02.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-assigned)|



###  19. View myAssigned Tasks

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | View a list of tasks that assigned to me and each task’s requester’s username, title, status, and my accepted bid |
|Trigger | Task Provider click to view the assigned tasks in main page|
|PreCondition| In main page, Task Provider click to view the assigned tasks.|
|PostCondition | System presents Task Provider with a list of tasks assigned to me and each task with its Task Provider’s username, title, status, and my accepted bid.|
|Flow | 1. In main page, Task Provider click to view the assigned tasks. <br> 2. System presents Task Provider with a list of tasks assigned to me and each task with its Task Provider’s username, title, status, and my accepted bid.|
|Exceptions | 1. System fails to retrieve data. <br> 2. System notify the user.|
|Include | N/A |	
|Extends | N/A |
|Related Artifacts | [US 06.01.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#task-assigned)|





<br>
<br>

### 20. View Tasks Within 5 KM

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider |
|Goal | To have a convenient map view to look at all the tasks with status “bidded” or “requested” within 5km of my current location |
|Trigger | Task provider wants to find tasks in his/her area which are geographically convenient and on which he may place a bid.|
|PreCondition| 1. Task Requestor has logged in <br> 2. There is at least 1 task that has the status ”bidded” or “requested” within 5 km of the task provider’s location|
|PostCondition | Task Requestor is able to see the tasks within 5 km of his location|
|Flow | 1. Task Requester requests to view available tasks with 5 km. <br> 2. System returns a map view of all the tasks within 5 km. <br> 3. Task Requester is able to look at all the bidded and requested tasks within 5 km of his current location. |
|Exceptions | 2. System may be unable to retrieve map view.  |
|Include | N/A |	
|Extends | [View All Tasks](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#15-view-list-of-all-tasks) |
|Related Artifacts | [US 10.03.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#geolocation-and-maps) |

<br>
<br>


###  21. Add Geo Map


|Category|Description|
|--------|-----------|
|Participating Actors | Task Requester |
|Goal | Add a geo location on a map as a viewable detail to a task |
|Trigger | Task Requester click add location when adding or updating task|
|PreCondition| When adding or updating task, Task Requester click add location to specify a geolocation to a task.|
| PostCondition | Task’s geo location has been added to the task detail.|
|Flow | 1. Task Requester click add location. <br> 2. System presents Task Requester a map to choose where the task is.| <br> 3.User cancel or confirm adding.| <br> 4. System stores the location and return back or cancel adding and return back.|
|Exceptions | 1. System fails to load the map. <br> 2. System notify the user and return back. 
|Include | N/A |	
|Extends | [Update Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#10-update-task) |
|Related Artifacts | [US 10.01.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#geolocation-and-maps)|

<br>
<br>

###  22. View Map


|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider, Task Requester |
|Goal | View a geo location on a map from the task detail page as a viewable detail to a task|
|Trigger | Task Provider or Requester click Show On Map when viewing task details.|
|PreCondition| In task detail page, Task Provider or Requester click Show On Map button.|
|PostCondition | Task’s specified geo location displays in a new page.|
|Flow | 1. Task Provider or Requester click Show On Map. <br> 2. System presents Task Provider or Requester geo location as a viewable detail to a task. <br> 3.User can see the geo location on a map or back to the task detail page.|
|Exceptions | 2. System fails to load the geo location on map. <br> 2.1 System display an error <br> 2.2 System return to step 1 (task detail page).
| Include | N/A |	
| Extends | [View Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#8-view-task) |
|Related Artifacts | [US 10.02.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#geolocation-and-maps)|

<br>
<br>

### 23. Make Offline Changes

|Category|Description|
|--------|-----------|
|Participating Actors | Task Provider, Task Requester |
|Goal | To add, edit, delete or bid on tasks while not connect to the internet and have those changes be saved when the User reconnects to the network. |
|Trigger | The User would like to edit, create, delete or bid on tasks while not connected to the internet|
|PreCondition| The user would need to not be connected to the internet and want to make changes to their tasks|
|PostCondition | The changes made while offline should be saved when reconnected to the internet. |
|Flow | 1.The user may make changes to tasks while offline. <br> 2. The system should save the changes locally while not connected to the internet. <br> 3. The changes should then be saved in the database when reconnected to the internet. <br> |
|Exceptions | 2. The user may input information incorrectly. <br> 2.1. The system should prompt the user to enter correct information. <br> 2.2 The system will then save these changes locally. <br> 2b. The system may not save the information correctly. |
|Include | [Add Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#5-add-task). [Add A Photo](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#6-add-a-photo), [Update Task](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#10-update-task), [Add Geo Map](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/Use-Cases#21-add-geo-map) |
|Extends | N/A |
|Related Artifacts | [US 08.01.01](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#offline-behavior) |

<br>
<br>

### 24. WOW Factor - In-App Messaging & Calling

|Category|Description|
|--------|-----------|
|Participating Actors | User |
|Goal | To sent private messages to other users in the app |
|Trigger | User would like to communicate with another to discuss tasks |
|PreCondition| Task Requester has assigned a task to a Task Provider |
|PostCondition | Message is securely send between the two users. |
|Flow | 1. User indicated that they would like to send/read a message. <br> 2. The system would retrieve the messages and display them on the screen/send message. <br> 3. User would be able to see the messages on their screen. <br> |
|Exceptions | 1. User may input invalid message. <br> 1.1 The system will prompt the user to enter a valid message. <br> 1.2 The system will then save this message. <br> 2. System cannot correctly retrieve/store data/ <br> 2.1. The system informs the user of this error. <br> |
|Include | N/A |
|Extends | N/A |
|Related Artifacts | [Wow Factor](https://github.com/CMPUT301W18T15/TaskTaskeriffy/wiki/User-Stories#wow-factor) |

<br>
<br>



