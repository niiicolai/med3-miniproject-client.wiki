This repository contains the code for the client for the mini-project.
The goal of this specific mini-project is to build a real-time server supporting 3+ clients that can communicate with each other. The client should be able to create, join, find, and close a lobby. A lobby represents a broadcast room for a specific group of clients, and a client may therefore only be able to communicate with other clients in the same lobby.

## [Install & usage](https://github.com/niiicolai/med3-miniproject-client/wiki/Install-&-usage)
1. Download the Client.jar file. (Write where it should be downloaded from)
2. The Client.jar file should be placed in a folder on your desktop together with the Client.
3. Make sure that java is installed since not having it installed could cause some problems.
4. Open the start menu. type in "cmd" and press enter.
5. In the cmd type in "java -jar C:\Users\your_Username_here\Desktop\Name_of_folder_here\Client.jar".
6. The Client is now running. Note that the server needs to be started before the client.

When the Client is running you need to type in three different types of information before the client is total up and running.
1. Type in the name. You can type in whatever you want. Remember other people will see this as your name.
2. type in the host. Type "localhost" in order to be able to communicate on the local network with other people.
3. Type in the port. You can type in whatever you want here, as long as it is a four-digit number. Note that the default is "6666". Remember that if the ports of two clients are different it will not be possible to chat.
4. You are now up and running. Type in help for more information regarding the usage.

You can open as many clients as you want in order to chat with yourself. Or follow the guide on another PC to be able to chat via. the LAN. Note that the firewall of your PC may prevent you from doing so.

## [Client.java](https://github.com/niiicolai/med3-miniproject-client/wiki/Client.java)
The Client starts the setup flow and afterwards it makes a TCP connection to the specified port and host.

## [Setup.java](https://github.com/niiicolai/med3-miniproject-client/wiki/Setup.java)
Allows the user to specify a host and port when starting the program

## [ClientThread.Java](https://github.com/niiicolai/med3-miniproject-client/wiki/ClientThread.Java)
Gives a stop functionality to the Read and Write classes, and are the parent class for these.

## [Write.java](https://github.com/niiicolai/med3-miniproject-client/wiki/Write.java)
Adds the ability to let the user send messages within a `Thread`. <br/>

## [Read.java](https://github.com/niiicolai/med3-miniproject-client/wiki/Write.java)
Used to read, format, and print messages from the connected server within a `Thread`. <br/>

## [SCRUM](https://github.com/niiicolai/med3-miniproject-client/wiki/SCRUM)
SCRUM is used to manage this project, a more specified description of the process can be seen on the SCRUM page.

## [Communication Protocol](https://github.com/niiicolai/med3-miniproject-client/wiki/Communication-Protocol)
Missing description

## UML Class diagram
<a href="https://imgbb.com/"><img src="https://i.ibb.co/NYtrpCt/Class-Diagram-Client.png" alt="Class-Diagram-Client" border="0"></a>

## UML Use case diagram
<a href="https://ibb.co/chs4Bzh"><img src="https://i.ibb.co/MkJFvqk/Client-Use-Case.png" alt="Client-Use-Case" border="0"></a>

## UML sequence diagram
Missing diagram