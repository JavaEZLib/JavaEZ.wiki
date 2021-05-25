# JavaEZ startup guide
To start out, let's discuss how you will get this library on your IDE. Go to the part where your dependency manager is and follow the instructions.
## Maven
To use this project with Maven, please paste this code into your dependencies section.  
```XML
<dependency>
   <groupId>io.github.redstoneboy0509</groupId>
   <artifactId>JavaEZ</artifactId>
   <version>1.2</version>
</dependency>
```
After placing this in, Maven will do the rest!
## Gradle
For Gradle projects, first make sure that
```Gradle
mavenCentral()
```
is in your repositories section. After that, put
```Gradle
implementation('io.github.redstoneboy0509:JavaEZ:1.1')
```
in your dependencies section. Now just let Gradle do the work for you!
## None
If you have no dependency manager, you will need to download a JAR from our _[releases](https://github.com/RedstoneBoy0509/JavaEZ/releases)_ and add it to your Java classpath. Just download the jar of the version and follow instructions that fit your IDE to put it in the classpath. Once this is done, you can continue!
## What's next?
After you put this in your IDE, you can continue to the Starting Out documentation for info.