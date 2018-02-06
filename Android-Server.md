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

# Security
The app supports SSL connections for Websockets, allowing you to connect with web apps.  To enable SSL it's recommended that you create your own CA, and sign a cert for your copy of Android Server.  There are definitely slightly easier ways to handle SSL, this covers the first cut run at it.

**CAUTION: Performing these steps will allow ANY certificate signed by your CA to be accepted.  This means that if the private key for you CA gets out anyone can bypass security on your device.  You should only perform these steps on a device that does not have access to personal information!**

In order to allow apps from a secure host site to connect to AndroidServer on an Android device, you need to setup a self-signed cert to make your tablet based browser trust AndroidServer.  The process is as easy as uploading some files to your SD card and installing a root CA cert you create on Android.

AndroidServer looks for a cert (androidserver.p12) signed by Road Runner on the sdcard that will be used for incoming connections and a file called password.txt with the certificate password.  AndroidServer looks in sdcard/MessageServer for these files.  If this cert is not found then AndroidServer will set itself up for insecure sockets.  You will see WSS as the protocol, instead of WS, on the AndroidServer screen if SSL was properly setup.

You will generate and install a PEM file as the CA cert file on Android, and upload a second p12 cert file for AndroidServer to use.  Massive thanks to [Brad Tousenard](https://deliciousbrains.com/ssl-certificate-authority-for-local-https-development/) for his most excellent article on all this!

Here are the steps:

## Generating New Certs
If you would like to generate a set of certs yourself, or the original certs are lost or compromised these are the steps you should follow to generate a new Road Runner CA cert.  You will need to install openssl before proceeding.

1. Create a private key for the root CA cert
`openssl genrsa -des3 -out myca.key 2048`

2. Create a CA cert
`openssl req -x509 -new -nodes -key roadrunner.key -sha256 -days 36500 -out myca.pem`

3. Create a new private key for Android Server
`openssl genrsa -out androidserver.key 2048`

4. Create a CSR
`openssl req -new -key androidserver.key -out androidserver.csr`

5. Create an EXT file - modify the DNS entries for your purposes.  We're setting up for local host only here.

`authorityKeyIdentifier=keyid,issuer`
`basicConstraints=CA:FALSE`
`keyUsage = digitalSignature, nonRepudiation, keyEncipherment, dataEncipherment`
`subjectAltName = @alt_names`

`[alt_names]`
`DNS.1 = localhost:5679`
`DNS.2 = 127.0.0.1:5679`

6. Generate a My CA signed cert`
`openssl x509 -req -in androidserver.csr -CA myca.pem -CAkey roadrunner.key -CAcreateserial -out androidserver.crt -days 36500 -sha256 -extfile androidserver.ext`

7. Convert the cert to PKCS12
`openssl pkcs12 -export -in androidserver.crt -inkey androidserver.key -out androidserver.p12 -CAfile myca.pem -caname root`

8. Create and upload a a password.txt file so Android Server can access the cert.

## Install On Device
1. Upload password.txt, myca.pem and androidserver.p12 to your tablet at /sdcard/MessageServer/, via Android File Manager or ADB. Make sure you run Android server at least once to create the MessageServer directory.  Or create the MessageServer directory yourself.  Here are sample ADB commands
2. Install the myca.pem on Android's user keychain by opening the file manager, navigating to /sdcard/MessageServer and clicking on myca.pem.  This makes your CA a trusted CA and Chromium will be willing to establish a connection.

Here is a sample ADB command set for uploading the certs to your device:

`adb push androidserver.p12 /sdcard/MessageServer/`
`adb push myca.pem /sdcard/MessageServer/`
`adb push password.txt /sdcard/MessageServer/`
