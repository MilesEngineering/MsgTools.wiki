# How to Generate Code
msgparser is the tool responsible for generating code from YAML.  You'll want to setup your YAML files and code generation according to your specific project, but you can see the _make test_ target for an example of how a project might be setup.

# How does MsgTools find my messages?
The MsgTools utilities are Python based, and therefore require that you generate Python message files to use them.  When you  launch any utility it will search for your generated code and import message definitions from there.  This all happens in messaging.py in the Messaging class constructor.

The algorithm is fairly straightforward.  MsgTools looks for the directory obj/CodeGenerator/Python.  It starts by looking in ../../.. (which should be a level above MsgTools by default.  From there MsgTools looks at the current working directory, and then checks each higher folder until the root directory is reached.

Messaging does provide an argument that allows you to specify your own directory, however most of the MsgTools utilities don't support this option at this time.

## Specifying Message Location
Most tools also support a --msgdir command line option that allows you to specify where generated code is located.  Try the -h option for the tool your interested in to see if this option is supported.
