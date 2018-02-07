The [VISEO Bot Maker](http://bot.viseo.io) is a NodeJS web server built on top of [IBM Node-RED](https://nodered.org) to build a conversation flow. Node-RED use nodes to communicate with 3rd Party APIs using standard protocole HTTPs, WSS, File System, ...

![Framework](https://github.com/NGRP/node-red-contrib-viseo/raw/master/doc/framework.png)

## Hardware

Average chatbots use about 500Mb of RAM and a single vCPU. Developpment server should target this configuration whereas production server should have at least 2 vCPU in order to handle other process and monitor the VM.

### Development

- Any computer (Linux, Mac, PC) running NodeJS 
- few hundred Mb of Memory 
- few Gb of disk.

A development environment like [Visual Studio Code](https://code.visualstudio.com/) and GIT should also be installed.

### Production VM

- OS: Any Linux (Ubuntu 14 or 16)
- Processor: 2 vCPU (1 for NodeJS, 1 for monitoring)
- Memory: 1.5Gb (the process use average 500Mb) 
- Disk: 10Gb

## Architecture

Messages from chatbot client (like Messenger, GoogleHome, Alexa, Website, ...) are sent to Bot Proxy (like MSBotFramework, DialogFlow, Amazon) then redirected to the VISEO Bot Builder. Proxies handle communication with multiple channels.

![Architecture](https://github.com/NGRP/node-red-contrib-viseo/raw/master/doc/architecture.png)

A single server with NGinx and Let's Encrypt can handle a chatbot on an HTTPs pipe. Otherwise a Failover can be setup to default on a backup server.

Firewalls can't filter IP address from Bot Framework but communication is also secured.

Database As A Service like [Azure CosmoDB](https://azure.microsoft.com/fr-fr/services/cosmos-db/) is a good option to handle scalability.

### Load Balancer

When a Message perform a prompt, a callback is stored **in memory** to jump to the next message later. So IP/Session affinity is required for an architecture with a LoadBalancer. On Azure you should use Traffic Manager and an Application Gateway.


## Scalability

In a Nutshell, Node-RED is an HTTP server (ExpressJS) used to handle data from IoT sensors. It is also distributed on Raspbian (for Raspberry Pi). It is designed to handle a lot of incoming message.

#### Gatling

Running Gatling with 500 users with an Azure Standard DS2 v2 (2 vcpus, 7 GB memory), on a Node-RED with a 5 questions Message flow will **handle 60req/s**

![Gatling](https://github.com/NGRP/node-red-contrib-viseo/raw/master/doc/500users_10252017.jpg)

![Keymetrics](https://github.com/NGRP/node-red-contrib-viseo/raw/master/doc/500users_memory_10252017.jpg)

- There is a 2000ms timeout (GoogleHome limitation)
- The server do not crash
- If the flow perform heavy action like HTTP request it will downgrade the results



## Versioning

There are several reasons why you would want to version your project.
It enables you to keep track of the history of your flow and nodes, it acts as a backup and it will facilitate publishing actions.

We currently use a Git server but you could use any other type of versioning system.

```
cd pathtomybot
git init
git remote add origin user@gitserver.com:yourrepository.git
```
The command line above assumes you have ssh access to the git server "gitserver.com" with the username "user" (On GitHub, it would be git@github.com:myaccount/myrepository.git).

You should set git to ignore automatically generated/downloaded files.
Create the .gitignore file and insert the following lines: 
```
node_modules
node-red/*

data/.*
data/*.db
data/*.log
```

We also recommend that you do not save changes to conf files that are environment specific:
```
git update-index --skip-worktree data/config.json data/node-red-config.js start.sh
```

Now you can add your files to your repository and push to the server.
```
git add .
git commit -m "Initial commit"
git push -u origin master
```

