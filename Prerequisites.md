You'll need gnu make, Python3, and the [msgtools python package](https://pypi.python.org/pypi/msgtools/).  There are many ways to satisfy those requirements on many different systems.  Three typical environments, and a set of instructions for each environment, is below.

### Ubuntu
Install python3:
```
sudo apt-get install python3 python3-pip
```
Install MsgTools:
```
pip3 install msgtools[gui] --user
```
-- or --
```
sudo pip3 install msgtools[gui]
```

### Windows
For Windows, you'll need:
* Native Python3.  If you don't already have python, or don't know how to install Python, you should probably use [the official Python for windows](https://www.python.org/downloads/windows/).  After installing python, install the required Python packages by executing:
```
pip install msgtools[gui]
```
* To invoke 'msgparser' to build code for your YAML, you'll most likely want [cygwin](https://cygwin.com/setup-x86.exe) with gnu make.  If you have an alternate means of invoking msgparser (a PowerShell script, a batch file, NMake file, python script, etc.), you won't need cygwin/Make.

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
MsgTools is installed and ready to use!  You need to define your systems' binary messages in YAML.  If you don't yet have YAML for your project, [MsgToolsExample](https://github.com/MilesEngineering/MsgToolsExample) is an excellent example, as well as live demo.  Clone MsgToolsExample, open a terminal, go to the MsgToolsExample directory, and type "make" to run msgparser on all the example messages.  Then run msglauncher (or individual msgtools commands such as msgserver/msgscope/msgscript/msgdebug/msginspector).