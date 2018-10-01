# Overview

The various MsgTools applications are written for Python 3.  That is to say, MsgTools only supports Python3 natively.  Be that as it may, it is still possible to generate message code compatible with Python 2.  We don't officially support Python2 as part of MsgTools, but as of [#118](https://github.com/MilesEngineering/MsgTools/pull/118) Python2 is supported for all but header conversion.

# What to do if Python2 Breaks

You have two tools at your disposal to support Python 2 if the current solution doesn't work for you.  The fundamental break points are going to be code in the templates (either by the template or the python language module), or the dependent messaging.py module.

The template and/or language file can be solved by writing a custom plugin and or/template to resolve any Python2 conflicts.

If the messaging module is the only problem, you can use the -m option on msgparser to write and spec your own messaging.py module to bypass the issue.  Unless you are using some of the convenience functions (msgjson, msgcsv, etc.) you can simply stub the messaging.py module out and invoke message code directly.

# Sample Code
The following code runs on Python 2 and 3.  Note that I am running from the root of MsgTools here to properly resolve the msgtools.lib package.  You will need to locate this package (and place messaging.py), or use the -m msgparser option to override where messaging.py resides.

Steps to use this sample code are:
1. cd MsgTools (root)
2. Build test messages: msgparser msgtools/parser/test/messages/ ./obj/CodeGenerator/Python python
3. python3 msgserver &
4. python3 msgscope &
5. python testpy2.py

Send a test message from MsgScope and observe output on the console.

testpy2.py sample code
```
import sys
import select
import hexdump
import msgtools.lib.msgjson as msgjson
import msgtools.lib.msgcsv as msgcsv
from msgtools.lib.messaging import Messaging
Messaging.debug = 1
Messaging.LoadAllMessages(loaddir='obj/CodeGenerator/Python')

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

    msg = Messaging.MsgFactory(None, name='Network.Connect')
    msg.SetName('TestPy2')
    s.send(msg.rawBuffer())

    msg = Messaging.MsgFactory(None, name='Network.MaskedSubscription')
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
                    print(msgjson.toJson(msg))
                    print(msgcsv.toCsv(msg))

                    buf = buf[Messaging.hdrSize+msg.SIZE:]
                else:
                    break

    finally:
        s.close()

if __name__ == '__main__':
    main()  
```

Note: For Messaging.LoadAllMessages we explicitly tell Messaging where to load messages from.

Sample Output
```
python testpy2.py 
loading module TestCase1
('Registering', 'TestCase1', 'as', '0x7b')
loading module TestCase4
('Registering', 'TestCase4', 'as', '0x4d2')
('descending into directory ', 'obj/CodeGenerator/Python/Network')
loading module Network.Connect
('Registering', 'Network.Connect', 'as', '0xffffff01')
loading module Network.LogStatus
('Registering', 'Network.LogStatus', 'as', '0xffffff08')
loading module Network.QueryLog
('Registering', 'Network.QueryLog', 'as', '0xffffff09')
loading module Network.__init__
('descending into directory ', 'obj/CodeGenerator/Python/Network/__pycache__')
loading module Network.StopLog
('Registering', 'Network.StopLog', 'as', '0xffffff06')
loading module Network.SubscriptionList
('Registering', 'Network.SubscriptionList', 'as', '0xffffff02')
loading module Network.MaskedSubscription
('Registering', 'Network.MaskedSubscription', 'as', '0xffffff03')
loading module Network.StartLog
('Registering', 'Network.StartLog', 'as', '0xffffff05')
loading module Network.PrivateSubscriptionList
('Registering', 'Network.PrivateSubscriptionList', 'as', '0xffffff04')
loading module Network.Note
('Registering', 'Network.Note', 'as', '0xffffff07')
loading module Network.ClearLogs
('Registering', 'Network.ClearLogs', 'as', '0xffffff0a')
loading module Network.History
('Registering', 'Network.History.GetData', 'as', '0xffffff0b')
('Registering', 'Network.History.QueryResult', 'as', '0xffffff0c')
('Registering', 'Network.History.Data', 'as', '0xffffff0d')
loading module Printf
('Registering', 'Printf', 'as', '0xff')
loading module __init__
('descending into directory ', 'obj/CodeGenerator/Python/__pycache__')
loading module TextResponse
('Registering', 'TextResponse.Response', 'as', '0xa2')
loading module TextCommand
('Registering', 'TextCommand.Command', 'as', '0xa1')
('descending into directory ', 'obj/CodeGenerator/Python/Taxonomy')
('descending into directory ', 'obj/CodeGenerator/Python/Taxonomy/Canidae')
loading module Taxonomy.Canidae.AFox
('Registering', 'Taxonomy/Canidae.AFox', 'as', '0x1020001')
loading module Taxonomy.Canidae.__init__
('descending into directory ', 'obj/CodeGenerator/Python/Taxonomy/Canidae/__pycache__')
loading module Taxonomy.Canidae.Fox
('Registering', 'Taxonomy/Canidae.Fox', 'as', '0x1020004')
loading module Taxonomy.Canidae.Dog
('Registering', 'Taxonomy/Canidae.Dog', 'as', '0x1010002')
loading module Taxonomy.Canidae.Wolf
('Registering', 'Taxonomy/Canidae.Wolf', 'as', '0x1010001')
loading module Taxonomy.__init__
('descending into directory ', 'obj/CodeGenerator/Python/Taxonomy/__pycache__')
loading module TestCase3
('Registering', 'TestCase3', 'as', '0xffffff98')
loading module BandwidthTest
('Registering', 'BandwidthTest', 'as', '0xd')
loading module TestCase2
('Registering', 'TestCase2', 'as', '0xffffff99')
CONNECTED
Recv data..
Processing data...
Message ID 123
Data Length 18
00 00 00 00 00 00 00 7B 00 00 12 00 00 00 00 00 00 00 00 01 00 02 03 03 03 03 03 80 40 49 0F D0 00 00
<type 'instance'>
{"TestCase1": {"FABitsA": "1", "FieldB": "2", "FieldC": ["3", "3", "3", "3", "3"], "BitsA": "0.0", "BitsB": "0", "BitsC": "1", "FieldE": "3.14159011841", "FieldF": "1.828"}}
1, 1, 2, 3, 3, 3, 3, 3, 128, 0.0, 0, 1, 3.14159011841, 1.828, 
Recv data..
Processing data...
Message ID 123
Data Length 18
00 00 00 00 00 00 00 7B 00 00 12 00 00 00 00 00 00 00 00 01 00 02 03 03 03 03 03 80 40 49 0F D0 00 00
<type 'instance'>
{"TestCase1": {"FABitsA": "1", "FieldB": "2", "FieldC": ["3", "3", "3", "3", "3"], "BitsA": "0.0", "BitsB": "0", "BitsC": "1", "FieldE": "3.14159011841", "FieldF": "1.828"}}
1, 1, 2, 3, 3, 3, 3, 3, 128, 0.0, 0, 1, 3.14159011841, 1.828, 
```