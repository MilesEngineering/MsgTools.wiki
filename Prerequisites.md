You'll need gnu make and Python3.  There are many ways to satisfy those requirements on many different systems.  Three typical environments, and a set of instructions for each environment, is below.

### Ubuntu packages
Several Ubuntu packages need to be installed:
> sudo apt-get install python3

Other python packages:
> sudo pip3 install msgtools[gui]

### Windows Installers
For Windows, you'll need:
* [cygwin](https://cygwin.com/setup-x86.exe) with gnu make
* Native Python3.  If you don't already have python, or don't know how to install Python, you should probably use [Miniconda](http://conda.pydata.org/miniconda.html).  After installing miniconda, install the required Python packages by executing:
    > conda install pyqt pyqtgraph pyyaml
    > pip install msgtools

### OS X
For OS X, you'll also need python3 and Qt.  Python2 is installed in Mac OS X by default, but you'll need to install Python3 on your own.  You could install [Homebrew](https://brew.sh/), then do:
> brew install python3

Other python packages:
> pip3 install msgtools[gui]


## Done!
After that, open a terminal, go to the MsgTools directory, and type "make"!