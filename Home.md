Welcome to the MsgTools wiki!

This project exists to make generic tools to ease implementing fixed format binary messages, typically for embedded systems.

At the base of the system is a programming-language-independent [interface description language](http://en.wikipedia.org/wiki/Interface_description_language), used to describe message binary structure formats.  A code generator processes IDL message files as inputs, using language-specific plugins and output-format-specific templates.  In this way, message parsing code in many different languages, suited for many different software architectures, is produced.

Because the message binary formats (and other metadata such as units and descriptions) exist, [type introspection](http://en.wikipedia.org/wiki/Type_introspection) can be used to create generic utilities to construct and parse messages, without hard-coding any of the specifics of a message format into those utilities.  The two most prominent examples are [[MsgScope]] (a tree based message construction/parsing GUI), and [[MsgInspector]] (a row-based message viewer).