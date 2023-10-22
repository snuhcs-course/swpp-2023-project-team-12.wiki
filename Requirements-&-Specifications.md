## Document Revision History
[Design Documentation - 2023/10/22, version 1.1] : Mission Updated <br/>
[Design Documentation - 2023/10/8, version 1.0]
## Project Abstract
&emsp;We are an application that motivates people who want to run in various ways, helping them lead healthier lives. Our main features include providing two modes (Single Mode, Multi-Mode) of running sessions. In Single Mode, users can track their running distance, pace, elapsed time, and more. Additionally, the application offers its own machine learned missions to provide motivation and add fun to running for those who need it or simply want to enjoy a more engaging experience. In Multi-Mode, users can remotely compete in running races with other application users. While their competitors may not be physically nearby, we create a virtual space that simulates the experience of running together, enhancing users' performance. Upon successful completion of their runs, we reward them with experience points (exp) to further motivate their journey to a healthier lifestyle.
- Customer
<br/>&emsp; - Everyone willing to run (with other people)
<br/> &emsp; - People who need motivation for running 
<br/> &emsp; - People who want to show of their records
<br/> &emsp; - People who want to build daily running routine

## Competitive Landscape

|   |Nike Run Club|Run Day|Ours|   
|---|---|---|---|
|Single-Mode Measuring Running Record|  O | O  |  O |
|Single-Mode Missions|  X |  X | O  |
|Multi-Mode Real-time Race|  X | O  |  O |
|Reward System - leveling| X | X |  O |
|Reward System - badge| O | O |  O |



## Functional Requirements - Use Cases

### 1. Sign In
**Goal**: Authenticate a user with an account.

**Primary Actor**: User with an account.

**Scope**: RunUs authentication system.

**Level**: User

**Precondition**: User has an existing account.

**Success End**: User successfully signs in and gains access to their account.

**Failure End**: User fails to sign in and does not gain access.

**Trigger**: User initiates the sign-in process.

**Main Success Scenario**:
1. User provides their email and password.
2. System verifies the provided credentials.
3. If the credentials are valid, the user gains access to their account.

**Extensions (Error Scenarios)**:
- If the provided email or password is incorrect, the system displays an error message.

**Variations (Alternative Scenarios)**:
- None.

### 2. Sign Up

**Goal**: Create a new user account.

**Primary Actor**: User without an account.

**Scope**: RunUs registration system.

**Level**: User

**Precondition**: User does not have an existing account.

**Success End**: User successfully creates a new account.

**Failure End**: User is unable to create a new account.

**Trigger**: User initiates the registration process.

**Main Success Scenario**:
1. User provides required information, including email, password, height, weight, gender, etc.
2. System validates the provided information.
3. If the information is valid, the system creates a new user account.

**Extensions (Error Scenarios)**:
- If the provided email is already registered, the system informs the user to choose a different email.
- If any required information is missing or invalid, the system prompts the user to correct it.

**Variations (Alternative Scenarios)**:
- None.

### 3. Find Password

**Goal**: Reset the user's password.

**Primary Actor**: User who has forgotten login information.

**Scope**: RunUs authentication system.

**Level**: User

**Precondition**: User has forgotten their sign-in information.

**Success End**: User successfully resets their password.

**Failure End**: User is unable to reset their password.

**Trigger**: User initiates the password recovery process.

**Main Success Scenario**:
1. User provides their registered email address.
2. System verifies the email address.
3. If the email address is valid, the system sends an authentication code to the user's email.
4. User receives the code and enters it on the application's authentication screen.
5. If the code is correct, the user is allowed to reset their password.

**Extensions (Error Scenarios)**:
- If the provided email address is not registered, the system informs the user to provide a valid email.
- If the code entered is incorrect, the system displays an error message.

**Variations (Alternative Scenarios)**:
- None.

### 4. Single-Mode – Measuring Running Records

**Goal**: Record and save running data for future reference.

**Primary Actor**: User who wants to check running records (Runner).

**Scope**: Single mode.

**Level**: User

**Precondition**: User is prepared for running session.

