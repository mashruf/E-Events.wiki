# Pydoc

The pydoc module automatically generates documentation from Python modules. The documentation can be presented as pages of text on the console, served to a Web browser, or saved to HTML files.

For modules, classes, functions and methods, the displayed documentation is derived from the docstring (i.e. the doc attribute) of the object, and recursively of its documentable members. If there is no docstring, pydoc tries to obtain a description from the block of comment lines just above the definition of the class, function or method in the source file, or at the top of the module.

Pydoc module in Python can be used to generate documentation in the form of html pages or even on the console

<pre>python -m pydoc</pre>

This command gives options like view the pydoc for a file, -k search for different libraries, -p allows to open a page in web browser to view python packages, -g provides a graphical interface for looking documentation, -w writes an html output. Below are the sample commands that you can fire for testing.

<pre>python -m pydoc yourpythonfile
python -m pydoc -k ftplib
python -m pydoc -p 314
python -m pydoc -w file</pre>

We have created two sample files in a directory file1.py and file2.py which has a simple code with a single line of comment.

<pre>def f2m(ft):
    """ Return the number of meters eq to feet """
    return 0.30 * ft</pre>

One way to see the comment of the files is to simply write below in the same file and you can run python file.py and it would show the comments.

<pre>help(f2m)</pre>

Other way to see this is to write the command

<pre>python -m pydoc file1</pre>

One more way to see the comments in an html page by typing this command and exporting it to html

<pre>python -m pydoc -w <dir></pre>

If you have multiple python files and if you want to generate HTML into separate folder then simple shell commands can do the job. Below code generates a folder 'htmldocs' and then generates html and moves them to this new folder. If you open any one at the right hand top corner you can see index option through which you can navigate through other pages.

<pre>mkdir -p htmldocs
pydoc -w `find . -name '*.py'`
mv *.html htmldocs</pre>
