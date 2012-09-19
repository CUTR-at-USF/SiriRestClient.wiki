## The Problem - XML parser implementation on Android.  

Including XML libraries in your Android app is tricky.  Most Java XML parsers are based on the [Java Specification Request (JSR) 173 - Streaming API for XML (StAX](http://jcp.org/en/jsr/detail?id=173) Java standard.  However, the StAX is not supported on Android.  

We can try to include a library in our Android app for a pure StAX implementation that doesn't relay on the desktop JDK, but then we run into another problem: Android doesn't allow you to include libraries that are in the protected Java namespace, including the javax.xml.* namespace.  This creates a problem, since by definition of JSR 173 and StAX, StAX implementations include classes in the javax.xml.* namespace.

This effectively prevents you from using a project such as Jackson JSON and XML Processor on Android with the default JARs that are build for use on the Java desktop JDK/JRE platform.

## The Solution - [JarJar](http://code.google.com/p/jarjar/)
We use the open-source project [JarJar](http://code.google.com/p/jarjar/) to modify our XML libraries that will be bundled with our app so that they will run on Android.

TODO - example files, commands to run JarJar to create modified JARs that can be included in Android projects.