**Success End**: Running data is recorded and saved successfully.

**Failure End**: Running data is not recorded or saved.

**Trigger**: User starts single mode.

**Main Success Scenario**:
1. User signs in to the application.
2. User presses the single mode tab.
3. System recommends goals such as distance, time, and pace.
4. User starts running.
5. Application measures and records running data (distance, time, pace).
6. User finishes running.
7. Running data is saved in the user's profile for future reference.

**Extensions (Error Scenarios)**:
1. If the GPS signal is lost during the run, the application informs the user and attempts to reestablish the signal.
2. If the user pauses or stops the run, the application provides options to resume or end the session.
3. In the event that the application determines that the user is using a different mode of transportation instead of running, it can pause the tracking of the running record.

**Variations (Alternative Scenarios)**:
- None.

### 5. Single-Mode - Missions

**Goal**: Engage the user in running through missions.

**Primary Actor**: User who wants to make running more engaging.

**Scope**: Single mode.

**Level**: User

**Precondition**: User has checked today's mission and started a running session.

**Success End**: User successfully completes a mission during their run.

**Failure End**: User does not complete the mission.

**Trigger**: User is prepared for a running session.

**Main Success Scenario**:
1. User checks their missions for each running session.
2. User starts running.
3. Application tracks the progress of missions.
4. Upon completion of a mission, when the user finishes the running session, they receive rewards or badges.

**Extensions (Error Scenarios)**:
1. If the user fails to complete a mission during the running session, they cannot earn exp from completing the mission.

**Variations (Alternative Scenarios)**:
- None.

### 6. Multi-Mode – Create Room

**Goal**: Allow users to create a virtual running room.

**Primary Actor**: User who wants to compete with others.

**Scope**: Multi-mode.

**Level**: User

**Precondition**: User wants to create a room for running.

**Success End**: User successfully creates a running room.

**Failure End**: User is unable to create a room.

**Trigger**: User initiates the room creation process.

**Main Success Scenario**:
1. User sets parameters such as group name, distance, start time, number of participants, tags, etc.
2. Application validates the information.
3. If the information is valid, the user successfully creates a running room.

**Extensions (Error Scenarios)**:
- If the user provides invalid or incomplete information, the application prompts them to correct it.

**Variations (Alternative Scenarios)**:
- None.

### 7. Multi-Mode – Room List

**Goal**: Allow users to find and join running races.

**Primary Actor**: User who wants to compete with others.

**Scope**: Multi-mode within the running application.

**Level**: User.

**Precondition**: User wants to find and join a running race.

**Success End**: User successfully finds and joins a running room.

**Failure End**: User is unable to find or join a room.

**Trigger**: User initiates the search for running rooms.

**Main Success Scenario**:
1. User sets criteria for finding a running room.
2. Application displays a list of rooms matching the criteria.
3. User selects a room and joins it.

**Extensions (Error Scenarios)**:
- If there are no rooms that match the user's criteria, they can create a room.

**Variations (Alternative Scenarios)**:
- None.

### 8. Multi-Mode – Waiting Screen

**Goal**: Provide users with a waiting screen before the race starts.

**Primary Actor**: User who has joined a running room.

**Scope**: Multi-mode

**Level**: User

**Precondition**: User has joined a running room and is waiting for the race to begin.

**Success End**: User successfully views the waiting screen.

**Failure End**: User exits the room or experiences issues with the waiting screen.

**Trigger**: User enters a room and is awaiting the start of the race.

**Main Success Scenario**:
1. User enters the room and is directed to the waiting screen.
2. User views information about the room, including the remaining time until the race starts and a list of participants.
3. User can choose to leave the room if they decide not to participate.

**Extensions (Error Scenarios)**:
- If the user experiences technical issues with the waiting screen, they may choose to exit the room.

**Variations (Alternative Scenarios)**:
- None.

### 9. Multi-Mode – Race Screen

**Goal**: Enable users to compete in real-time running races.

**Primary Actor**: User participating in a running race (Runner).

**Scope**: Multi-mode.

**Level**: User.

