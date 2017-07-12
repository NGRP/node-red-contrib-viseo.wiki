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

### NGINX
Node-RED listens to a specific port, so we use [nginx](https://nginx.org/en/) as a reverse proxy to Node-RED as well as to serve our SSL certificates for the https access.

```
sudo apt-get update
sudo apt-get install nginx
```
### Your bot
We provide a [template](http://bot.viseo.io) to easily get started with a Chat bot project with our Framework.

```
wget https://github.com/NGRP/node-red-viseo-bot/archive/master.zip
unzip master.zip
mv master {mybot}
```

### Node-RED

Install [Node-RED](https://nodered.org/docs/getting-started/installation)
You can find the [latest version here](https://github.com/node-red/node-red/releases/latest).

Download the source code:
```
cd mybot/node-red
wget https://github.com/node-red/node-red/releases/download/{version}/node-red-{version}.zip
unzip node-red-{version}.zip
ln -s node-red-{version} node-red-current
```

Install Node-RED:
```
cd node-red-current
npm install
```

### The framework

The list of modules available in the framework are listed in the [template's](http://bot.viseo.io) `package.json`.

Install those modules:
```
cd ../..
npm install
```

## Configuration of the bot

### Configure Node-RED
The file `data/node-red-config.js` is a copy of `settings.js` to manage custom configuration.

The template store all critical files in `/data` directory. 

You MUST update [the password](http://nodered.org/docs/security) defined in the configuration file. 

### Configure NGINX

## Running the bot
This command line is improved to be used with PM2 in `start.sh` and `start.bat`
