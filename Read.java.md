## Summary
The Read class is used to read server messages within a `Thread`. It implements the `Runnable` `interface` through its parent class `ClientThread` and it derives and overrides the method `run()` from the `Runnable` `interface`.

## Dependencies
The class only depends on the program implementing the `ClientThread` class and cannot exist without.

## Constructors
`public Read(Socket socket)`: <br/>
The only constructor within the class. Requires a `Socket` to be instantiated before it can be used.

## Properties
`private DataInputStream in`: <br/>
A reference to a data stream being used to read messages from the server.

`private static String serverPrefix`: <br/>
A reference to `String` with the value of a prefix used to clarify within the console, that the current printed message is from the server.

## Methods
`public void run()`: <br/>

## Usage
```java
// socket = Socket
var read = new Read(socket);
new Thread(read).start();
```

## Diagram