**Precondition**: Race with such conditions has started.

**Success End**: User successfully competes in the race, reaching the goal distance.

**Failure End**: User is unable to complete the race or decides to exit.

**Trigger**: User starts a running race.

**Main Success Scenario**:
1. User competes in real-time to reach the goal distance quickly.
2. Application provides real-time data such as distance covered, elapsed time, and rankings.
3. User adjusts their pace based on real-time information.

**Extensions (Error Scenarios)**:
- If the user decides to exit the race before completion, they may do so.
- In the event that the application determines that the user is using a different mode of transportation instead of running, it can pause the tracking of the running record. 

**Variations (Alternative Scenarios)**:
- None.

### 10. Reward System

**Goal**: Motivate users through an incentive system.

**Primary Actor**: User needing extra motivation for exercise.

**Scope**: Running application's reward system.

**Level**: User goal level.

**Precondition**: User completes missions or participates in races.

**Success End**: User earns experience points (exp) and badges.

**Failure End**: User does not earn rewards or badges.

**Trigger**: User completes missions or participates in races.

**Main Success Scenario**:
1. User completes missions or participates in races.
2. User earns experience points (exp) and badges as a reward for their achievements.

**Extensions (Error Scenarios)**:
- If the user fails to complete missions or races, they may not earn rewards.

**Variations (Alternative Scenarios)**:
- None.

### 11. History

**Goal**: Allow users to review their past running records.

**Primary Actor**: User who wants to review their running history (Runner).

**Scope**: Running application's history feature.

**Level**: User goal level.

**Precondition**: User wants to access their running history.

**Success End**: User successfully views their running records.

**Failure End**: User encounters issues accessing their history.

**Trigger**: User initiates the process to view their running history.

**Main Success Scenario**:
1. User accesses the history section of the application.
2. User views their running records, including past distances, times, and performance trends.

**Extensions (Error Scenarios)**:
- None.

**Variations (Alternative Scenarios)**:
- None.


## Functional Requirements - User Stories

### 1. Sign In
**As** a user with an account,
**I can** submit my email and password to authenticate myself,
**so that** I can retrieve my application usage records from the database.

User Acceptance Criteria : **Given** a user with an account.  
**When** the user submits their email and password to authenticate themselves.  
**Then** the system should verify the provided credentials.  
**And** if the credentials are valid, the user should gain access to their account.  
**And** the user should be able to retrieve their application usage records from the database.



### 2. Sign Up
**As** a user without an account,
**I want** to input my email, password, height, weight, gender, and more,
**so that** the application can create a new account for me after confirming ownership of the provided email.

User Acceptance Criteria : <br/>
**Given** a user without an account.  
**When** the user inputs their email, password, height, weight, gender, and more.  
**And** the application confirms ownership of the provided email.  
**Then** the application should create a new account for the user.

### 3. Find Password
**As** a user who has forgotten login information,
**I want** to enter my email address and receive an authentication code to my email,
**so that** I can reset my password by entering the code on the application's authentication screen.

User Acceptance Criteria : <br/>
**Given** a user who has forgotten login information.  
**When** the user enters their email address.  
**Then** the system should send an authentication code to the user's email.  
**And** the user should be able to reset their password by entering the code on the application's authentication screen.


### 4. Single-Mode – Measuring Running Records
**As** a user who wants to check running records like distance, time, and pace,
**I can** start running in single mode,
**so that** I can record and save my running data for future reference.

User Acceptance Criteria : <br/>
**Given** a user who wants to check running records like distance, time, and pace.  
**When** the user starts running in single mode.  
**Then** the application should measure and record the running data, including distance, time, and pace.  
**And** the running data should be saved for future reference.

### 5. Single-Mode - Missions
**As** a user who wants to make running more engaging,
**I can** read today's mission provided by the application and start running in single mode,
**so that** I can enjoy a workout that involves more than just time and distance.

User Acceptance Criteria : <br/>
**Given** a user who wants to make running more engaging.  
**When** the user read goals and starts running in single mode, completing the mission provided by the application.  
**Then** the user should be able to enjoy a workout that involves more than just time and distance.  
**And** upon completing a mission, the user should receive rewards or badges.



