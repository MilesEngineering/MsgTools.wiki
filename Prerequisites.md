You'll need gnu make, Python3, and the [msgtools python package](https://pypi.python.org/pypi/msgtools/).  There are many ways to satisfy those requirements on many different systems.  Three typical environments, and a set of instructions for each environment, is below.

### Ubuntu
Install python3:
```
sudo apt-get install python3
```
Install MsgTools:
```
sudo pip3 install msgtools[gui]
```

### Windows
For Windows, you'll need:
* [cygwin](https://cygwin.com/setup-x86.exe) with gnu make
* Native Python3.  If you don't already have python, or don't know how to install Python, you should probably use [Miniconda](http://conda.pydata.org/miniconda.html).  After installing miniconda, install the required Python packages by executing:
```
conda install pyqt pyqtgraph pyyaml
pip install msgtools
```
or
```
pip install msgtools[gui]
```
The first choice uses pyqt from Conda, the 2nd choice uses pyqt5 from pip.
### OS X
For OS X, you'll also need python3 and Qt.  Python2 is installed in Mac OS X by default, but you'll need to install Python3 on your own.  You could install [Homebrew](https://brew.sh/), then do:
```
brew install python3
```
Other python packages:
```
pip3 install msgtools[gui]
```


## Done!
After that, open a terminal, go to the MsgTools directory, and type "make"!