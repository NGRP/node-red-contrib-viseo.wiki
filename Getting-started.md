## Installation

### NodeJS

Use [NVM](https://github.com/creationix/nvm) to get a proper NodeJS installation:

```
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.32.0/install.sh | bash
nvm install 6
```
We recommend using NVM so that node is tied to your user privileges thus preventing any security issues resulting from the use of the root user (or sudo). 


### PM2
We also strongly recommend you install [PM2](https://github.com/Unitech/pm2) to manage your NodeJS processes.

```
npm install -g pm2
```

### Node-RED

Install [Node-RED](https://nodered.org/docs/getting-started/installation)
You could download the [latest build here](https://github.com/node-red/node-red/releases/latest).

```
wget https://github.com/node-red/node-red/releases/download/{version}/node-red-{version}.zip
unzip node-red-{version}.zip
mv node-red-{version} node-red
cd node-red ; npm install
```

### Modules

Each module can be installed using `npm` command. 

```
npm install node-red-contrib-viseo-{filename}
```

#### Templates

Use this [Project Template](http://bot.viseo.io) to get started with a ChatBot

```
git clone https://github.com/NGRP/node-red-viseo-bot.git directory
```

### Start Node-RED

Start [Node-RED](https://nodered.org/docs/getting-started/running) with a predefined configuration file

```
node node-red/red.js
```

The template store all critical files in `/data` directory. 
The file `data/node-red-config.js` is a copy of `settings.js` to manage custom configuration.

```
node node-red/red.js -s data/node-red-config.js
```

This command line is improved to be used with PM2 in `start.sh` and `start.bat`

You MUST update [the password](http://nodered.org/docs/security) defined in the configuration file. 

## Architecture

### Git architecture