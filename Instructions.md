### Instructions
To generate the hotspot.log file used by JITWatch run your program with the following JVM switches.

```
-XX:+UnlockDiagnosticVMOptions
-XX:+TraceClassLoading
-XX:+LogCompilation
```

The hotspot.log file is generated in the program execution directory. From Java 8 onwards the filename will include the process ID of the Java process, e.g. hotspot_pid860.log

If you want to specify the HotSpot log filename use the VM switch

``-XX:LogFile=mylogfile.log``

If you want to HotSpot to output the disassembled native code then add the JVM switch  
``-XX:+PrintAssembly``

This requires you to use a debug JVM build or have built the hsdis (HotSpot disassembler) binary. The source for hsdis is part of OpenJDK and instructions for building it are here: [Building hsdis](https://github.com/AdoptOpenJDK/jitwatch/wiki/Building-hsdis)

``-XX:+TraceClassLoading`` is required for JITWatch to build its class model.

Requirements for running JITWatch are:
* Oracle JDK or OpenJDK version 7 or higher (a JDK is needed as tools.jar is required)
* JavaFX or OpenJFX for the user interface

JITWatch can be launched from maven using ``mvn exec:java`` or using the startup scripts provided ``launchUI.sh`` for Linux/Mac and ``launchUI.bat`` for Windows.