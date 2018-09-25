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

# Sample Code
Here is a small example showing a python2 script connecting to msgserver and dumping messages received as JSON.  We generate Python3 messages for msgscope and msgserver, and run both in a Python3 environment.  Then generate Python2 versions and run our receiver script.

All of these commands, and our Python2 demo code, are run from the root of MsgTools

## Generate Message Code
Generate Python3 messages
``` 
msgparser msgtools/parser/test/messages/ ./obj/CodeGenerator/Python python
```

Run Msg server and msgscope
```
msgserver &
msgscope &
```
Confirm that msgscope shows all of our test messages in the upper left.

Now generate a Python2 variant of the test messages that reference our Python2 messaging class.
```
msgparser msgtools/parser/test/messages/ ./obj/CodeGenerator/Python2 python -m utils.python2.messaging
```

Create a test script to connect to msgserver, read messages, and parse them to JSON.  Call it _testpy2.py_.

Note that when initializing the Messaging class we provide a loaddir argument referencing the Python2 messages we generated. The only difference between our Python 3 and Python 2 messages is the messaging module we import.

```
import sys
import select
import hexdump
from utils.python2.messaging import Messaging
Messaging(loaddir='obj/CodeGenerator/Python2', debug=1)

import socket

def main():
    '''Quick and dirty read and parse....'''
    HOST = '127.0.0.1'    # The remote host
    PORT = 5678             # The same port as used by the server
    s = None

    try:
        s = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
        s.connect((HOST, PORT))
        s.setblocking(0)
    except:
        print('ERROR CONNECTING')
        sys.exit(1)

    print('CONNECTED')

    msg = Messaging.MsgClassFromName['Network.Connect']()
    msg.SetName('TestPy2')
    s.send(msg.rawBuffer())

    msg = Messaging.MsgClassFromName['Network.MaskedSubscription']()
    s.send(msg.rawBuffer())

    try:
        buf = []
        while True:
            sel = select.select([s], [], [s], 10.0)

            if s in sel[2]:
                print('Exception condition on socket')
                sys.exit(1)

            # Read new data if any present
            if s in sel[0]:
                print('Recv data..')
                buf += s.recv(512)

            
            # if we at least got a header
            while len(buf) >= Messaging.hdrSize:
                print('Processing data...')
                
                hdr = Messaging.hdr(bytearray(buf[0:Messaging.hdrSize]))
                print('Message ID %s' % hdr.GetMessageID())
                print('Data Length %s' % hdr.GetDataLength())

                if len(buf) >= hdr.GetDataLength():
                    # Got a full message - process it
                    fullmsg = Messaging.hdr(bytearray(buf[0:Messaging.hdrSize+hdr.GetDataLength()]))
                    msg = Messaging.MsgFactory(fullmsg)

                    print(hexdump.dump(msg.rawBuffer()))
                    print(type(msg))
                    jsonMsg = Messaging.toJson(msg) 
                    print(jsonMsg)

                    buf = buf[Messaging.hdrSize+msg.SIZE:]
                else:
                    break

    finally:
        s.close()

if __name__ == '__main__':
    main()  
```

Now run your test script in a **PYTHON 2** environment:
```
python testpy2.py
```

Send a TestCase1 message from MsgScope and make sure you see the correct JSON output.  Here is what you should see on the console from the test script above
```
python testpy2.py
loading module TestCase1
Registering TestCase1 as 0x7b
loading module TestCase4
Registering TestCase4 as 0x4d2
descending into directory  obj/CodeGenerator/Python2/Network
loading module Network.Connect
Registering Network.Connect as 0xffffff01
loading module Network.LogStatus
Registering Network.LogStatus as 0xffffff08
loading module Network.QueryLog
Registering Network.QueryLog as 0xffffff09
loading module Network.__init__
loading module Network.StopLog
Registering Network.StopLog as 0xffffff06
loading module Network.SubscriptionList
Registering Network.SubscriptionList as 0xffffff02
loading module Network.MaskedSubscription
Registering Network.MaskedSubscription as 0xffffff03
loading module Network.StartLog
Registering Network.StartLog as 0xffffff05
loading module Network.PrivateSubscriptionList
Registering Network.PrivateSubscriptionList as 0xffffff04
loading module Network.Note
Registering Network.Note as 0xffffff07
loading module Network.ClearLogs
Registering Network.ClearLogs as 0xffffff0a
loading module Network.History
Registering Network.History.GetData as 0xffffff0b
Registering Network.History.QueryResult as 0xffffff0c
Registering Network.History.Data as 0xffffff0d
loading module Printf
Registering Printf as 0xff
loading module __init__
loading module TextResponse
Registering TextResponse.Response as 0xa2
loading module TextCommand
Registering TextCommand.Command as 0xa1
descending into directory  obj/CodeGenerator/Python2/Taxonomy
descending into directory  obj/CodeGenerator/Python2/Taxonomy/Canidae
loading module Taxonomy.Canidae.AFox
Registering Taxonomy/Canidae.AFox as 0x1020001
loading module Taxonomy.Canidae.__init__
loading module Taxonomy.Canidae.Fox
Registering Taxonomy/Canidae.Fox as 0x1020004
loading module Taxonomy.Canidae.Dog
Registering Taxonomy/Canidae.Dog as 0x1010002
loading module Taxonomy.Canidae.Wolf
Registering Taxonomy/Canidae.Wolf as 0x1010001
loading module Taxonomy.__init__
loading module TestCase3
Registering TestCase3 as 0xffffff98
loading module BandwidthTest
Registering BandwidthTest as 0xd
loading module TestCase2
Registering TestCase2 as 0xffffff99
CONNECTED
Recv data..
Processing data...
Message ID 123
Data Length 18
00 00 00 00 00 00 00 7B 00 00 12 00 00 00 00 00 00 00 00 01 00 02 03 03 03 03 03 80 40 49 0F D0 00 00
<type 'instance'>
{"TestCase1": {"FABitsA": "1", "FieldB": "2", "FieldC": ["3", "3", "3", "3", "3"], "BitsA": "0.0", "BitsB": "0", "BitsC": "1", "FieldE": "3.14159011841", "FieldF": "1.828"}}
```