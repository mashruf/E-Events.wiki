We will use PEP-8 as our coding standard.
For Python code style follow PEP 8 plus the guidelines below.

1.Guide to Python from Hitchhiker’s
2.Google Python Style Guide

Logging

When logging:

Keep log messages short.
Don’t include object representations in the log message. 
It is useful to include a domain model identifier where appropriate.
Choose an appropriate log-level (DEBUG, INFO, ERROR, WARNING or CRITICAL, 
see Python’s Logging HOWTO).

String formatting

Don’t use the old %s style string formatting, e.g. "i am a %s" % sub. 
This kind of string formatting is not helpful for internationalization.
Use the new .format() method instead, and give meaningful names to each 
replacement field, for example: