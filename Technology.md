The code generator is written in Python, and supports reading message definitions in JSON and YAML.  Because Python's JSON and YAML parsing outputs Python Dictionaries, it's trivial to support both.

The Message Tools (MsgServer, MsgScope, MsgInspector) need to be cross-platform, and Qt5 has been chosen as the toolkit.  For both C++ and Python, Qt 5.x must be used.  Python GUI applications require Python3.  The C++ code uses features from C++11, so gcc >= 4.8 is required.  The main development platforms are linux, specifically Ubuntu 16.04, and cygwin on Windows 10.  For windows platforms, it is recommended to use native Qt and native Python (preferably miniconda/anaconda), not cygwin Python.

## In summary:

Item | Technology
-----------------------| -------------------------------------------------------------
Revision Control       | [Git/Github](https://github.com/MilesEngineering/MsgTools/)
Continuous Integration | [Travis-CI](https://travis-ci.org/MilesEngineering/MsgTools)
Issue Tracker          | [Trello](https://trello.com/b/6FB7KI6j/message-tools-project)
Build System           | Makefiles
Scripting Language     | Python3
Cross platform toolkit | Qt5
GUI language           | C++11/Qt5, Python3/[PyQt5](https://wiki.python.org/moin/PyQt)
Message Definitions    | YAML/JSON
C++ compiler           | gcc >= 4.8 (for C++11 support)