***

* [[Installation| Getting-started#Installation]]
* [[Configuration| Getting-started#Configuration]]
* [[Running| Getting-started#Running]]


***


# Installation
The framework can be installed on any Unix system or Windows. Note that you will need to expose online webhooks to connect to conversationnal platforms. If you don't have any and want to create a **virtual machine**, please follow the insctructions on [this page](https://github.com/NGRP/node-red-contrib-viseo/wiki/Create-a-virtual-machine). 

## Windows

You can try VISEO Bot Maker on Windows with an [all-in-one zip release](https://github.com/NGRP/node-red-contrib-viseo/releases). Simply unzip the archive then click `start.bat`.The default flow use [SARAH](http://sarah.encausse.net) nodes [running Microsoft Speech Engine locally](https://github.com/NGRP/node-red-contrib-viseo/tree/master/node-red-contrib-sarah). 

## Unix system
### Requierements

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

<img src="https://v1zo.viseo.io/static/dossiers.png" align="right"/>

The VISEO Bot Maker relies on :
A [set of Node-RED modules](https://github.com/NGRP/node-red-contrib-viseo) (this repo) already deployed on NPM and used by [a core project](https://github.com/NGRP/node-red-viseo-bot) and [a bot project](https://github.com/NGRP/viseo-bot-template). 

At the end of the installation, you should have your folders organized according to the above tree structure.

##
#### Framework


* The [VISEO BOT Maker](https://github.com/NGRP/viseo-bot-template) relies on [Node-RED](https://nodered.org/) and supplies a series of modules for bot conversation design.

```bash
# install the framework

mkdir ~/mybot && cd ~/mybot
wget https://github.com/NGRP/node-red-viseo-bot/archive/master.zip
unzip master.zip
mv node-red-viseo-bot-master framework
cd framework
npm install
```

The **framework** folder will contain : 

* ![Alt](https://v1zo.viseo.io/static/folder.png "Folder") `conf` : configuration files for Node-RED and the framework
* ![Alt](https://v1zo.viseo.io/static/folder.png "Folder") `node_modules` : all the installed nodes (`node-red-viseo-contrib` and packages)
* ![Alt](https://v1zo.viseo.io/static/file.png "File") `start.sh` or `start.bat` is used to launch any bot when configured
* ![Alt](https://v1zo.viseo.io/static/file.png "File") `package.json` contains all the targeted nodes
* ...

##
#### Sample project


* We provide a [template](http://bot.viseo.io) to easily get started with a project.

```bash
# install a project

cd ~/mybot
wget https://github.com/NGRP/viseo-bot-template/archive/master.zip
unzip master.zip
mv viseo-bot-template-master bot
```


The **bot** folder will contain all the information specific to your bot : 
* ![Alt](https://v1zo.viseo.io/static/folder.png "Folder") `conf` : configuration files for the project
* ![Alt](https://v1zo.viseo.io/static/folder.png "Folder") `data` : all the data for your bot (conversation flows, local databases, etc.)
* ![Alt](https://v1zo.viseo.io/static/folder.png "Folder") `node-red-contrib` : additional modules you would want to install in this project
* ![Alt](https://v1zo.viseo.io/static/folder.png "Folder") `webapp` : content your app needs to serve, including medias
* ![Alt](https://v1zo.viseo.io/static/file.png "File") `start.sh` or `start.bat` is used to launch the bot

##

At this point, you might want to follow our recommandations and [[ version | Best-Practices#versioning ]] your project.

**Notes:** All framework modules are installed with NPM. Custom private modules should be deployed in the <code>node-red-contrib directory</code>. Update <code>nodesDir</code> property of Node-RED configuration to use absolute path to the node-red-contrib folder as a module repository.

***

# Configuration

In our framework, the file `framework/conf/node-red-config.js` is a copy of Node-RED's `settings.js` to manage custom configuration.
We have modified it so that it would accept environmental variables and also so that it would load additional conf information in the `bot/conf/config.js`.

## The project configuration

The `bot/conf/config.js` contains environment-related configuration information. For each environment label, the object gives:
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
cd ~/mybot/bot/conf/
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

## The framework configuration


The `framework/conf/node-red-config.js` contains a lot of information, such as:

```js
{
    uiPort: // the webserver TCP port 
    functionGlobalContext : { ... } // the available packages in the flow (context)
    httpAdminRoot: // the default path to access the Node-RED UI
    ...
}
```


# Running
## Windows

Launch the `start.bat` file from the `~/mybot/bot` directory.

## Unix systems

The template contains 2 scripts using PM2: `start.sh` and `start.bat`. You **MUST** call these script **FROM** bot directory `~/mybot/bot`.

```
cd ~/mybot/bot
../framework/start.sh -p 1880 --env dev --credential-secret MySecret MyFirstBot
```

Usage:
````
cd ~/mybot/bot
bash ../framework/start.sh [ -p port ] [ --url http://url ] [ --docker ] --env [ dev|prod ] [ --credential-secret passphrase ] Appname
````

The parameters for these scripts are as follows:
* `p` is the port on which Node-RED will run (1880 by default)
* `url` is the server url if you wish to override the one you defined in `conf/config.js`
* `docker` specifies if you are running the service from a docker container (the script then uses pm2-docker)
* `env` is the environment in which the service will run. Note that this value must match the keys in your conf/config.js file
* `credential-secret` is the secret passphrase you want to use to encrypt the credentials in your flows.


Check that the app is launched:
```
pm2 list
```

If an error occurred, use the command line `pm2 log` for more information.
Otherwise the server should be available at `http://ip-address:1880` (Remember to open the 1880 on you VM to access the webpage)


## SSL and Reverse Proxy

The SSL protocol is required:
- to secrure the access to the Node-RED editor
- to communicate with third party server like MS Bot Framework, Google Home, Alexa, etc ...

A Reverse proxy is required:
- to generate a (free) SSL Certificate with Let's Encrypt 
- to provide a secure stream over HTTPs and WSs
- to serve static files

Go to [[Advanced Settings|Advanced-Usages]] to setup SSL and NGinx
