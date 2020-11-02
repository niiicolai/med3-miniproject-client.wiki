## Summary
The `setup` class is used to allow to select a host and port when starting the program. The user is able to type in their name, IP adress and port and will get error messages should the user enter incorrect information such as not entering a valid IP adress or not entering a number when specifying a port.

## Dependencies
The class does not depend on the other classes written for this program.

## Constructors
`Setup()`: <br/>
Default constructor, however, it is not necessary to instantiate an instance of this class due to it only serving functionally `static`.

## Properties
`public static int port`: <br/>
A reference to an `int` which contains the user inputted port number

`public static String host`: <br/>
A reference to a `String` which contains the user inputted host name

`public static String name`: <br/>
A reference to a `String` which contains the user inputted name

`private static final String setupNameMsg`: <br/>
A reference to a `String` which contains a message to the user

`private static final String setupNameError`: <br/>
A reference to a `String` which contains a message to the user should the user give the wrong type of input

`private static final String setupHostMsg`: <br/>
A reference to a `String` which contains a message to the user

`private static final String setupHostError`: <br/>
A reference to a `String` which contains a message to the user should the user give the wrong type of input

`private static final String setupPortMsg`: <br/>
A reference to a `String` which contains a message to the user

`private static final String setupPortError`: <br/>
A reference to a `String` which contains a message to the user should the user give the wrong type of input

## Methods
`public static void setupName()`: <br/>
A method which shows the `setupNameMsg`to the user and uses the the imported `scanner` class to read user input. The `try` statement is used with the `nextLine()` method in order to test whether the user has inputted a `String` or not. The `catch` statement is then uses to show the `setupNameError` should the user not have inputted a `String`

`public static void setupHost()`: <br/>
A method which shows the `setupHostMsg`to the user and uses the the imported `scanner` class to read user input. The `try` statement is used with the `nextLine()` method in order to test whether the user has inputted a `String` or not. The `catch` statement is then uses to show the `setupHostError` should the user not have inputted a `String`

`public static void setupPort()`: <br/>
A method which shows the `setupPortMsg`to the user and uses the the imported `scanner` class to read user input. The `try` statement is used with the `nextInt()` method in order to test whether the user has inputted an `Int` or not. The `catch` statement is then uses to show the `setupPortError` should the user not have inputted a `String`

## Usage
The Setup class contains several final string objects containing messages to the user. Non final strings are used to contain the user input. The methods are called in sequence, with the setupName method being the first. The user first being prompted to enter their name, then the try statement checking if the input was a string. Should the input not be a string, the catch statement will display an error message to the user and the user can attempt to make an input again. Once a valid input has been registered, the user will be prompted to enter a host name, which works the same way as the previous method. Finally the user will be prompted to enter a port number, which is different to setupName and setupHost methods in that the setupPort method requires an int to be inputted rather than a string.
```java
public class Setup {
    
    public static int port;
    public static String host;
    public static String name;

    private static final String setupNameMsg = "Enter your name:";
    private static final String setupNameError = "The name should be a String";
    
    private static final String setupHostMsg = "Enter host:";
    private static final String setupHostError = "The host name should either be 'localhost' or a IP address (fx 192.168.1.2)";
    
    private static final String setupPortMsg = "Enter port:";
    private static final String setupPortError = "Please enter a number";

    public static void setupName() {
        System.out.println(setupNameMsg);
        Scanner scanner = new Scanner(System.in);
        try {
            name = scanner.nextLine();
        } catch(InputMismatchException e) {
            System.out.println(setupNameError);
            setupName();
        }        
    }
    
    public static void setupHost() {
        System.out.println(setupHostMsg);
        Scanner scanner = new Scanner(System.in);
        try {
            host = scanner.nextLine();
        } catch(InputMismatchException e) {
            System.out.println(setupHostError);
            setupHost();
        }        
    }
    
    public static void setupPort() {
        System.out.println(setupPortMsg);
        Scanner scanner = new Scanner(System.in);
        try {
            port = scanner.nextInt();
        } catch(InputMismatchException e) {
            System.out.println(setupPortError);
            setupPort();
        }
    }
}
```

## Diagram
<a href="https://imgbb.com/"><img src="https://i.ibb.co/kc43yDF/Setup.png" alt="Setup" border="0"></a>