## Summary
The class `Write` is created to add the ability to message a connected socket within a `Thread`.
It implements the `Runnable` `interface` through its parent class `ClientThread`, where the run method is derived from and overridden.
Besides being able to write to the connected socket, the `Write` class also implements the ability
to close the connection, when a user enters the specified exit command. 

## Dependencies
The class depends on the program implementing the `Read`, `Client`, `ClientThread`, and `Setup` classes, and cannot be used without them.

## Constructors
`public Write(Socket socket, Read read)`: <br/>
The only class' constructor. It requires both a `Socket` and `Read` object to be instantiated before instantiating the `Write` object.

## Properties
`private DataOutputStream out`: <br/>
A reference to a data stream object being used to send data to the connected `Socket`.

`private String clientMsg`: <br/>
A reference to a `String`, which is being overridden with the value of the user input for each iteration of the `while` loop.

`private Read read`: <br/>
A reference to a `Read` object, which is referred to so the `Write` class can call the `Read` objects `stop()` method when the user enters the exit command, and, thereby close the `Read` object's data stream. 

`private String exitCommand`: <br/>
A reference to a `String` holding the value of the exit command the user can use to exit the server.

## Methods
`public void run()`: <br/>
The overridden `run` method from the `Runnable` `interface`. When executed, it starts by sending a message to the connected socket with a specified name from the `Setup` class. After sending the name, the method executes a `while` loop, which iterates until the user enters the specified exit command. Within the `while` loop, the method reads the provided user input, and use the `message(String msg)` to write it as `UTF` to the connected socket, and check if the input matches the exit command. If it matches the specified exit command, the method will execute its `stop()` method, which is derived from its parent class. The `stop()` method changes a variable called `stopped` specified in the parent class, which is used within the `while` condition to check if it should keep iterating through its block of code. If the `while` loop stops running, the method will close its own data stream, execute `stop()` on a referred `Read` object to prevent it from running further, and it will execute a stop method on the `Client` class.
 
`public void message(String msg)`: <br/>
A method that can be used to the send value of a `String` provided as an argument to the `Write` object's referred `Socket` connection. The method also checks if the user enters the exit command and executes the derived `stop()` method as explained above.

## Usage
```java
// socket = Socket, read = Read
var write = new Write(socket, read);
new Thread(write).start();
```

## Diagram
![Write class diagram](https://i.ibb.co/mvNq80n/Write-Class.png)