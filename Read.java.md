## Summary

## Dependencies

## Constructors
`public Read(Socket socket)`: </br>

## Properties
`private DataInputStream in`: </br>

`private static String serverPrefix`: </br>

## Methods
`public void run()`: </br>

## Usage
```java
// socket = Socket
var read = new Read(socket);
new Thread(read).start();
```

## Diagram

