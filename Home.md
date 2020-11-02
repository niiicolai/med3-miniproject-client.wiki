This repository contains the code for the client for the mini-project.
The goal of this specific mini-project is to build a real-time server supporting 3+ clients that can communicate with each other. The client should be able to create, join, find, and close a lobby. A lobby represents a broadcast room for a specific group of clients, and a client may therefore only be able to communicate with other clients in the same lobby. This repository is developed by [Martin Moeskjaer](https://github.com/Rezeth), [Anne Sophia Sachi Yhlen](https://github.com/annesophiayhlen), and [Nicolai Berg Andersen](https://github.com/niiicolai).

## [Server](https://github.com/niiicolai/med3-miniproject-server/wiki)
A link to the server's wiki.

## [Install & usage](https://github.com/niiicolai/med3-miniproject-client/wiki/Install-&-usage)
A description of how to download, install, and use the client.

## [SCRUM](https://github.com/niiicolai/med3-miniproject-client/wiki/SCRUM)
SCRUM is used to manage this project, a more specified description of the process can be seen on the SCRUM page.

## [Communication Protocol](https://github.com/niiicolai/med3-miniproject-client/wiki/Communication-Protocol)
To enable internet communication between the server and client, the server provides a TCP service using the ServerSocket class, which the client connects to, using the Socket class.

## [Client.java](https://github.com/niiicolai/med3-miniproject-client/wiki/Client.java)
The Client starts the setup flow and afterward it makes a TCP connection to the specified port and host.

## [Setup.java](https://github.com/niiicolai/med3-miniproject-client/wiki/Setup.java)
Allows the user to specify a host and port when starting the program

## [ClientThread.Java](https://github.com/niiicolai/med3-miniproject-client/wiki/ClientThread.Java)
Gives a stop functionality to the Read and Write classes, and is the parent class for these.

## [Write.java](https://github.com/niiicolai/med3-miniproject-client/wiki/Write.java)
Adds the ability to let the user send messages within a `Thread`. <br/>

## [Read.java](https://github.com/niiicolai/med3-miniproject-client/wiki/Write.java)
Used to read, format, and print messages from the connected server within a `Thread`. <br/>

## [UML Class diagram](https://github.com/niiicolai/med3-miniproject-client/wiki/UML-Class-diagram)
A link to the client's Class diagram.

## [UML Use Case diagram](https://github.com/niiicolai/med3-miniproject-client/wiki/UML-Use-Case-diagram)
A link to the client's Use Case diagram.

## [UML Sequence diagram](https://github.com/niiicolai/med3-miniproject-client/wiki/UML-sequence-diagram)
A link to the client's Sequence diagram.