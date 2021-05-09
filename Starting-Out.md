# Starting Out with _JavaEZ_
_This is assuming that you have JavaEZ installed in some way. If not, follow the [Startup Guide](https://github.com/RedstoneBoy0509/JavaEZ/wiki/Startup-Guide)_
### The Core Extension
Let's start by importing the Core extension. Paste this code into the top of your file.
```Java
import static io.github.redstoneboy0509.javaez.extensions.Core.*;
```
Now, move on to the next step.
### Hello World!
Let's try and make the famous "Hello World!" program using the JavaEZ functions. Paste this code into your main function.
```Java
say("Hello World!");
```
Let's now try and run the code. Your console output should say: `Hello World!`
### Variables
What if we wanted to save some information for later? This is where variables come in! Let's make our "Hello World!" program again, but using variables! Try:
```Java
set("test variable", "Hello World!");
say(get("test variable"));
```
Again, the output should say: `Hello World!`, but this time, we make a variable named "test variable" and set it to "Hello World!", then we call our _say_ function again, but this time get our "test variable" and give it the text.
### If this, if that
You can also run _if_ statements to check if something is true or false. For instance,
```Java
doIf(1000 > 100, () -> {
   say("It's greater than 100!");
});
```
This would print "It's greater than 100!" because 1000 is greater than 100. You can also add an ELSE statement. Here is the code, but with an ELSE statement.
```Java
doIf(1000 > 100, () -> {
   say("It's greater than 100!");
}, () -> {
   say("NOT GREATER THAN 100");
});
```
Now, if you changed 1000 to something 100 or below, it would say "NOT GREATER THAN 100".