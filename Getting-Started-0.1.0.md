***
* [[Installation| Getting-started-0.1.0#Installation]]
* [[Creating a project| Getting-started-0.1.0#Creating-a-project]]
***


# Installation
The framework can be installed on any Unix system or Windows. Note that you will need to expose online webhooks to connect to conversational platforms. If you don't have any and want to create a virtual machine, please follow the instructions on [this page](https://github.com/NGRP/node-red-contrib-viseo/wiki/Create-a-virtual-machine).

## Windows
TODO : installation with Docker.

## Unix system
### Requirements

* **[Node.js]** We recommend using [nvm](https://github.com/creationix/nvm) to get a proper Node.js installation, so that node is tied to your user privileges thus preventing any security issues resulting from the use of the root user (or sudo):
```bash
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.34.0/install.sh | bash
nvm install 8
```

* **[PM2]** We also strongly recommend you install [PM2](https://github.com/Unitech/pm2) to manage your Node.js processes. It will restart your processes if they crash.

```bash
npm install -g pm2
```

### Install the VISEO Bot Maker

<img src="https://github.com/NGRP/node-red-contrib-viseo/wiki/images/folder_view.png" alt="Folder view" align="right"/>

The VISEO Bot Maker relies on a [set of Node-RED modules](https://github.com/NGRP/node-red-contrib-viseo) (this repo) already deployed on NPM and used by [a core project](https://github.com/NGRP/node-red-viseo-bot) and [a bot project](https://github.com/NGRP/viseo-bot-template). 

At the end of the installation, you should have your folders organized according to the opposite tree structure.

<br/><br/>

```bash
# install the framework

mkdir ~/bots && cd ~/bots
wget https://github.com/NGRP/node-red-viseo-bot/archive/v0.1.0.zip
unzip v0.1.0.zip
mv node-red-viseo-bot-v0.1.0 framework
cd framework
npm install
```

The **framework** folder will contain : 

* [[images/folder.png|Folder]] `conf` : configuration files for Node-RED and the framework
* [[images/folder.png|Folder]] `node_modules` : all the installed nodes (`node-red-viseo-contrib` and packages)
* [[images/file.png|File]] `start.sh` or `start.bat` is used to launch any bot when configured
* [[images/file.png|File]] `package.json` contains all the targeted nodes
* ...

### Start the framework for the first time

You can run the framework without launching a bot, just to access the Node-RED UI.<br/>
Go to your main directory and start the service.
```bash
cd ~/bots
./framework/start.sh --env dev node-red
```

***

# Creating a project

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

## If installing from scratch



***

# Configuration

In our framework, the file `framework/conf/node-red-config.js` is a copy of Node-RED's `settings.js` to manage custom configuration.
We have modified it so that it would accept environmental variables and also so that it would load additional conf information in the `projects/bot/conf/config.js`.

## The project configuration

The `projects/bot/conf/config.js` contains environment-related configuration information. For each environment label, the object gives:
- The `admin.users` object, which is an array of users. Each user is an object such as:
```js
{
    username: "demo", 
    password: "password hash", 
    permissions: "*"
}
```
- The `server` object, which contains the following fields: 
```js
{
    host: "https://yourHostUrl", 
    verbose: false, 
    key: "your key"
}
```

### Password hash

Among other things, this file defines the credentials that will grant you access to the bot editing interface. You **MUST** update [the password](http://nodered.org/docs/security) defined in this file.

First create a new password with the command lines:
```
npm install bcryptjs
node -e "console.log(require('bcryptjs').hashSync(process.argv[1], 8));" your-password-here
```
Copy the resulting hash.
Then edit your `config.js` file:
```
cd ~/bots/projects/bot/conf/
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
### Environment

In this example, the configuration is set for the `config.dev`environment. You will need to define similar configurations for each environment you will need.

In the same file, you can also change the `server.host` value to match your bot url, and the `server.verbose` boolean to log messages in the console (default is `true`, but you may want to disable it in production).

```
config.dev = {
    "admin": { ... },
    "server": { 
        "host": "https://your.dev.bot/url/",
        "verbose": true
    }
};
config.prod = {
    "admin": { ... },
    "server": { 
        "host": "https://your.prod/bot/url/",
        "verbose": false
    }
};
```

