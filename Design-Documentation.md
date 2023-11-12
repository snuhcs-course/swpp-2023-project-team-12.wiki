## Document Revision History
[Design Documentation - 2023/11/12, version 1.2] : User Story Updated <br/>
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

### 2. User Stories & User Acceptance Testing

We chose 8 user stories for user acceptance test. 

### 1) Single-Mode – Playing
**As** a user who wants to check running records like distance, time, pace, and running course
**I can** start running in single mode,
**so that** I can check this time's running information.

User Acceptance Criteria : <br/>
**Given** that user starts single mode with willing to check distance, time, pace, and running course,   
**When** the user starts running in single mode -> either turn off phone screen, use another app, or keep on screen on -> comes back to our app,
**Then** the application should have measured and recorded the running data including distance, time, pace, and running map (foreground & background), and show them in neat way to user.

 
### 2) Single-Mode - Missions
**As** a user who wants our app ML model to suggest most challenging and both affordable mission according to one's running history,
**I can** read today's mission provided by the application and start running in single mode,
**so that** I can enjoy a workout that improve running performance and get motivated.

User Acceptance Criteria : <br/>
**Given** one's running records and other people's running records
**When** the user accepts mission suggested by our ML model,  
**Then** the user must feel that suggested mission was reasonable (not overestimated nor underestimated)

### 3) Multi-Mode – Join existing group
**As** a user who prefers competeting with others than running alone in single mode,
**I can** search for rooms that match my criteria (goal distance, time, starting time, or number of participants) on the room list screen,
**so that** I can join a race with other participants.

User Acceptance Criteria : <br/>
**Given** list of existing multimode rooms,
**When** the user select room that match their criteria on the room list screen, 
**Then** the user should be able to join a race with other participants.

### 4) Multi-Mode – Creating group
**As** a user who wants to compete with others in running but can't find a suitable room,
**I can** create a room by setting a group name, distance, start time, and number of participants,
**so that** I can create a group and wait for running mates to join.

User Acceptance Criteria : <br/>
**Given** user's custom desire for group name, distance, start time, and limited number of participants,
**When** the user decides to create new room,  
**Then** the user should be able to create a group just as wanted, and wait until similar running mates to join.

### 5) Multi-Mode – Waiting Screen
**As** a user who has joined a room,
**I can** get noticed few minutes before race starts or leave the room if I decide not to participate,
**so that** I can further freely choose room to be joined, and may not miss running schedule of that room.

User Acceptance Criteria : <br/>
**Given** a user who has joined a room that matches their criteria, 
**When** the user waits for the race to start both on foreground or background 
**Then** the user should see the remaining time until the race begins, and get noticed few minutes before race starts,
**And When** the user decides to leave room,  
**Then** the user should be able to choose new room, and such user should disappear from other group member's waiting screen

### 6) Multi-Mode – Race Screen
**As** a user decided to play race with current running group,
**I can** compete in real-time to reach the goal distance, while monitoring my distance and elapsed time, and other's distance and current race leaders,
**so that** I can adjust my pace based on real-time information and motivate myself through competition.

User Acceptance Criteria : <br/>
**Given** multiple users participating in a running race,  
**When** they check multimode screen, weather after app running in foreground or background,
**Then** the application should provide my running info, as well as real-time race info about others, such as distance covered and race leaders.  

### 7) History
**As** a user who wants to review brief summary of past running records including both singlemode and multimode,
**I can** view my running records shown on neat calender on the history page,
**so that** I can see how my running performance has improved over time and track my consistency.

User Acceptance Criteria : <br/>
**Given** database containing all running records (each saved after a race) both of singlemode and multimode,
**When** the user accesses the custom history page to review them,
**Then** history page provides brief summary of running records such as distance, time, and burned calories, in some day in past or monthly sum of it.

### 8) Reward System
**As** a user who needs extra motivation to continuously exercise,
**I can** earn experience points (exp) to level up, or gain badges by meating some goal criteria while using our app (such as winning multimode race several times),
**so that** user can get some extra motivation by feeling more achievements.

User Acceptance Criteria : <br/>
**Given** undermotivated user,
**When** user successes some desirable goal, completes missions in single mode or competes with others in multi-mode, 
**Then** the user should earn experience points (exp) for leveling up or COOL badges which can lead them to continuously participate
