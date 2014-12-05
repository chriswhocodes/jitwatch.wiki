### Instructions
To generate the hotspot.log file used by JITWatch run your program with the following JVM switches.

``-XX:+UnlockDiagnosticVMOptions -XX:+TraceClassLoading -XX:+LogCompilation -XX:+PrintAssembly``

The hotspot.log file is generated in the program execution directory. From Java 8 onwards the filename will include the process ID of the Java process, e.g. hotspot_pid860.log

If you want to specify the HotSpot log filename use the VM switch

``-XX:LogFile=mylogfile.log``

If you want to use the ``-XX:+PrintAssembly`` switch to view the assembly language (disassembled JIT-compiled native code) then you need to use a debug JVM build or have built the hsdis (HotSpot disassembler) binary. The source for hsdis is part of OpenJDK.

Instructions for building hsdis (for Windows) are here: [Building hsdis on Windows](http://dropzone.nfshost.com/hsdis.htm)

Instructions for building hsdis (for Linux) are here: [Building hsdis on Linux]
(http://www.chrisnewland.com/building-hsdis-on-linux-amd64-on-debian-369)

Instructions for building hsdis (for Mac OSX) are here: [Building hsdis on Max OSX]
(https://www.chrisnewland.com/building-hsdis-amd64dylib-on-mac-osx-376)

``-XX:+TraceClassLoading`` is required. This is how JITWatch builds the class model.

JavaFX (JAVA_HOME/jre/lib/jfxrt.jar for jdk1.7 or JAVA_HOME/jre/lib/ext/jfxrt.jar for jdk8) and tools.jar (JDK_HOME/lib/tools.jar) are required to run JITWatch.

Example launch script (Linux):

``#!/bin/sh``

``export CP=$JDK_HOME/lib/tools.jar:$JDK_HOME/jre/lib/jfxrt.jar:jitwatch.jar``

``$JDK_HOME/bin/java -cp $CP org.adoptopenjdk.jitwatch.launch.LaunchUI``