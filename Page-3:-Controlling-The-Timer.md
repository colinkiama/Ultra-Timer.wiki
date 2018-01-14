## Methods:

**StartTimer()** - Starts the timer

**ResetTimer()** - Changes the value of TimeLeft to the current value of duration.
Note: The timer does not stop running when this is used. 
In order for the timer to stop running, you must pause the timer first.

**PauseTimer()** - Pauses the timer

**ChangeInterval(***TimeSpan*** ***interval***)** - Change how often the timer updates
Note: Lower values give you more precise values when checking the time remaining