The code generator is written in Python3, and supports reading message definitions in JSON and YAML.  Because Python's JSON and YAML parsing outputs Python Dictionaries, it's trivial to support both.

The Message Tools (MsgServer, MsgScope, MsgInspector) need to be cross-platform, and Qt has been chosen as the toolkit.  For C++, Qt 5.x must be used.  For Python GUI applications, PyQt is used.  The C++ code uses features from C++11, so gcc >= 4.8 is required.  The main development platform is linux, specifically Ubuntu 16.04.  The code generator and makefile system has been tested on Windows  with cygwin and cygwin python.  For windows platforms, it is recommended to use native Qt and native Python (preferably miniconda/anaconda).

Currently builds are created and tests are run using Makefiles.

### Ubuntu packages
Several Ubuntu packages need to be installed:

> sudo apt-get install qt5-default python3-pyqt4 python3-yaml python3-numpy

### Other python packages:

> sudo pip3 install pyqtgraph pylint

## In summary:

Item | Technology
-----------------------| -------------------------------------------------------------
Revision Control       | [Git/Github](https://github.com/MilesEngineering/MsgTools/)
Continuous Integration | [Travis-CI](https://travis-ci.org/MilesEngineering/MsgTools)
Issue Tracker          | [Trello](https://trello.com/b/6FB7KI6j/message-tools-project)
Build System           | Makefiles
Scripting Language     | Python3
Cross platform toolkit | Qt
GUI language           | C++/Qt5, Python3/[PyQt](https://wiki.python.org/moin/PyQt)
Message Definitions    | YAML/JSON
C++ compiler           | gcc >= 4.8 (for C++11 support)