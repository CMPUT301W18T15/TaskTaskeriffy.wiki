### Post A Picture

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

### Make Offline