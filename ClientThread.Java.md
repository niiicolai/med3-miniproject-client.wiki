## Summary
Gives a stop functionality to the `Read` and `Write` classes, and are the parent class for these. <br/>
The `ClientThread` class is an abstract class that is not meant to be instantiated. 

## Constructors 
`ClientThread()`;<br/>
Default constructor

## Properties
`private boolean stopped;`<br/>
This boolean value is to determine if the `Read` and `Write` class is stopped.

## Methods
	
`public boolean isStopped()`<br/>
A getter used by `Read` and `Write` to check if they are stopped.

`public void stop()`<br/>
A setter used by `Read` and `Write` to stop the classes.


## Diagram
<a href="https://i.ibb.co/nc7RxPV/Client-Thread.png"><img src="https://i.ibb.co/nc7RxPV/Client-Thread.png" alt="Client-Thread" border="0"></a>
