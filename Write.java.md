## Class summary

The class `Write` is created to add the ability to message a connected socket within a `Thread`.
It implements the `Runnable` `interface`, where the run method is derived from and overridden.
Besides being able to write to the connected socket, the `Write` class also implements the ability
to close the connection, when a user enters the specified exit command.

`private DataOutputStream out`: <br/>

`private String clientMsg`: <br/>

`private Read read`: <br/>

`private String exitCommand`: <br/>

`public Write(Socket socket, Read read)`: <br/>
The class' constructor. It requires both a `Socket` and `Read` object to be instantiated.

`public void run()`: <br/>
The overridden `run` method from the `Runnable` `interface`. When executed, it starts by sending a message to the connected socket with a specified name from the `Setup` class. After sending the name, the method executes a `while` loop, which iterates until the user enters the specified exit command. Within the `while` loop, the method reads the provided user input, and write it as `UTF` to the connected socket, and check if the input matches the exit command. If it matches the specified exit command, the method will execute its `stop()` method, which is derived from its parent class. The `stop()` method changes a variable called `stopped` specified in the parent class, which is used within the `while` condition to check if it should keep iterating through its block of code. If the `while` loop stops running, the method will close its own data stream, execute `stop()` on a referred `Read` object to prevent it from running further, and it will execute a stop method on the `Client` class.
 
`public void message(String msg)`: <br/>


## Usage

## Class diagram