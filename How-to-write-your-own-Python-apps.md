# Generic Tools
Before writing your own apps, familiarize yourself with the existing generic tools: [[MsgServer]], [[MsgScope]], [[MsgInspector]], [[MsgDebug]], [[MsgScript]], [[Lumberjack]], [[Multilog]], [[NoiseMaker]]

Those tools all use reflection on the auto-generated Python code based on your message definitions, and should be useful in your system with no modification.  If you'd like to create a new tool that uses reflection, use one of them as a model.

# Specific Tools
Sometimes you don't want a generic tool, you want something that serves a specific purpose.  Whether in a GUI or CLI python script, you can instantiate messages by name and access fields by name, without using reflection.  For simple procedural scripts, you may be better off writing command-line Python scripts.  Hitting 'new file' in [[MsgScript]] will populate the editor window with a little bit of boilerplate code you will probably find useful.  For GUIs your best option is to use PyQt5 like all the GUI generic tools do (just without using reflection).