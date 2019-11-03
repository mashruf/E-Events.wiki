We will use PEP-8 as our coding standard.
https://www.datacamp.com/community/tutorials/pep8-tutorial-python-code?fbclid=IwAR2YGby2I0K10dsGHUqUZAuOv_XiENMuCOBb6KQlomnvUXPZy1Y4c07HK4o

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