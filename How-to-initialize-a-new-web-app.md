# Overview
MsgTools not only generates Javascript for messages, it provides tools and utilities for building web apps that use generated messages.  This article outlines the basics of how to create a new web app.

# Introducing msgwebappinit
MsgTools 0.29.42 or higher provides a command line tool called _msgwebappinit_ that can be used to generate a boilerplate web app.  Just `pip install msgtools` and go!  You can get a full dump of all supported options by using the -h command line option.

At default options, _msgwebappinit_ takes the app name, the directory of your generated javascript messages, and an output directory.  The tool then inspects the message directory and uses Jinja2 with a default template to generate a boilerplate index.html and appname.js file.  Finally MsgTools' Javascript libraries are copied into the app directory.

# Customizing Your App
## Optimize Message Loading
The webapp script inspects the generated message library for all available message modules and includes them in your app.  This can lead to long app load times.  The first thing you should do is open myapp.js and trim the list of messages handed to 'loadMessages' down to just the messages you need.  The msgtools module will take care of messages requisite to msgtools functionality.  You do not need to specify these messages, but if you do the module is smart enough to avoid reloading the same message.

More specifically, headers.NetworkHeader is absolutely required and the msgtools module will always attempt to find and load NetworkHeader for you.  If headers.NetworkHeader cannot be found an error will be sent to the console and you will be unable to create a MessagingClient.  The msgtools module will also attempt to load: 'Network.Connect', Network.MaskedSubscription',             'Network.StartLog', 'Network.StopLog', 'Network.LogStatus', 'Network.QueryLog', 'Network.ClearLogs', 'Network.Note'.  If these messages are not found you will still be able to create a MessagingClient, however the client will not support logging, subscriptions, or connection identification.

## Adjust Connection Options
The boilerplate template provides a list of all available MessagingClient options.  Uncomment and change whatever options you like.

# Message Paths
Web apps generally like to have all dependent files relative to the root html file.  By default _msgwebappinit_ drops the output message directory in for the base message path on `msgtools.setMessageDir()`.  Unless you provide an absolute path on the command line for the message directory, this usually fails as your app will be created in a different directory according to the command line.  You can manually adjust the base message directory by editing appname.js.  You can also use the -w command line option to specify the target message directory to use in the generated appname.js file.  Which is handy for makefiles and such.

# Security
The msgtools module will inspect the page source (http vs https) and automatically enable ws or wss for Websocket connections. There are options to override this behavior.  If your web app is hosted from an https source, you MUST use secure Websockets.  If your target server does not present a browser recognized certificate (usually from a trusted CA) your connection will be refused.  You can temporarily override the browser by going to https://<serveraddr:<serverport> and accepting the certificate.  A better option is to add a trusted certificate to your target server.

# Customizing the Base App
If you are implementing a collection of messaging apps and find yourself making the same changes over and over, you can provide your own HTML and Javascript templates.  If you want to use the MsgTools templates as a starting place for your own, they are in msgtools/webapp.  The webapp app uses Jinja2.  You can use Jinja syntax and a command line option to provide whatever additional templating arguments you require for your custom templates.
