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
**As** a user who wants to check running records like distance, time, pace, and running course, <br/>
**I can** start running in single mode, <br/>
**so that** I can check this time's running information. <br/>

#### User Acceptance Criteria :
**Given** that user starts single mode with willing to check distance, time, pace, and running course,   <br/>
**When** the user starts running in single mode -> either turn off phone screen, use another app, or keep on screen on -> comes back to our app, <br/>
**Then** the application should have measured and recorded the running data including distance, time, pace, and running map (foreground & background), and show them in neat way to user. <br/>

 
### 2) Single-Mode - Missions
**As** a user who wants our app ML model to suggest most challenging and both affordable mission according to one's running history, <br/>
**I can** read today's mission provided by the application and start running in single mode, <br/>
**so that** I can enjoy a workout that improve running performance and get motivated. <br/>

#### User Acceptance Criteria :
**Given** one's running records and other people's running records <br/>
**When** the user accepts mission suggested by our ML model, <br/>  
**Then** the user must feel that suggested mission was reasonable (not overestimated nor underestimated). <br/>

### 3) Multi-Mode – Join existing group
**As** a user who prefers competeting with others than running alone in single mode, <br/>
**I can** search for rooms that match my criteria (goal distance, time, starting time, or number of participants) on the room list screen, <br/>
**so that** I can join a race with other participants. <br/>

#### User Acceptance Criteria :
**Given** list of existing multimode rooms, <br/>
**When** the user select room that match their criteria on the room list screen,<br/> 
**Then** the user should be able to join a race with other participants.<br/>

### 4) Multi-Mode – Creating group
**As** a user who wants to compete with others in running but can't find a suitable room, <br/>
**I can** create a room by setting a group name, distance, start time, and number of participants, <br/>
**so that** I can create a group and wait for running mates to join. <br/>

#### User Acceptance Criteria :
**Given** user's custom desire for group name, distance, start time, and limited number of participants, <br/>
**When** the user decides to create new room,   <br/>
**Then** the user should be able to create a group just as wanted, and wait until similar running mates to join. <br/>

### 5) Multi-Mode – Waiting Screen
**As** a user who has joined a room, <br/>
**I can** get noticed few minutes before race starts or leave the room if I decide not to participate, <br/>
**so that** I can further freely choose room to be joined, and may not miss running schedule of that room. <br/>

#### User Acceptance Criteria :
**Given** a user who has joined a room that matches their criteria, <br/>
**When** the user waits for the race to start both on foreground or background  <br/>
**Then** the user should see the remaining time until the race begins, and get noticed few minutes before race starts,<br/>
**And When** the user decides to leave room,  <br/>
**Then** the user should be able to choose new room, and such user should disappear from other group member's waiting screen.<br/>

### 6) Multi-Mode – Race Screen
**As** a user decided to play race with current running group,<br/>
**I can** compete in real-time to reach the goal distance, while monitoring my distance and elapsed time, and other's distance and current race leaders,<br/>
**so that** I can adjust my pace based on real-time information and motivate myself through competition.<br/>

#### User Acceptance Criteria :
**Given** multiple users participating in a running race,  <br/>
**When** they check multimode screen, weather after app running in foreground or background,<br/>
**Then** the application should provide my running info, as well as real-time race info about others, such as distance covered and race leaders.  <br/>

### 7) History
**As** a user who wants to review brief summary of past running records including both singlemode and multimode,<br/>
**I can** view my running records shown on neat calender on the history page,<br/>
**so that** I can see how my running performance has improved over time and track my consistency.<br/>

#### User Acceptance Criteria :
**Given** database containing all running records (each saved after a race) both of singlemode and multimode,<br/>
**When** the user accesses the custom history page to review them,<br/>
**Then** history page provides brief summary of running records such as distance, time, and burned calories, in some day in past or monthly sum of it.<br/>

### 8) Reward System
**As** a user who needs extra motivation to continuously exercise,<br/>
**I can** earn experience points (exp) to level up, or gain badges by meating some goal criteria while using our app (such as winning multimode race several times),<br/>
**so that** user can get some extra motivation by feeling more achievements.<br/>

#### User Acceptance Criteria :
**Given** undermotivated user,<br/>
**When** user successes some desirable goal, completes missions in single mode or competes with others in multi-mode, <br/>
**Then** the user should earn experience points (exp) for leveling up or COOL badges which can lead them to continuously participate<br/>
