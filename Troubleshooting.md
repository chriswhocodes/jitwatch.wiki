## JITWatch fails to parse timestamps in my locale
If you run JITWatch on a system with a different Locale to the one on which the logs were taken then you may find the different LogCompilation timestamp decimals are wrongly interpreted:

stamp="1,234" is interpreted as 1234 seconds and not the decimal 1 and 234/1000ths.

To work around this, start JITWatch with system properties that override the country and language to those of the system where the log was taken:

`-Duser.country=DE -Duser.language=de`

## Compile chains missing in JITWatch
### (Hotspot log does not contain any task tags)
The HotSpot VM writes LogCompilation information to a temporary file per JIT compiler thread and these temporary files are combined into hotspot.log when the VM shuts down.

If you stop the VM with SIGQUIT (kill -9) the VM does not combine the logs. Stopping the program with a System.exit() or using a SIGTERM (kill) signal will ensure the logs are combined.