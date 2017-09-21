The goal of this page is to guide you through the construction of a bot or Facebook.
Our framework offers the possibility to plug a multitude of channels. Amongst many solutions, we rely on the [ MS Bot Framework ](https://dev.botframework.com/) which handles up to 12 different channels including Facebook, Skype and Slack.

This Chapter assumes you already have installed the framework on a server. If you haven't, please follow our [[ installation process | Getting-started#user-content-installation ]].


## MS Bot Framework
To get started, you first need to create an account for the MS Bot Framework (or sign in with your existing account).

Then create a new bot.<br/>
When prompted, choose "Register an existing bot built with Bot Builder SDK".

![register existing bot](https://github.com/NGRP/node-red-contrib-viseo/blob/master/node-red-contrib-botbuilder/doc/Microsoft%20Bot%20Framework.png)

While editing your bot settings, you have to define your "messaging endpoint" which will be ```http://[your server url]/api/v1/messages```.

This app defines your bot. You can add as many channels as you want, MS Bot Framework will redirect all the messages to your messaging endpoint, to your bot server.

Finally, you need to register your bot with Microsoft and generate an ***App Id*** and ***password***.<br/>
The MS Bot Framework won't store the password for you so you need to save those elsewhere.

## Your bot server
Now we must configure our server to receive messages.<br/>
In your server UI (http://[your server url]/) 


## Add channels

### Basic testing

### Facebook

### Other Channels
