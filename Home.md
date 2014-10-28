### Description
A tool for understanding the behaviour of the Java HotSpot Just-In-Time (JIT) compiler during the execution of your program.

Works by processing the hotspot.log file output by the JVM.

I built this tool as a learning vehicle to gain a better understanding of HotSpot and JavaFX.

***
### Video introduction to JITWatch

[https://skillsmatter.com/skillscasts/5243-chris-newland-hotspot-profiling-with-jit-watch](https://skillsmatter.com/skillscasts/5243-chris-newland-hotspot-profiling-with-jit-watch)

### Slides from my LJC lightning talk on JITWatch:

[http://www.chrisnewland.com/images/jitwatch/HotSpot_Profiling_Using_JITWatch.pdf](http://www.chrisnewland.com/images/jitwatch/HotSpot_Profiling_Using_JITWatch.pdf)

### Slides from JavaOne 2014

[http://www.chrisnewland.com/images/jitwatch/JavaOne_JITWatch.pdf](http://www.chrisnewland.com/images/jitwatch/JavaOne_JITWatch.pdf)

### Video from JavaOne 2014 (with Ben Evans)

[https://www.parleys.com/play/543f8517e4b06e1184ae40be](https://www.parleys.com/play/543f8517e4b06e1184ae40be)
***
### JITWatch in the Press
28/09/2014 [Understanding JIT Compilation with JITWatch part 2 - Java Magazine Sep/Oct 2014](http://www.oraclejavamagazine-digital.com/javamagazine/september_october_2014?sub_id=BMDiUzTxiJd78#pg37)

15/07/2014 [Understanding JIT Compilation with JITWatch part 1 - Java Magazine Jul/Aug 2014](http://www.oraclejavamagazine-digital.com/javamagazine/july_august_2014?sub_id=BMDiUzTxiJd78#pg51)

15/07/2014 [http://zeroturnaround.com/rebellabs/why-it-rocks-to-finally-understand-java-jit-with-jitwatch/](http://zeroturnaround.com/rebellabs/why-it-rocks-to-finally-understand-java-jit-with-jitwatch/)

15/05/2014 [http://blog.paralleluniverse.co/2014/05/15/modern-java-pt3/](http://blog.paralleluniverse.co/2014/05/15/modern-java-pt3/)

***

### Mailing list
For usage questions, bug reports, feature requests, and general chat about JIT, HotSpot, JVM, bytecode and performance tuning please join the list at 

[https://groups.google.com/forum/#!forum/jitwatch](https://groups.google.com/forum/#!forum/jitwatch)

***

### Why would I use this tool?
* To verify whether methods you believe to be performance-critical were JIT-compiled during the program's execution.
* To learn when your performance-critical methods were compiled.
* For visualising the effects of tuning JVM compilation thresholds.
* To gain a better understanding of the HotSpot JIT compiler.
* To have a nice interface for inspecting method bytecode and assembly?

***

### Features
* Browse class trees and view which methods were JIT-compiled, when JIT-compilation occurred, and information about the compilation.
* Mount your source, jars, and class trees to jump to the source, bytecode, and assembly for a method.
* Plot JIT compilations over time and visualise when a method was JIT-compiled.
* View toplists of the largest native methods, methods with most bytecodes, longest compilation times, etc.
* Open sourced under the Simplified BSD licence.

***

### Download a pre-built jar
Pre-built jars are now produced by Jenkins CI.
See the README for details

***

### Instructions
To generate the hotspot.log file used by JITWatch run your program with the following JVM switches.

``-XX:+UnlockDiagnosticVMOptions -XX:+TraceClassLoading -XX:+LogCompilation -XX:+PrintAssembly``

The hotspot.log file is generated in the program execution directory.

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

***

### Found a bug?
Please report it using the [Issue Tracker](https://github.com/AdoptOpenJDK/jitwatch/issues)

***

### Want to contribute?
Feel free to fork the code and send me a pull request with your changes.
I'd appreciate if you use the same code formatting. [Here is my Eclipse Java formatting profile](https://www.chrisnewland.com/eclipseprofile.xml)

***

### Acknowledgements
Thanks to [Martijn Verburg](https://twitter.com/karianna) for maven help and lots of useful suggestions!
Thanks to [Mani Sarkar](https://twitter.com/theNeomatrix369) for code improvements!

Thanks to [Dr Heinz Kabutz](https://twitter.com/heinzkabutz) and the participants of [JCrete 2013](http://wikieducator.org/JCrete2013:Schedule) for an amazing unconference and inspiring me to up my Java game.

The idea for building this tool came after reading [The Well Grounded Java Developer](http://www.manning.com/evans/) by [Ben Evans](https://twitter.com/kittylyst) and [Martijn Verburg](https://twitter.com/karianna).

***

### Want to know more about HotSpot logs?

[Oracle HotSpot Internals wiki LogCompilation](https://wikis.oracle.com/display/HotSpotInternals/LogCompilation+overview)

[Oracle HotSpot Internals wiki PrintAssembly](https://wikis.oracle.com/display/HotSpotInternals/PrintAssembly)

[OpenJDK HotSpot Glossary](http://openjdk.java.net/groups/hotspot/docs/HotSpotGlossary.html)

[My "Understanding HotSpot Logs" session at the JCrete (un)conference (Open Spaces)](http://wikieducator.org/JCrete2013:Understanding_HotSpot_Logs)

[Slides on Understanding HotSpot Logs](http://commons.wikimedia.org/wiki/File:Understanding_HotSpot_Logs.pdf)

[More on performance tuning](https://wiki.openjdk.java.net/display/HotSpot/PerformanceTechniques)

***

### Feedback
Love it? Hate it? Want a new feature? Let me know!

Twitter: [@chriswhocodes](https://twitter.com/chriswhocodes)

Email  : chris@chrisnewland.com

***

### Screenshots
**Main JITWatch application window.**

![Main JITWatch application window](http://www.chrisnewland.com/images/jitwatch/main.png?cb=0)

**Configure JITWatch by mounting src trees, class folders, and jars.**

![Configure JITWatch by mounting src trees, class folders, and jars](http://www.chrisnewland.com/images/jitwatch/config.png?cb=0)

**Browse the package tree and inspect methods.**

![Browse the package tree and inspect methods](http://www.chrisnewland.com/images/jitwatch/results.png?cb=0)

**Right click a method to show detailed inspection tools**

![Right click a method to show detailed inspection tools](http://www.chrisnewland.com/images/jitwatch/context.png?cb=0)

**JIT Sandbox: Edit->Compile->Execute->Analyse fast feedback loop.**

![JIT Sandbox: Edit->Compile->Execute->Analyse fast feedback loop.](http://www.chrisnewland.com/images/jitwatch/sandbox.png?cb=0)

**JIT Sandbox: Experiment with various HotSpot JIT Compilation options.**

![JIT Sandbox: Experiment with various HotSpot JIT Compilation options.](http://www.chrisnewland.com/images/jitwatch/sandboxconfig.png?cb=0)

**TriView combined source, bytecode, assembly viewer.**

![TriView combined source, bytecode, assembly viewer.](http://www.chrisnewland.com/images/jitwatch/triview.png?cb=0)

**Bytecode annotations for inlining and branch taken probability.**

![Bytecode annotations for inlining and branch taken probability](http://www.chrisnewland.com/images/jitwatch/annotations.png?cb=0)

**Compile Chain showing JIT-compiled and inlined members.**

![Compile Chain showing JIT-compiled and inlined members](http://www.chrisnewland.com/images/jitwatch/compilechain1.png?cb=0)

**Suggestion tool - highlights hot method inlining failures and unpredictable branches.**

![Suggestion tool - highlights hot method inlining failures and unpredictable branches.](http://www.chrisnewland.com/images/jitwatch/suggestions.png?cb=0)

**Chart of compilations over time. Selected method is shown.**

![Chart of compilations over time. Selected method is shown](http://www.chrisnewland.com/images/jitwatch/chart.png?cb=1)

**Code cache free space over time.**

![Code cache free space over time.](http://www.chrisnewland.com/images/jitwatch/codecache.png?cb=1)

**Toplists of largest native methods, highest bytecode count, longest compile time, etc.**

![Toplists of largest native methods, highest bytecode count, longest compile time, etc](http://www.chrisnewland.com/images/jitwatch/toplist.png?cb=0)

**Histograms of compile times, method sizes, etc.**

![Histograms of compile times, method sizes, etc.](http://www.chrisnewland.com/images/jitwatch/histo.png?cb=0)

**JIT Journal: Find all the log statements associated with a method.**

![JIT Journal: Find all the log statements associated with a method.](http://www.chrisnewland.com/images/jitwatch/journal.png?cb=0)

**Statistics on JIT compilations made by HotSpot.**

![Statistics on JIT compilations made by HotSpot.](http://www.chrisnewland.com/images/jitwatch/stats.png?cb=0)