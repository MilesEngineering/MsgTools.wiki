# Overview
At the base of the system is a programming-language-independent [interface description language](http://en.wikipedia.org/wiki/Interface_description_language), used to describe message binary structure formats.  A [[CodeGenerator]] processes message files as inputs, using language-specific plugins and output-format-specific templates.  In this way, message parsing code in many different languages, suited for many different software architectures, is produced.

Because the message binary formats (and other metadata such as units and descriptions) exist, [type introspection](http://en.wikipedia.org/wiki/Type_introspection) can be used to create generic utilities to construct and parse messages, without hard-coding any of the specifics of a message format into those utilities.  The two most prominent examples are [[MsgScope]] (a tree based message construction/parsing GUI), and [[MsgInspector]] (a row-based message viewer).

# Summary of Available Tools
The following sections outline all of the available tools, with a brief summary for when/why you would use each tool.  Almost all of the tools support command line help via the -h command line argument.  We let the command line help and code speak for itself when it comes to details.  This page simply outlines the tools are available to point you in the right direction.

For each section we provide the name of the tool, followed by its command line name if you are using MsgTools as a pip installed package.

## MsgParser [msgparser]
MsgParser is the MsgTools code generator.  MsgParser takes YAML message definitions, a target language, and message templates as inputs and outputs message code for the target language.  MsgParser supports c/cpp, dart, html, java, javascript, matlab, python, and swift out of the box.  A plugin architecture is also available if you want to extend MsgTools to support additional languages.   If you're not happy with the stock templates provided by MsgTools you are also free to specify your own.

## MsgServer [msgserver]
MsgServer simply listens for incoming data on a connection, and then reflects that data to all other connected clients.  MsgServer supports USB/serial, Bluetooth RFCOMM, TCP, and Websocket connections.  MsgServer also has a plugin model allowing you to define your own connections if necessary.  MsgServer also has a logging feature that allows you to write all incoming traffic to a log file.  This file can be post-processed with MsgLumberjack or your own tools.

## MsgScope [msgscope]
MsgScope is perhaps the handiest tool for development. With MsgScope you can send and receive any message, filling in data values for outgoing messages.

## MsgInspector [msginspector]
MsgInspector is a handy utility for looking at tabular timelines of incoming messages.  Inspector also allows you to set a sort field for a message allowing you to sort your messages by other criteria.

## MsgLumberjack [msglumberjack]
MsgLumberjack allows you to convert incoming messages traffic (from a socket or file) into a set of human readable CSV files.  It's handy for importing data into spreadsheets, databases, or other tools.

## MsgMultilog [msgmultilog]
MsgMultilog is a variant of MsgScope.  It allows you to tailor a UI to a specific set of messages, and grants the ability to send messages as well.

## MsgNoiseMaker [msgnoisemaker]
MsgNoiseMaker is a handy utility for generating message traffic at various bandwidths.  By default it cycles through all of the defined messages, but you can filter to just messages you're interested in as well.

## MsgBandwidthTester [msgbandwidthtester]
MsgBandwidthTester sends BandwidthTest messages at rates and bursts you set in the UI.  MsgBandwidthTester listens for echo responses (see MsgBandwidthTestEcho) and presents roundtrip times, and approximate throughput.

## MsgBandwidthTestEcho [msgbandwidthtestecho]
MsgBandwidhTestEcho is the counterpart to MsgBandwidthTester.  It simply listens for BandwidthTest messages, timestamps them and sends them back out again.  There is also an option to randomly drop messages at a certain rate in case you want to explore system response to lost messages.

## MsgInitWebApp [msginitwebapp]
MsgInitWebApp will create a barebones web app for you that provides Websocket and logging functionality.  You may specify support for visual HTML components, or non-visual components if you want to provide your own UI.