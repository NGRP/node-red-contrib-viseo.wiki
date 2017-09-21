The goal of this page is to guide you through the construction of a bot or Facebook.
Our framework offers the possibility to plug a multitude of channels. Amongst many solutions, we rely on the [ MS Bot Framework ](https://dev.botframework.com/) which handles up to 12 different channels including Facebook, Skype and Slack.

This Chapter assumes you already have installed the framework on a server. If you haven't, please follow our [[ installation process | Getting-started#user-content-installation ]].


## MS Bot Framework
To get started, you first need to create an account for the MS Bot Framework (or sign in with your existing account).

Then create a new bot.<br/>
When prompted, choose "Register an existing bot built with Bot Builder SDK".

![register existing bot](https://github.com/NGRP/node-red-contrib-viseo/blob/master/node-red-contrib-botbuilder/doc/Microsoft%20Bot%20Framework.png)

This MS Bot Framework app defines your bot. You can add as many channels as you want, MS Bot Framework will redirect all the messages to a unique messaging endpoint, to your bot server.

To define your "messaging endpoint", edit your app settings and enter for `messaging endpoint` 
```
https://[your server url]/api/v1/messages
```
The MS Bot Framework only accepts https URLs. If your server is not reachable by https yet, we advise you to follow the links below to enable https on your server.

<ul>
<li>[[ Advanced usage : HTTPS | Advanced-usage#https ]]</li>
<li>[[ FAQ : SSL certificates | FAQ#ssl-certificates ]]</li>
</ul> 

<br/>

Finally, you need to register your bot with Microsoft and generate an ***App Id*** and ***password***.<br/>
The MS Bot Framework won't store the password for you so you need to save those elsewhere.

## Your bot server
Now you must configure your server to receive messages.<br/>
In your server UI (https://[your server url]/), add the following nodes to your flow.<br/><br/>


![flow example](https://github.com/NGRP/node-red-contrib-viseo/blob/master/node-red-contrib-botbuilder/doc/flow_example.png)
<br/><br/>
or import the following json encoded text by choosing Menu > Import > Clipboard.

`````
[{"id": "61f5edf4.da6b4c", "type": "tab","label": "Flow 1"},{"id": "4d614ba5.4753cc","type": "bot","z": "61f5edf4.da6b4c","x": 200,"y": 100,"wires": [["c4b44d72.5df2e"]]},{"id": "c4b44d72.5df2e","type": "send-card","z": "61f5edf4.da6b4c","name": "","prompt": false,"promptText": "","speech": false,"speechText": "","delay": 0,"assert": "","sendType": "text","text": "Hello, I'm a bot !","random": false,"media": "","title": "","subtitle": "","attach": "","carousel": false,"buttons": [],"quicktext": "","quickreplies": [],"btnOutput": false,"quickOutput": false,"repeat": 0,"outputs": 1,"signintext": "","signintitle": "","signinurl": "","bt1action": "postBack","bt2action": "postBack","bt3action": "postBack","quickbt1action": "postBack","quickbt2action": "postBack","quickbt3action": "postBack","quickbt4action": "postBack","quickbt5action": "postBack","quickbt6action": "postBack","quickbt7action": "postBack","quickbt8action": "postBack","quickbt9action": "postBack","quickbt10action": "postBack","quickbt11action": "postBack","x": 580,"y": 100,"wires": [[]]}]
````` 

You now need to tell your bot which MS Bot Framework app it should respond to.<br/>
Double-click on the `Bot Server` node and enter the ***App Id*** and ***Password*** you previously saved from the MS Bot Framework.

Now your server is all set ! You can already test by going in your MS Bot Framework app and click on the "Test" button. This will open a webchat panel with which you can speak with your bot.

## Add channels
You can now add your channels in the "Channels" tab (Facebook Messenger for instance) and follow the procedure explained in the form.

### Other Channels
Google Home, Alexa and We Chat will soon be supported by the framework too.