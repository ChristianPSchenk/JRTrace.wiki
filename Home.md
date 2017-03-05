## Introduction

* [Prerequisites and Installation](https://github.com/ChristianPSchenk/JRTrace/wiki/Prerequisites-and-Installation)
* [Getting Started](https://github.com/ChristianPSchenk/JRTrace/wiki/Getting-Started)
* [Build your own JRTrace Applications](https://github.com/ChristianPSchenk/JRTrace/wiki/Build-Your-Own-JRTrace-Application)
* [How to Develop JRTrace](https://github.com/ChristianPSchenk/JRTrace/wiki/How-to-Develop-JRTrace)

The JRTrace project provides a JVM tracing tool for use in the Eclipse development environment.
The main objective of JRTrace is to provide an easy-to-use solution to inject tracing code into Java applications when you have the source code, but

* It is difficult to redeploy or restart the application
* It is difficult to add extra java parameters (e.g. for attaching a debugger or the Flight recorder)
* There are different versions that all need to be tested and each version has slightly different code (and it is required to obtain and modify the code to inject tracing code)



## Supported Platform

* Oracle JVM only (8+9, 7: use version 0.99)
* Developed on Windows, 64bit.
* Tested also on Ubuntu, 64bit.
* Should run on 32 bit Win and Ubuntu as well but is not tested.

The project was developed with a focus on Eclipse/OSGi applications. It definitely works for plain Java, but is not really tested for more complex environments (Application Servers in particular).

## Known Limitations

* JRTrace is realized using the InvokeDynamic feature of Java 7. This will trigger some java code to be executed whenever an insertion location is hit (binding of call site to actual JRTrace code). Therefore all core java classes that are required to realize this feature cannot be instrumented, since this would lead to a stack overflow. These classes are for example: java.lang.Object, java.lang.invoke.*, java.lang.reflect.*, java.util.ArrayList and java.util.HashMap, java.lang.String, java.lang.Integer, java.lang.Byte and a few more. 
* The same holds for the inserted code: if the inserted JRTrace code makes use of some core java classes, of course it is a bad idea to instrument these core classes with this code for the same reason as stated above.

## Advanced Topics

JRTrace allows to use the classes from the target application by hooking into the target JVM ClassLoaders:
* [Class Loading Topics](https://github.com/ChristianPSchenk/JRTrace/wiki/Class-Loading-Topics)

## Similar Projects

In case you are looking for other (more mature) solutions: There are two other projects that provide similar functionality without any Eclipse integration which can be a pro or con depending on what you do: 

* [BTrace](https://kenai.com/projects/btrace): BTrace also uses annotated Java Files to inject tracing code. There is also an integration with JVisualVM.
* [Byteman](http://byteman.jboss.org/): Byteman (from the JBoss Community) uses "rule" scripts to inject tracing code.



