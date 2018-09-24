# Overview

The various MsgTools applications are written for Python 3.  That is to say, MsgTools only supports Python3 natively.  Be that as it may, it is still possible to generate message code compatible with Python 2.  We don't officially support Python2 as part of MsgTools, however this page outlines how you can use generated code in Python 2 with a little work.

Generated Python code from the built-in python templates (_msgtools/parser/python/Template.py and HeaderTemplate.py_) relies on the messaging module (_msgtools/lib/messaging.py_).  The messaging module provides a message module import crawler in addition to numerous utility functions.  As each message module is loaded, a Messaging.Register function is invoked that registers the new message with the messaging.Messaging class.  This allows you to use factory methods to create new messages, in addition to reflection to generate CSV and JSON formats amongst other things.

# Decisions Decisions...
You have a couple of ways to go with respect to using generated message code with Python2.  

The first option is to ignore the messaging module.  In this instance you would create your own header and message template that strips out the messaging module references, and use the -t and -ht command line options for msgparser to generate code.  For most applications this is perfectly adequate as you can still create and parse messages directly.  

Your second option, assuming you want to leverage the utility functions provided by the messaging module, is to use the provided _utils/python2/messaging.py_ module.  The trick is you need to get this file into your path so your code picks up the right messaging module on import.  

