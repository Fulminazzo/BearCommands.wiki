# Timers
**BearCommands** offers a new improved and cross-platform way to work with **delayed tasks**: **timers**.
In this section we will look on how to work with them and how to use parameters.

## Timer
The basic type of timer is the object type **Timer**.
You can work with them using many constructors.
The simpler one is:
```java
public Timer(Runnable action);
```
which requires a **runnable** (the action that should be delayed).
Keep in mind that creating the Timer object does **not** run it, but only **prepares** it.
To start it you are required to use the **start** method:
```java
public void start(IBearPlugin<?> plugin, double duration, boolean async);
```
which requires the **plugin** (that needs to be an implementation of IBearPlugin),
the **duration** (in seconds) and a boolean to **enable async** (only for **Bukkit**).
<br>
You can also use one constructor to create and start the Timer:
```java
public Timer(IBearPlugin<?> plugin, double duration, boolean async, Runnable action);
```

## TimerIntermediateAction
A **TimerIntermediateAction** is an object that represents an **action** (runnable) that should be run at a **certain** moment in **time**:
```java
public TimerIntermediateAction(double time, Consumer<Double> action);
```
You can use this object to create tasks that should be run before the final task of your Timer (for example a counter-timer).
<br>
To add it on the timer you can either use the **addIntermediateActions** method or pass them in the **constructors**:
```java
public void addIntermediateActions(TimerIntermediateAction... intermediateActions);
```
```java
public Timer(IBearPlugin<?> plugin, double duration, boolean async, Runnable action, TimerIntermediateAction... intermediateActions);
```

## InfiniteTimer
**InfiniteTimer** is a special implementation of **Timer** that allows to **repeat the task** specified **indefinitely** (replicating the functioning of runTaskTimer in Bukkit).
By default the task is run every **seconds**, but you can change the delay using the Timer method:
```java
public void setInterval(double interval);
```
Obviously, specifying the duration for this type of Timer is useless, since you can stop it only by using the methods ```pause()``` 
(that actually pauses the task, to later be resumed using ```resume()```) or ```stop()```. 