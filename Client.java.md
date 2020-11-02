## Summary
The `Client` starts the setup flow and afterwards it makes a TCP connection to the specified port and host.

## Dependencies
The class depends on the program implementing the `Read`, `Write`, and `Setup` classes and cannot be used without them.

## Constructors
`Client()`: <br/>
Default constructor, however, it is not necessary to instantiate an instance of this class due to it only serving functionally `static`.

## Properties
`private static final String welcomeMsg`: <br/>
A reference to a string used to print a welcome message to the user.

`private static final String connectionErrorMsg`: <br/>
A reference to a string used to print an error message to the user when a server connection fails.

`private static Socket socket`: <br/>
A reference to a socket object used to connect to the server.

## Methods
`private static void start()`: <br/>
connects to the server and create two threads for `Read` and `Write`

`private static void reset()`: <br/>
Print connection error message and restart the setup flow.

`public static void setup()`: <br/>
Prints a welcome message and starts the setup flow.

`public static void stop()`: <br/>
Closes the socket connection.

`public static void main(String[] args)`: <br/>
Runs the client.

## Usage
```java
Client.setup();
```

## Diagram
<a href="https://i.ibb.co/M9xLJmD/Client.png"><img src="https://i.ibb.co/M9xLJmD/Client.png" alt="Client" border="0"></a>