## Summary
The `setup` class is used to allow to select a host and port when starting the program. The user is able to type in their name, IP adress and port and will get error messages should the user enter incorrect information such as not entering a valid IP adress or not entering a number when specifying a port.

## Dependencies
The class does not depend on the other classes written for this program.

## Constructors
`Setup()`: <br/>
Default constructor, however, it is not necessary to instantiate an instance of this class due to it only serving functionally `static`.

## Properties
`public static int port`: <br/>
A reference to an int which contains the user input port number

`public static String host`: <br/>
A reference to a string which contains the user input host name

`public static String name`: <br/>
A reference to a string which contains the user input name

`private static final String setupNameMsg`: <br/>
A reference to a string which contains a prompt message to the user

`private static final String setupNameError`: <br/>
A reference to a string which contains an error message to the user should the user give the wrong type of input

`private static final String setupHostMsg`: <br/>
A reference to a string which contains a prompt message to the user

`private static final String setupHostError`: <br/>
A reference to a string which contains a error messageto the user should the user give the wrong type of input

`private static final String setupPortMsg`: <br/>
A reference to a string which contains a prompt message to the user

`private static final String setupPortError`: <br/>
A reference to a string which contains a error message to the user should the user give the wrong type of input

## Methods
`public static void setupName()`: <br/>
A method which shows the `setupNameMsg`to the user and uses the the imported `scanner` class to read user input. The `try` statement is used with the `nextLine()` method in order to test whether the user has inputted a `String` or not. The `catch` statement is then uses to show the `setupNameError` should the user not have inputted a `String`

`public static void setupHost()`: <br/>
A method which shows the `setupHostMsg`to the user and uses the the imported `scanner` class to read user input. The `try` statement is used with the `nextLine()` method in order to test whether the user has inputted a `String` or not. The `catch` statement is then uses to show the `setupHostError` should the user not have inputted a `String`

`public static void setupPort()`: <br/>
A method which shows the `setupPortMsg`to the user and uses the the imported `scanner` class to read user input. The `try` statement is used with the `nextInt()` method in order to test whether the user has inputted an `Int` or not. The `catch` statement is then uses to show the `setupPortError` should the user not have inputted a `String`

## Usage
```java
Setup.setupName();
Setup.setupHost();
Setup.setupPort();

var name = Setup.name; // => username ("Jens", etc.)
var host = Setup.host; // => host ("localhost", etc.)
var port = Setup.port; // => port (6666, etc.)
```

## Diagram
<a href="https://imgbb.com/"><img src="https://i.ibb.co/MRFyXmP/Setup.png" alt="Setup" border="0"></a>