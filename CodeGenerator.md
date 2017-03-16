The Code Generator is written in python, and parses message definition files in YAML format.  The format of YAML used is documented in HTML 
[in a file in the source code repository](http://htmlpreview.github.com/?https://github.com/MilesEngineering/MsgTools/blob/master/Docs/MessageSyntax.html)

The Code Generator uses language-specific plugins for each language it produces output for.  Currently there are plugins to produce output for:
* C/C++
* Java
* Javascript
* Matlab
* Python
* for HTML documentation.

Previously, MsgTools developers have created plugins to produce generated code for Simulink, VHDL and Perl.

The code generator uses template files as an input, to determine the basic format of the output produced.  Each template file is a text file that is written to appear just like you'd like the output to appear, but with tags in angle brackets that the code generator will replace with strings based on what is in the message definition file.  These can be simple substitutions like <MSGNAME> and <MSGID> (that give the name and ID of the message), or long complicated substitutions like <ACCESSORS> (to produce a set of functions that set/get every field defined in the message).