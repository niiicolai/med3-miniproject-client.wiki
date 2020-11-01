## Summary
The Read class is used to read server messages within a `Thread`. It implements the `Runnable` `interface` through its parent class `ClientThread` and it derives and overrides the method `run()` from the `Runnable` `interface`.

## Dependencies
The class only depends on the program implementing the `ClientThread` class and cannot be used without.

## Constructors
`public Read(Socket socket)`: <br/>
The only constructor within the class. Requires a `Socket` to be instantiated before it can be used.

## Properties
`private DataInputStream in`: <br/>
A reference to a data stream being used to read messages from the server.

`private static String serverPrefix`: <br/>
A reference to a `String` with the value of a prefix used to clarify within the console, that the current printed message is from the server. This is declared `static`, because it is not necessary for each instance of `Read` to have its own `serverPrefix`.

## Methods
`public void run()`: <br/>
The overridden `run` method from the `Runnable` `interface`. When executed, it starts a while loop, which it iterates through until its `stop()` method derived from its parent class is executed. In each iteration of the loop, it checks if the data stream has been provided with some input, and prints it to the console together with the prefix if this is the case. However, before printing the message, the method replaces a custom newline symbol specified as `#n` with a valid newline understood by the console: `\n`; The reason for this implementation is due to some troubles with returning a multiline `String` from the server to the client, it was, therefore, decided to only send single line `String`(s) with a custom newline, which would be replaced on the client-side. When the `while` loop stops iterating, it closes its data stream and stops running any further.

## Usage
```java
// socket = Socket
var read = new Read(socket);
new Thread(read).start();
```

## Diagram
![Read class diagram](https://i.ibb.co/CmQVQWR/Read-Class.png)