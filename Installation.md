You'll need gnu make, Python3, and several python packages.  There are many ways to satisfy those requirements on many different systems.  Three typical environments, and a set of instructions for each environment, is below.

### Ubuntu packages
Several Ubuntu packages need to be installed:
> sudo apt-get install python3-pyqt5 python3-yaml python3-numpy python3-pyqt5.qtwebsockets python3-pyqt5.qtserialport

Other python packages:
> sudo pip3 install pyqtgraph pylint

### Windows Installers
For Windows, you'll need:
* [cygwin](https://cygwin.com/setup-x86.exe) with make, python3 and python3-yaml (to invoke the code generator)
* Python (If you don't already have python, or don't know which way to install Python, you should probably use [Miniconda](http://conda.pydata.org/miniconda.html)).
    * To install the required Python packages with conda, open a conda prompt and do:
    > conda install pyqt pyqtgraph

### OS X
For OS X, you'll also need python3 and Qt.  Python2 is installed in Mac OS X by default, so you'll need to install Python3 on your own.  You could install [Homebrew](https://brew.sh/), then do:
> brew install python3

Other python packages:
> pip3 install pyyaml pyqt5 pyqtgraph

If you get an error when building gmock, cd to the gmock directory, and do
> CPPFLAGS=-DGTEST_USE_OWN_TR1_TUPLE=1 make -f MsgTools.mk
