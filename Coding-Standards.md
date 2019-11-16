We will use PEP-8 as our coding standard.Please follow the link given below.

[PEP-8 coding standard tutorial](https://www.datacamp.com/community/tutorials/pep8-tutorial-python-code)
Python coding standards:

For Python code style follow PEP 8 plus the guidelines below.

<<<Varilable Nameing:

Example
     >>> var = 23.5
     >>> print(var)
     23.5

    >>> var = "Now I'm a string"
    >>> print(var)
     print("Hello, World!")

<<< Python loops:

      IF-Else
      Example
       a = 33
      b = 33
     if b > a:
      print("b is greater than a")
    elif a == b:
    print("a and b are equal")

    For-loops
Example  
       fruits = ["apple", "banana", "cherry"]
      for x in fruits:
         if x == "banana":
             break
        print(x)


<<< Imports:

Don’t use "from module import *. Instead list the names you need explicitly:

      "from module import name1, name2"

<<< Use parenthesis around the names if they are longer than one line:

  " from module import (name1, name2, ...
    name12, name13)"


<<< Indentation:

        if True:
          print("If works")

And also this for loop with print statement is indented with 4 spaces:

       for element in range(0, 5):
          print(element)

<<< Blank Lines:

        .test_swap_operations()

<<< Whitespaces in Expressions and Statements:

Example x = 1
        y = 2
        x+y
        long_variable = 3

<<< Absolute and Relative Imports:

 An absolute import is an import that uses the absolute path of the function or class, separated by .. For example,

            import sklearn.linear_model.LogisticRegression
            from ..bubble_sort import BubbleSort

<<< Wildcard Imports:
 Lastly, you should try to avoid wildcard imports, because they do not add to the readability; You have no view on which classes 
, methods or variables you are using from your module, for example:

            from scikit import *

<<< Comments:

Comments start with the # symbol. 
Example
       # This is a Python single line comment

<<< Create a Class:

     To create a class, use the keyword class:

Example
Create a class named MyClass, with a property named x:

      class MyClass:
      x = 5

<<< Python File Open:

How to open file on this PC?

         File name="demofile.txt"
Example
      f = open("demofile.txt", "r")
      print(f.read())

<<< Python MySQL Create Database:

Example
Try connecting to the database "mydatabase":

      import mysql.connector

       mydb = mysql.connector.connect(
       host="localhost",
       user="yourusername",
       passwd="yourpassword",
       database="mydatabase"
)
