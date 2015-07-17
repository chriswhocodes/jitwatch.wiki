If you run JITWatch on a system with a different Locale to the one on which the logs were taken then you may find the different LogCompilation timestamp decimals are wrongly interpreted:

stamp="1,234" is interpreted as 1234 seconds and not the decimal 1 and 234/1000ths.

To work around this, start JITWatch with system properties that override the country and language to those of the system where the log was taken:

`-Duser.country=DE -Duser.language=de`