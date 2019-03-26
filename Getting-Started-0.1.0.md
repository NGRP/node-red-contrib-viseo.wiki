***
* [[Installation| Getting-started-0.1.0#Installation]]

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
<img src="https://v1zo.viseo.io/static/dossiers.png" align="right"/>

The VISEO Bot Maker relies on :
A [set of Node-RED modules](https://github.com/NGRP/node-red-contrib-viseo) (this repo) already deployed on NPM and used by [a core project](https://github.com/NGRP/node-red-viseo-bot) and [a bot project](https://github.com/NGRP/viseo-bot-template). 

At the end of the installation, you should have your folders organized according to the above tree structure.

#### if migrating from an older version of the VISEO Bot Maker

#### if installing from scratch

