Python coding standards:

For Python code style follow PEP 8 plus the guidelines below.
we will use PEP-8 as our coding standard
https://www.datacamp.com/community/tutorials/pep8-tutorial-python-code
1.Guide to Python from Hitchhiker’s
2.Google Python Style Guide

Use single quotes:

Use single-quotes for string literals, e.g. 'my-identifier', but use double-quotes for strings that are
likely to contain single-quote characters as part of the string itself (such as error messages, or any
strings containing natural language), e.g. "You've got an error!".
Single-quotes are easier to read and to type, but if a string contains single-quote characters then double-quotes are better than escaping the single-quote characters or wrapping the string in double single-quotes.
We also use triple single-quotes for docstrings, see Docstrings.


Imports:

Avoid creating circular imports by only importing modules more specialized than the one you are editing.
CKAN often uses code imported into a data structure instead of importing names directly. For example CKAN controllers only use get_action to access logic functions.
This allows customization by CKAN plugins.
Don’t use "from module import *. Instead list the names you need explicitly:
      "from module import name1, name2"
Use parenthesis around the names if they are longer than one line:
  " from module import (name1, name2, ...
    name12, name13)"

.Make all imports at the start of the file, after the module docstring. Imports should be grouped in the following order:
     1.Standard library imports
     2.Third-party imports
     3.CKAN imports




