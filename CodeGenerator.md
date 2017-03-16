The Code Generator is written in python, and parses message definition files in YAML format.  The format of YAML used is documented in HTML 
[in a file in the source code repository](http://htmlpreview.github.com/?https://github.com/MilesEngineering/MsgTools/blob/master/Docs/MessageSyntax.html)

The Code Generator uses language-specific plugins for each language it produces output for.  Currently there are plugins to produce output for:
* C/C++
* Java
* Javascript
* Matlab
* Python
* HTML documentation.

Previously, MsgTools developers have created plugins to produce generated code for Simulink, VHDL and Perl.

The generated code that is produced has very few external dependencies.  All it cares about is packing and unpacking data from an array of bytes, with control over the endian of the byte array.  Because of this, the generated code is specific to a language, but not very tightly tied to a particular operating system or environment.

The code generator uses template files as an input, to determine the basic format of the output produced.  Each template file is a text file that is written to appear just like you'd like the output to appear, but with tags in angle brackets that the code generator will replace with strings based on what is in the message definition file.  These can be simple substitutions like <MSGNAME> and <MSGID> (that give the name and ID of the message), or long complicated substitutions like <ACCESSORS> (to produce a set of functions that set/get every field defined in the message).  The template file may contain details of the environment you'll be running the generated code in, but modifying the template files is done just like writing code in your language of choice.  If by default the Code Generator doesn't produce output suitable for your environment, it's very likely that you can make it do so by simply writing a new template file, *not* a new language plugin!  You won't need to know python to do that, you'll only need to know the language you care about producing output for.

The core of the code generator is [MsgParser.py](https://github.com/MilesEngineering/MsgTools/blob/master/CodeGenerator/MsgParser.py) and [MsgUtils.py](https://github.com/MilesEngineering/MsgTools/blob/master/CodeGenerator/MsgUtils.py), which are ~450 lines of Python code.  MsgParser.py takes a command-line argument that tells it the filename of a Python module to load, that is specific to the language the code generator will produce output for.  These plugins are generally 200-400 lines of python code, and take a skilled python developer who is familiar with MsgTools less than a week to write.  This means that if you have a fully working system with 1000s of messages defined in YAML, and you'd like to support a brand new language, you can do so in just a few days of work!  A major goal of MsgTools is that the software is written simply, cleanly, and concisely.  Because there is so little of it, it's very possible to become familiar with it by reading it, rather than reading documentation about it.  Of course, during normal use, the majority of developers do not need to know how MsgTools works: they simply type 'make' to build everything, and then use the generated code in their programs!  If you *do* want to create a new language plugin, you'll definitely be reading source code of existing plugins to figure out how to do so.