# So, what are Threads?
Threads are a way to run code parallel to other code. You might want to do this if you are running a long while loop that would normally hold your code up. Here's how to use them. You will need the Threads extension to get them, so import this:
```java
import static io.github.javaezlib.javaez.extensions.Threads.*;
```
# Example without threads
```java
while(true) {}
say("Hello");
```
You will see that it never says "Hello" because it is stuck in a loop. Now, let's try it with threads.
# Example with threads
```java
runParallel(() -> while(true) {});
say("Hello");
```
Now, it says "Hello", because the while loop is running somewhere else.