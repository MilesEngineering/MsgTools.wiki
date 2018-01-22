# Overview
Android Server is an Android equivalent of Message Server (_msgserver_).  Android Server opens connections via Bluetooth, TCP, and Websockets and routes any message received to all other connected clients.  The sender does not get an echoed copy.  Android Server also supports binary logging in a format that can be parsed by _msglumberjack_ into CSV files.

A critical design assumption of the app is it assumes all traffic utilizes a NetworkHeader.  You will notice that the Bluetooth implementation converts NetworkHeaders to BluetoothHeaders on receive and send.

# Exceptional Messages
AndroidServer does not require specific message implementations.  As long as a message conforms to the NetworkHeader or BluetoothHeader (in the case of BT connections), Android Server will route and log the message.  The files and messages below are specific to Android Server/Message Server and are the only exceptions:

* NetworkHeader
* BluetoothHeader
* StartLog 
* StopLog 
* QueryLogStatus
* Connect (required but not supported)
* MaskedSubscription (required but not supported)
* SubscriptionList (required but not supported)
* PrivateSubscriptionList (required but not supported)

# Bluetooth Connection
At the time of writing AndroidServer supports a primitive Bluetooth implementation.  The app does not handle discovery and pairing (you must use Android's built in Bluetooth Manager for that).  On launch the app attempts to open an RFCOMM connection to all paired Bluetooth devices.  If the device is not in range, or a connection is lost the app does not attempt to reconnect.

# TCP and Keep Alive
You will notice that broken TCP connections persist in the UI.  They will eventually go away under normal TCP lost connection protocol, but this can take a couple of hours.  At some point we may decide to proactively clean up any connection that has a send error on the assumption the connection has been broken, or give the user the option to force close a connection.  For now the app simply persists these connections.

# Logging
Logs are dumped to the SD card under _/sdcard/MessageServer/_.  You can use ADB to download and delete logs as desired.  There is no UI at this time to do so.  Logs are in binary format and are simply NetworkHeader+Payload.  Because Android Server is message agnostic it will log any message that comes in without needing a full generated code base.  With exceptions as noted above.

# Configuring and Building the App
Android Server uses a plugin architecture to facilitate customizations to the base Message class and Bluetooth to Network Header translations (MessageHandler.java).  Your first step on any project is probably going to be creating your own local msgplugin folder and copying the MsgTools defaults into that directory.  Then modifying the files as appropriate to your specific message implementation.

Building the app can be done via make (_make android_).  We have provided command line Gradle parameters that allow you to specify your own msgplugin and generated message folders.  Here is an example command line you can include in your own project's makefile

_./gradlew -Pplugindir=../../MyAndroidServer -Pmsgdir=../../obj/CodeGenerator/Java build -x lint_

MyAndroidServer should have a _msgplugin_ folder/package beneath it with Message.java and MessageHandler.java files.

This arrangement works well if you are not modifying the app.  Once you start customizing the app you'll probably be using Android Studio and you will have to do some custom Gradle setup to include the plugin and generated message code if you want to see this code within Android studio.  You can overload the existing MsgTools Gradle file pretty easily to handle your own configuration.