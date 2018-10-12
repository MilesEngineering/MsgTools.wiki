The code generator is written in Python, and supports reading message definitions in JSON and YAML.  Because Python's JSON and YAML parsing outputs Python Dictionaries, it's trivial to support both.

The Message Tools ([[MsgServer]], [[MsgScope]], [[MsgInspector]], [[MsgDebug]], [[MsgScript]], etc.) need to be cross-platform, and Qt5 has been chosen as the toolkit.  Python GUI applications require Python3 and Qt 5.x.  The main development platforms are linux, specifically Ubuntu 16.04, and cygwin on Windows 10.  For GUI applications on windows, it is recommended to use [native Python](https://www.python.org/downloads/windows/) with native Qt, not cygwin Python.

## In summary:

Item | Technology
-----------------------| -------------------------------------------------------------
Revision Control       | [Git/Github](https://github.com/MilesEngineering/MsgTools/)
Continuous Integration | [Travis-CI](https://travis-ci.org/MilesEngineering/MsgTools)
Issue Tracker          | [Github](https://github.com/MilesEngineering/MsgTools/issues)
Build System           | Makefiles
Scripting Language     | Python3
Cross platform toolkit | Qt5
GUI language           | Python3/[PyQt5](https://wiki.python.org/moin/PyQt)
Message Definitions    | YAML/JSON