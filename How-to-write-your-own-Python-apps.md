# Generic Tools
Before writing your own apps, familiarize yourself with the existing generic tools: [[MsgServer]], [[MsgScope]], [[MsgInspector]], [[MsgDebug]], [[MsgScript]], [[Lumberjack]], [[Multilog]], [[NoiseMaker]]

Those tools all use reflection on the auto-generated Python code based on your message definitions, and should be useful in your system with no modification.  If you'd like to create a new tool that uses reflection, use one of them as a model.

# Specific Tools
Sometimes you don't want a generic tool, you want something that serves a specific purpose.  Whether in a GUI or CLI python script, you can instantiate messages by name and access fields by name, without using reflection.  For simple procedural scripts, you may be better off writing command-line Python scripts.  Hitting 'new file' in [[MsgScript]] will populate the editor window with a little bit of boilerplate code you will probably find useful.  For GUIs your best option is to use PyQt5 like all the GUI generic tools do (just without using reflection).

### Creating messages
```
# All fields default values
tc1 = Messaging.Messages.TestCase1()
# override a few defaults
tc1 = Messaging.Messages.TestCase1(FieldC=[3,2,1], FieldE=2.71828)
```

### Setting fields
```
tc1.FieldB = 3
tc1.SetFieldB(3)
# array element number 2 (0-based indexing)
tc1.SetFieldC(2, 3)
# first three array elements
tc1.FieldC = [8,6,7]
```

### Getting fields
```
tc1.GetFieldA()
# same as above
tc1.FieldA
# gets *entire* array
tc1.FieldC
# just one element
tc1.GetFieldC(2)
# same as above, but much less efficient.  Gets entire array then only uses one element.
tc1.FieldC[2]
```

### CSV and JSON
```
print('json: ' + tc1.toJson())
print('csv: ' + tc1.toCsv())
# any fields left out of JSON are set to their default values
tc2 = Msg.fromJson({"TestCase2": {"F1": "Val1", "F2": ["1.0", "2.0", "4.0"], "Field6": 1}})
```