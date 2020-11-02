## First meeting
The first step was to identify what user-stories were necessary to implement within the client of the mini-project. <br/> 
Each of the identified user-story was added to the repositories as issues and divided into 3 sprints as milestones. 
##### Sprint Retrospective
After each sprint, the group members had a meeting where each of the completed user-stories where described by the contributor. <br/>
The meeting also contained an evaluation of the next sprint related to assigning members to planned user-stories and to see if new has been revealed.

## Sprint board (1th edition):

Sprint 1  | Sprint 2  | Sprint 3
  ---     |   ---     |   ---
[#1 Connect to server](https://github.com/niiicolai/med3-miniproject-client/issues/1) | [#3 Send and receive messages to/from server](https://github.com/niiicolai/med3-miniproject-client/issues/3) | None 
[#2 Close Connection](https://github.com/niiicolai/med3-miniproject-client/issues/2) | None | None 

#### Retrospective summary:
1. The close connection couldn't be completed without some functionality for sending a command. (*Moved to sprint 3*)
2. The client should be able to both read and write at the same time, to recieve messages in real-time. <br/>
The client should, therefore, implement a Runnable `Read` and `Write` class.
3. The user should be able to specifiy some user info such as username.

## Sprint board (2th edition):

Sprint 1  | Sprint 2  | Sprint 3
  ---     |   ---     |   ---
[#1 Connect to server](https://github.com/niiicolai/med3-miniproject-client/issues/1) | [#6 Read a message from the server in a thread](https://github.com/niiicolai/med3-miniproject-client/issues/6) | [#8 Client info](https://github.com/niiicolai/med3-miniproject-client/issues/8)
[#2 Close Connection](https://github.com/niiicolai/med3-miniproject-client/issues/2) | [#7 Write a message to the server in a thread](https://github.com/niiicolai/med3-miniproject-client/issues/7)| [#9 Close data streams in threads when the connection close](https://github.com/niiicolai/med3-miniproject-client/issues/9)

#### Retrospective summary:
1. The user should be able to specify a port and localhost on startup to specify the server they wants to connect to.
2. The client should send a username as the first message to the server. The user should, therefore, also be able <br/>
to specify a username on startup.

## Sprint board (3th edition):

Sprint 1  | Sprint 2  | Sprint 3
  ---     |   ---     |   ---
[#1 Connect to server](https://github.com/niiicolai/med3-miniproject-client/issues/1) | [#6 Read a message from the server in a thread](https://github.com/niiicolai/med3-miniproject-client/issues/6) | [#8 Client info](https://github.com/niiicolai/med3-miniproject-client/issues/8)
[#2 Close Connection](https://github.com/niiicolai/med3-miniproject-client/issues/2) | [#7 Write a message to the server in a thread](https://github.com/niiicolai/med3-miniproject-client/issues/7)| [#9 Close data streams in threads when the connection close](https://github.com/niiicolai/med3-miniproject-client/issues/9)
None | None | [#10 Allow the client to specify the IP address and PORT before connecting](https://github.com/niiicolai/med3-miniproject-client/issues/10)
None | None | [#13 Modify Client.java to use the setup class](https://github.com/niiicolai/med3-miniproject-client/issues/13)
