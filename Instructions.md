### Instructions
To generate the hotspot.log file used by JITWatch run your program with the following JVM switches.

``-XX:+UnlockDiagnosticVMOptions -XX:+TraceClassLoading -XX:+LogCompilation -XX:+PrintAssembly``

The hotspot.log file is generated in the program execution directory. From Java 8 onwards the filename will include the process ID of the Java process, e.g. hotspot_pid860.log

If you want to specify the HotSpot log filename use the VM switch

``-XX:LogFile=mylogfile.log``

If you want to HotSpot to output the disassembled native code (either within the JITWatch Sandbox feature or from your own program using the ``-XX:+PrintAssembly`` switch) then you need to use a debug JVM build or have built the hsdis (HotSpot disassembler) binary. The source for hsdis is part of OpenJDK.

Instructions for building hsdis (for Windows) are here: [Building hsdis on Windows](http://dropzone.nfshost.com/hsdis.htm)

Instructions for building hsdis (for Linux) are here: [Building hsdis on Linux]
(http://www.chrisnewland.com/building-hsdis-on-linux-amd64-on-debian-369)

Instructions for building hsdis (for Mac OSX) are here: [Building hsdis on Max OSX]
(https://www.chrisnewland.com/building-hsdis-amd64dylib-on-mac-osx-376)

``-XX:+TraceClassLoading`` is required. This is how JITWatch builds the class model.

Requirements for running JITWatch are:
* Oracle JDK or OpenJDK version 7 or higher (a JDK is needed as tools.jar is required)
* JavaFX (for the user interface)

JITWatch can be launched from maven using ``mvn exec:java`` or alternatively startup scripts are provided ``launchUI.sh`` for Linux/Mac and ``launchUI.bat`` for Windows.