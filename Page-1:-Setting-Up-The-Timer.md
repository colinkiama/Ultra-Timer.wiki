# How to create a Timer Object:
## Default Timer:
```
//Creates a new timer. Its default interval is 100 milliseconds and its default duration is 30 seconds:
Timer myTimer = new Timer();
``` 

```
//Creates a new timer with your own custom duration. Its default interval is 100 milliseconds:
TimeSpan myDuration = new TimeSpan(0,20,0); //Duration is 20 minutes
Timer MyTimer = new Timer(myDuration);
```
```
///Creates a new timer with your custom duration and timer tick interval:
TimeSpan myDuration = new TimeSpan(0,20,0); //Duration is 20 minutes
TimeSpan myInterval = new TimeSpan(0,0,0,0,100); //Interval is every 100 milliseconds
Timer MyTimer = new Timer(myDuration, myInterval);
```