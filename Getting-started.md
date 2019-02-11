You can try VISEO Bot Maker on Windows with an [all-in-one zip release](https://github.com/NGRP/node-red-contrib-viseo/releases). Simply unzip the archive then click `start.bat`.The default flow use [SARAH](http://sarah.encausse.net) nodes [running Microsoft Speech Engine locally](https://github.com/NGRP/node-red-contrib-viseo/tree/master/node-red-contrib-sarah). 

But to go further with [Microsoft Bot Framework](https://dev.botframework.com/), Google Home, Alexa or WeChat the machine MUST expose online webhooks.

## Create a Virtual Machine

The VISEO Bot Maker has been tested with Ubuntu 14 on [Azure](https://portal.azure.com/), [AWS](https://aws.amazon.com/console/), and [Google](https://console.cloud.google.com/). See [FAQ for Detailed Configuration](https://github.com/NGRP/node-red-contrib-viseo/wiki/FAQ).

1. Create an Account. Cloud Services required a Credit Card but offer free small VM.
2. Create a Virtual Machine matching requirement
3. Setup Firewall (open port 80, 443 and 1880)
4. Connect throught SSH (use Putty on Windows)


## Install the Server

First you need to install all unix requirement in order to run NodeJS, PM2, NGinx, ...

### NodeJS

Use [NVM](https://github.com/creationix/nvm) to get a proper NodeJS installation:

```
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.32.0/install.sh | bash
nvm install 8
```
We recommend using NVM so that node is tied to your user privileges thus preventing any security issues resulting from the use of the root user (or sudo). 


### PM2
We also strongly recommend you install [PM2](https://github.com/Unitech/pm2) to manage your NodeJS processes. It will restart your processes if they crash.

```
npm install -g pm2
```

## Install the VISEO Bot Maker

The VISEO Bot Maker relies on :
A [set of Node-RED modules](https://github.com/NGRP/node-red-contrib-viseo) (this repo) already deployed on NPM and used by [a core project](https://github.com/NGRP/node-red-viseo-bot) and [a bot project](https://github.com/NGRP/viseo-bot-template)
 
You should have the following files:

```
mybot/
-- framework/
---- node_modules/ <== (installed by package.json)
-- bot/            <== (aka your bot)
---- data/         <== (all bot's data)
```


### The VISEO BOT Project

The [VISEO BOT Maker](https://github.com/NGRP/viseo-bot-template) relies on [Node-RED](https://nodered.org/) and supplies a series of modules for bot conversation design.
You can install it by typing the following commands: 

```
mkdir ~/mybot && cd ~/mybot
wget https://github.com/NGRP/node-red-viseo-bot/archive/master.zip
unzip master.zip
mv node-red-viseo-bot-master framework
cd framework
npm install
```

### Your BOT Project

We provide a [template](http://bot.viseo.io) to easily get started with a Chat bot project with our Framework. This folder will contain all the information specific to your bot : 
* `conf` : configuration files for Node-RED and the framework ( [[ see below | Getting-started#configuration ]] )
* `data` : all the data for your bot (conversation flows, local databases...etc)
* `node-red-contrib` : any additional node-red-contrib module you would want to install in your project
* `webapp` : content your app needs to serve, including medias

This template can be installed by using the following command lines
`````
cd ~/mybot
wget https://github.com/NGRP/viseo-bot-template/archive/master.zip
unzip master.zip
mv viseo-bot-template-master bot
`````

At this point, you might want to follow our recommandations and [[ version | Best-Practices#versioning ]] your project.

**Notes:** All framework modules are installed with NPM. Custom private modules should be deployed in the <code>node-red-contrib directory</code>. Update <code>nodesDir</code> property of Node-RED configuration to use absolute path to the node-red-contrib folder as a module repository.

## Configure the VISEO Bot Maker

In our framework, the file `framework/conf/node-red-config.js` is a copy of Node-RED's `settings.js` to manage custom configuration.
We have modified it so that it would accept environmental variables and also so that it would load additional conf information in the `bot/conf/config.js`.

### Set a Passsword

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


## Run the Node-RED Server

The template contains 2 scripts using PM2: `start.sh` and `start.bat`. You **MUST** call these script **FROM** bot directory `~/mybot/bot`

On Unix or Mac:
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


