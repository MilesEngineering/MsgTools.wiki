The code generator is written in Python3, and supports reading message definitions in JSON and YAML.  Because Python's JSON and YAML parsing outputs Python Dictionaries, it's trivial to support both.

The Message Tools (MsgServer, MsgScope, MsgInspector) need to be cross-platform, and Qt has been chosen as the toolkit.  For C++, Qt 5.x must be used, but currently PySide doesn't support Qt5, so PySide Python applications must use Qt4.  PyQt supports only Qt5, but is only available with GPL and commercial licenses, not LPGPL.  The C++ code uses features from C++11, so gcc >= 4.8 is required.

Currently builds are created and tests are run using Makefiles.  There's talk of switching to SCons or Waf to reduce the number of external dependencies.

### Ubuntu packages
Several Ubuntu packages need to be installed:

> sudo apt-get install qt5-default

> sudo apt-get install python3-pyside

> sudo apt-get install python3-yaml

> sudo apt-get install python3-numpy

> sudo pip3 install pyqtgraph


#### PySide Linker Errors

http://stackoverflow.com/questions/18369516/pyside-import-error-on-ubuntu-13-04

### Pylint configuration

Read the basic Pylint tutorial, very useful:

http://docs.pylint.org/tutorial.html

Install PyLint (Ubuntu):

As usual, make sure you install pylint for Python 3. The default commands will install pylint for python 2. Use Pip3:

>sudo pip3 install pylint



## In summary:

Item | Technology
-----------------------| -------------------------------------------------------------
Revision Control       | [Git/Github](https://github.com/MilesEngineering/MsgTools/)
Continuous Integration | [Travis-CI](https://travis-ci.org/MilesEngineering/MsgTools)
Project Management     | Formerly [targetprocess](https://milesengineering.tpondemand.com), evaluating replacements
Build System           | Makefiles
Scripting Language     | Python3
Cross platform toolkit | Qt
GUI language           | C++/Qt5, Python3/[PySide](http://qt-project.org/wiki/PySide)
Message Definitions    | YAML/JSON
C++ compiler           | gcc >= 4.8 (for C++11 support)