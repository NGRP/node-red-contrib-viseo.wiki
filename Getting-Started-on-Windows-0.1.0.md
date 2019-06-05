***
* [[Installation| Getting-started-0.1.0#Installation]]
* [[Creating a project| Getting-started-0.1.0#Creating-a-project]]
* [[Configuration| Getting-started-0.1.0#Configuration]]
* [[Starting the service| Getting-started-0.1.0#Starting-the-service]]
***

# Installation

The framework can be installed on Windows, but it has been designed for Unix Systems. For this reason, some functions may not be available as, for example, to connect to certain conversational platforms. 


## Requirements

Make sure you have [7-zip](https://www.7-zip.org/) or equivalent installed.
We recommend downloading the Windows Binary (.zip) of these programs:

* **[node.js]** Download [from here](https://nodejs.org/en/download/).

* **[git]** Download [from here](https://git-scm.com/download/win).

* **[wget]** Download from SourceForge, for example [this](http://downloads.sourceforge.net/gnuwin32/wget-1.11.4-1-bin.zip).

If you plan to create a chatbot with Microsoft BotBuilder, we recommend to install the bot emulator (use it with ngrok) in order to test your bot locally:

* **[bot emulator]** You can [follow these instructions](https://docs.microsoft.com/fr-fr/azure/bot-service/bot-service-debug-emulator?view=azure-bot-service-4.0).


## Install the VISEO Bot Maker

The VISEO Bot Maker relies on a [set of Node-RED modules](https://github.com/NGRP/node-red-contrib-viseo) (this repo) already deployed on NPM and used by [a core project](https://github.com/NGRP/node-red-viseo-bot) and [a bot project](https://github.com/NGRP/viseo-bot-template). 

1. Start creating a folder for the Framework named `VBM`
2. Add a `bin` folder inside.
3. Unzip and rename the programs you've downloaded (`nodejs`, `git` and `wget`) in the `bin` folder.

<img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/installation-windows-0.gif?raw=true" alt="VISEO Bot Maker installation" align="right">

4. Download the [core project](https://github.com/NGRP/node-red-viseo-bot). Unzip it in `VBM`, and rename it `framework`.
5. Create a `projects` folder in `VBM`.
6. Download the [bot project](https://github.com/NGRP/viseo-bot-template).  Unzip it in the `projects` folder, and rename it `bot-example`.

At the end of the 4th step, you should have your folders organized according to opposite tree structure.


<br/><br/>

```bash
# install the framework

mkdir ~/bots && cd ~/bots
git clone https://github.com/NGRP/node-red-viseo-bot.git framework
cd framework
git checkout v0.1.0
npm install
```

The **framework** folder will contain : 

* [[images/folder.png|Folder]] `conf` : configuration files for Node-RED and the framework
* [[images/folder.png|Folder]] `node_modules` : all the installed nodes (`node-red-viseo-contrib` and packages)
* [[images/file.png|File]] `start.sh` or `start.bat` is used to launch any bot when configured
* [[images/file.png|File]] `package.json` contains all the targeted nodes
* ...

***

# Creating a project

Your projects are located in your ```~/bots/projects``` folder.<br/>
[[images/folder_view_projects.png|view projects]]

There are two possible ways to install your project : either with the [[web interface|Getting-Started-0.1.0#From-the-UI ]], or directly by [[git|Getting-Started-0.1.0#Using-Git-manually ]].

## From the UI 

You need to [[start your service|Getting-Started-0.1.0#Start-the-service]] to access the UI.

Go on ```http://localhost:1880``` and use ```demo```/```loremipsum``` as login information.

Because you haven't created your project yet, the UI prompts you to do so.

[[images/Node-RED-UI-noproject.png|No project]]

### Create whole new project

Follow the creation process and fill the information below:
* ```GIT username```
* ```GIT email address```
* ```Project name```
* ```Project description``` (optional)
* Leave ```Flow file``` "as is"
* Enable encryption (recommended) : ```yes```
* ```Custom key```

### Clone from existing repository

Go on ```http://localhost:1880``` and use ```demo```/```loremipsum``` as login information.<br/>
The UI prompts you to create your project

Follow the clone repository process and fill the information below:
* ```GIT username```
* ```GIT email address```
* ```GIT repo url```: the project name will be filled automatically
* ```credentials encryption key```

## Using Git manually
This option is only possible for a project versioned with git.

You just need to put your source code in the [[images/folder.png|Folder]]projects folder.

So go to this folder and clone your project
```bash
cd ~/bots/projects
git clone ssh://gitsshurl
```

If your project uses a credential secret key, you then need to specify it in the [[images/file.png|File]]~/bots/.config.json file. Search for the following lines:
```js
{
   "projects": {
      "projects": {
         "mybot": {
            "credentialSecret": "[your secret here]"
         }
      }
   }
// ... other node-red specific information
 }
```
Please note that the key "mybot" should be the same as your bot folder name.

## If migrating from an older version of the VISEO Bot Maker
In your current bot project, edit the [[images/file.png|file]]```data/package.json``` file and add the following lines:
```
{
    ...
    "node-red": {
        "settings": {
            "flowFile": "data/flows.json",
            "credentialsFile": "data/flows_cred_<env>.json"
        }
    }
}
``` 
These lines will ensure that Node-RED will be able to find your flow files and credentials.

Then you can follow the [[Clone from repository|Getting-Started-0.1.0#Clone-from-existing-repository]] steps


***

# Configuration

In our framework, the file `framework/conf/node-red-config.js` is a copy of Node-RED's `settings.js` to manage custom configuration.

We have modified it so that it would accept environmental variables and also so that it would load additional conf information in each project's [[images/file.png|File]]`conf/config.js` file.

## The project configuration

Each project has a [[images/file.png|File]]`conf/config.js` file which contains environment-related configuration information. 

### Content
#### Authorized Users
Among other things, this file defines the credentials that will grant you access to the bot editing interface.
The `admin.users` array contains for each user object:
```js
{
    username: "demo", 
    password: "password hash", 
    permissions: "*"
}
```
#### Server configuration
The `server` object contains the following fields: 
```js
{
    host: "https://yourHostUrl", 
    verbose: false,
    key: "VISEObotMakerKey"
}
```

### Hash your passwords

You **MUST** update [the password](http://nodered.org/docs/security) defined in [[images/file.png|File]]`conf/config.js`.

First create a new password with the command lines:
```
cd ~/bots/framework
npm install bcryptjs
node -e "console.log(require('bcryptjs').hashSync(process.argv[1], 8));" your-password-here
```
Copy the resulting hash.
Then edit your `config.js` file:
```
cd ~/bots/projects/mybot/conf/
vim config.js
```
Search for the following lines, change the username and paste the password:
```

"admin": {
    users: [{
        username: "demo",
        password: "new password hash", 
        permissions: "*"
    }]
}
```
### Get a VISEO Bot Maker Key

Using the framework requires a valid key, which you can get for free [here](https://key.bot.viseo.io/). The aim for us is to be able to know which versions of the framework are installed, and which packages are most used in order to better prioritize our maintenance efforts.

The usage of this key is not mandatory, you can run the service without having it but we would appreciate that you use it to help us improve our project.

The key is actually used by our most relevant nodes only (servers/connectors, messages, NLP, computer vision, etc.).
Data is collected when the `input` event is triggered. Each day, the following object is sent to our servers:

```javascript
{
   "info": {
       "start": /* timestamp: first collected data */,
       "end":   /* timestamp: last collected data */,
       "key":   /* VISEO Bot KEY */
   },
   "data": [{
       "type":  /* node type */,
       "start": /* timestamp: first collected data for this node type */,
       "end":   /* timestamp: last collected data for this node type */,
       "nodes": /* number of nodes for this type */,
       "calls": /* number of calls */
   }, ...]
}
```
### Define each of your environments

In the empty provided project, the configuration is set for the `config.dev`environment. You will need to define similar configurations for each environment you will need.

In the same file, you can also change the `server.host` value to match your bot url, and the `server.verbose` boolean to log messages in the console (default is `true`, but you may want to disable it in production).

```
config.dev = {
    "admin": { ... },
    "server": { 
        "host": "https://your.dev.bot/url/",
        "verbose": true,
        "key": "devKey"
    }
};
config.prod = {
    "admin": { ... },
    "server": { 
        "host": "https://your.prod/bot/url/",
        "verbose": false,
        "key": "prodKey"
    }
};
```

# Start the service

In your root folder, launch the process:
```bash
cd ~/bots
./framework/start.sh --bot mybot --env dev MyBotApp
```

You will get the output:

[[images/pm2-list.png|| process list]]

The complete command line is:
```bash
bash start.sh [ -p port ] [ --url http://url ] [ --docker ] --bot [ botfoldername ] --env [ dev|quali|prod ] [ --log-path pathtologs ] [ --credential-secret passphrase ] [ --no-credential-split ] [--node-red-route aRoute ] app
```
The expected arguments are:
* port: the local port on which the service will run, default ```1880```
* url: the server url to access your service, default in [[bot/conf/config.js|Getting-Started-0.1.0#Server configuration]]
* docker: if the process is running inside a docker container, default ```false```
* bot: the name of your bot folder
* env: your environment, will be used to select your credentials file
* log path: location of pm2 logs
* node red route: the route on which the UI will be available, default ```/```
* credential secret: your secret for credential encryption (used when the Node-RED projects feature is disabled)
* no credential split : prevent the separation of credential files according to NODE_ENV