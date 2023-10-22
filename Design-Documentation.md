## Document Revision History
[Design Documentation - 2023/10/22, version 1.1] : Mission Updated <br/>
[Design Documentation - 2023/10/8, version 1.0]
## System Design

### System Architecture

<img src="./docs/images/System Architecture.png">

Our project consists of frontend and backend, and it will depend on external services for some features. Screen view will be implemented with Android Studio. Backend will be built using Django, with model bding MySQL, and our server will be deployed using AWS.

Furthermore, one of the most crucial aspects we need to implement in creating our application is real-time tracking of the user's location and determining whether the user is actually running or using another mode of transportation. To achieve this, we intend to utilize the Google Maps API and the Activity Transition API. By leveraging these tools, we anticipate that we will be able to provide users with more accurate information.

### Class Diagrams and Data Models

**Class Diagram**

<img src="./docs/images/Class Diagram.png">

**Data Models**

<img src="./docs/images/ER_Diagram.png">

This is a ER diagram based on Django. Each tables stands for one Django model, and each pair of varaiable name and type in model stands for field.
### Implementation Details

**Frontend Implementation** 

Details will be provided later
<br/><br/><br/><br/><br/>
**Backend Implementation** 

| Model  |API|GET|POST|PUT|DELETE|   
|---|---|---|---|---|---|
|users|  api/sign_up | x | create new user | x  |   x|
||  api/sign_in |  x | sign in | x  | x  |
||  api/sign_out | sign out |  x | x  | x  |
||  api/user | get user info | x  |  patch user info | x  |
|history|  api/user/history | get user history | save user history |  x | x  |
|| api/user/badges | get badges of a user | save new badge of a user | x  | x |
|missions| api/mission | get mission | x  |  x | x  |



## Testing Plan

### 1. Unit Testing & Integration Testing

Every components, classes, and functions would be tested using following frameworks and libraries. Our aim is to maintain the coverage over 90%.

- Android Studio
  - Unit test : Junit
  - UI test : Espresso

- Django
  - python unit test

### 2. Acceptance Testing

We chose 8 user stories for acceptance test. 

### 1) Single-Mode – Measuring Running Records
**As** a user who wants to check running records like distance, time, and pace,
**I can** start running in single mode,
**so that** I can record and save my running data for future reference.

User Acceptance Criteria : <br/>
**Given** a user who wants to check running records like distance, time, and pace.  
**When** the user starts running in single mode.  
**Then** the application should measure and record the running data, including distance, time, and pace.  
**And** the running data should be saved for future reference.

### 2) Single-Mode - Missions
**As** a user who wants to make running more engaging,
**I can** read today's mission provided by the application and start running in single mode,
**so that** I can enjoy a workout that involves more than just time and distance.

User Acceptance Criteria : <br/>
**Given** a user who wants to make running more engaging.  
**When** the user read goals and starts running in single mode, completing the mission provided by the application.  
**Then** the user should be able to enjoy a workout that involves more than just time and distance.  
**And** upon completing a mission, the user should receive rewards or badges.


### 3) Multi-Mode – Create Room
**As** a user who wants to compete with others in running but can't find a suitable room,
**I can** create a room by setting a group name, distance, start time, number of participants, tags, and more,
**so that** I can create a virtual space where I can run the distance I want at the time I choose.

User Acceptance Criteria : <br/>
**Given** a user who wants to compete with others in running but can't find a suitable room.  
**When** the user creates a room by setting a group name, distance, start time, number of participants, tags, and more.  
**Then** the user should be able to create a virtual space where they can run the desired distance at the chosen time.

### 4) Multi-Mode – Room List
**As** a user who wants to compete with others,
**I can** search for rooms that match my criteria on the room list screen,
**so that** I can join a race with other participants.

User Acceptance Criteria : <br/>
**Given** a user who wants to compete with others.  
**When** the user searches for rooms that match their criteria on the room list screen.  
**Then** the user should be able to view a list of rooms that meet their criteria.  
**And** the user should be able to join a race with other participants.


### 5) Multi-Mode – Waiting Screen
**As** a user who has joined a room that matches my criteria,
**I can** wait until the race starts and leave the room if I decide not to participate,
**so that** I can see the remaining time until the race begins and who else is participating.


User Acceptance Criteria : <br/>
**Given** a user who has joined a room that matches their criteria.  
**When** the user waits for the race to start.  
**Then** the user should see the remaining time until the race begins.  
**And** the user should be able to leave the room if they decide not to participate.  
**And** the user should be able to view a list of other participants.



### 6) Multi-Mode – Race Screen
**As** a user participating in a running race,
**I can** compete in real-time to reach the goal distance quickly while monitoring my distance and elapsed time,
**so that** I can adjust my pace based on real-time information and motivate myself through competition.


User Acceptance Criteria : <br/>
**Given** a user participating in a running race.  
**When** the user competes in real-time to reach the goal distance quickly.  
**Then** the application should provide real-time data such as distance covered, elapsed time, and rankings.  
**And** the user should be able to adjust their pace based on real-time information.

### 7) Reward System
**As** a user who needs extra motivation for exercise,
**I can** earn experience points (exp) and badges by completing missions in single mode or competing with others in multi-mode,
**so that** I can level up and feel a sense of achievement by collecting badges.

User Acceptance Criteria : <br/>
**Given** a user who needs extra motivation for exercise.  
**When** the user completes missions in single mode or competes with others in multi-mode.  
**Then** the user should earn experience points (exp) and badges.  
**And** the user should be able to level up and collect badges, providing a sense of achievement.


### 8) History
**As** a user who wants to review past running records,
**I can** view my running records on the history page,
**so that** I can see how my running performance has improved over time and track my consistency.

User Acceptance Criteria : <br/>
**Given** a user who wants to review past running records.  
**When** the user accesses the history page.  
**Then** the user should be able to view their running records.  
**And** the user should see how their running performance has improved over time and track their consistency.