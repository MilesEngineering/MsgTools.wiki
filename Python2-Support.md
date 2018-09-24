# Overview

The various MsgTools applications are written for Python 3.  That is to say, MsgTools only supports Python3 natively.  Be that as it may, it is still possible to generate message code compatible with Python 2.  We don't officially support Python2 as part of MsgTools, however this page outlines how you can use generated code in Python 2 with a little work.

Generated Python code from the built-in python templates (_msgtools/parser/python/Template.py and HeaderTemplate.py_) relies on the messaging module (_msgtools/lib/messaging.py_).  The messaging module provides a message module import crawler, in addition to numerous utility functions.  As each message module is loaded, a Messaging.Register function is invoked that registers the new message with the messaging.Messaging class.  This allows you to use factory methods to create new messages, in addition to reflection to generate CSV and JSON formats amongst other things provided by the messaging module.

The good news is, at the time of writing, generated messages from the built-in templates are Python2 compatible other than the dependencies on the messaging module, which is not Python2 compatible.

# Decisions Decisions...
What to do? What to do?  There are numerous options, each with it's own pros and cons.

## Use a Python2 Compatible Messaging Module
We have supplied an unsupported messaging module at _utils/python2_.  You can copy this file into your project and use the _--messaging_ option for msgparser to specify the messaging module path with the built-in Python templates.  Good as you get full MsgTools support through the messaging module.  Bad because the built-in templates may eventually not be Python2 compatible, OR the messaging module interface changes and breaks the python2 module.

## Use Custom Templates
Here you provide your own templates that eliminate, or work around the messaging dependency.  Great because you completely ditch the messaging module and have one less thing to deal with.  Bad if you wanted some of the utility functions messaging provides, and you're not supporting your own templates.

## BYOM - Bring Your Own Messaging
Generated message code does not rely on much of the messaging module.  Truthfully we could probably split the messaging module into two parts, and for the parts we do use it wouldn't be that bad to maintain Python2 and 3 compatibility.  That said, no reason you can't write your own Messaging class that is simply stubs to make the imports happy, or provides your own custom functionality.  Again you can use the _--messaging_ option for msgparser to specify your messaging module package with the built-i templates.  You run the risk generated code from the built-in templates eventually isn't Python2 compatible here.  

# What MsgTools Does Do For You
We have setup msgparser to output an empty __init__.py file for each directory in the generated code output to make the Python2 package loader happy.

As noted, we've also provided ways you can provide your own templates, or messaging module to allow you to use Python2 with generated code.

Beyond that you're on your own.  Good luck!