### 6. Multi-Mode – Create Room
**As** a user who wants to compete with others in running but can't find a suitable room,
**I can** create a room by setting a group name, distance, start time, number of participants, tags, and more,
**so that** I can create a virtual space where I can run the distance I want at the time I choose.

User Acceptance Criteria : <br/>
**Given** a user who wants to compete with others in running but can't find a suitable room.  
**When** the user creates a room by setting a group name, distance, start time, number of participants, tags, and more.  
**Then** the user should be able to create a virtual space where they can run the desired distance at the chosen time.


### 7. Multi-Mode – Room List
**As** a user who wants to compete with others,
**I can** search for rooms that match my criteria on the room list screen,
**so that** I can join a race with other participants.

User Acceptance Criteria : <br/>
**Given** a user who wants to compete with others.  
**When** the user searches for rooms that match their criteria on the room list screen.  
**Then** the user should be able to view a list of rooms that meet their criteria.  
**And** the user should be able to join a race with other participants.


### 8. Multi-Mode – Waiting Screen
As a user who has joined a room that matches my criteria,
I can wait until the race starts and leave the room if I decide not to participate,
so that I can see the remaining time until the race begins and who else is participating.


User Acceptance Criteria : <br/>
**Given** a user who has joined a room that matches their criteria.  
**When** the user waits for the race to start.  
**Then** the user should see the remaining time until the race begins.  
**And** the user should be able to leave the room if they decide not to participate.  
**And** the user should be able to view a list of other participants.



### 9. Multi-Mode – Race Screen
**As** a user participating in a running race,
**I can** compete in real-time to reach the goal distance quickly while monitoring my distance and elapsed time,
**so that** I can adjust my pace based on real-time information and motivate myself through competition.


User Acceptance Criteria : <br/>
**Given** a user participating in a running race.  
**When** the user competes in real-time to reach the goal distance quickly.  
**Then** the application should provide real-time data such as distance covered, elapsed time, and rankings.  
**And** the user should be able to adjust their pace based on real-time information.



### 10. Reward System
**As** a user who needs extra motivation for exercise,
**I can** earn experience points (exp) and badges by completing missions in single mode or competing with others in multi-mode,
**so that** I can level up and feel a sense of achievement by collecting badges.

User Acceptance Criteria : <br/>
**Given** a user who needs extra motivation for exercise.  
**When** the user completes missions in single mode or competes with others in multi-mode.  
**Then** the user should earn experience points (exp) and badges.  
**And** the user should be able to level up and collect badges, providing a sense of achievement.


### 11. History
***As*** a user who wants to review past running records,
**I can** view my running records on the history page,
**so that** I can see how my running performance has improved over time and track my consistency.

User Acceptance Criteria : <br/>
**Given** a user who wants to review past running records.  
**When** the user accesses the history page.  
**Then** the user should be able to view their running records.  
**And** the user should see how their running performance has improved over time and track their consistency.

## Non-functional Requirements
Details will be provided later

## User Interface Requirements
### All Screens with arrows
<img src="./docs/images/WireFrame - All Screens.png">

### Start Screen
<img src="./docs/images/WireFrame_Specific_Start Screen.png">

### Sign Up Screens
<img src="./docs/images/WireFrame_Specific_Sign Up.png">

### Sign In Screens
<img src="./docs/images/WireFrame_Specific_Sign In.png">

### Find Password Screens
<img src="./docs/images/WireFrame_Specific_Find Password.png">

### Main Screen & Missions Screen
<img src="./docs/images/WireFrame_Specific_Main Screen & Missions Screen.png">

### MyPage Screens
<img src="./docs/images/WireFrame_Specific_MyPage.png">

### Single Mode Screens
<img src="./docs/images/WireFrame_Specific_Single Mode.png">

### Multi Mode Screens
<img src="./docs/images/WireFrame_Specific_Multi Mode.png">

### History Screen
<img src="./docs/images/WireFrame_Specific_History.png">