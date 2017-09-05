## Installation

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
### The VISEO BOT framework
The [VISEO BOT framework](https://github.com/NGRP/viseo-bot-template) relies on Node-RED and supplies a series of modules for bot conversation design.
You can install it by typing the following commands: 

```
mkdir ~/[bot] && cd ~/[bot]
wget https://github.com/NGRP/node-red-viseo-bot/archive/master.zip framework.zip
unzip framework.zip
cd framework
npm install
```

### Your bot
We provide a [template](http://bot.viseo.io) to easily get started with a Chat bot project with our Framework. This folder will contain all the information specific to your bot, such as your conversation flows.

```
cd ..
wget https://github.com/NGRP/viseo-bot-template/archive/master.zip bot.zip
unzip bot.zip
```
Any additional node-red-contrib module you would want to install in your project should be in the `/node-red-contrib` folder

At this point, you might want to follow our recommandations and [[ version | Best-Practices#versioning ]] your project.

## Configuration

### Configure Node-RED
In our framework, the file `framework/conf/node-red-config.js` is a copy of Node-RED's `settings.js` to manage custom configuration.
We have modified it so that it would accept environmental variables and also so that it would load additional conf information in the `bot/conf/config.js`.

You **MUST** update [the password](http://nodered.org/docs/security) defined in this file.

First create a new password with the command lines:
```
npm install bcryptjs
node -e "console.log(require('bcryptjs').hashSync(process.argv[1], 8));" your-password-here
```
Copy the resulting hash.
Then edit your `config.js` file:
```
cd ~/[bot]/bot/conf/
vim config.js
```
Search for the following lines, change the username and paste the password:
```
adminAuth: {
    type: "credentials",
    users: [{
        username: "demo",
        password: "new password hash", 
        permissions: "*"
    }]
},
```
### Configure the Viseo Bot Framework
Some features of the framework rely on information stored in the config.json file.
The main piece of information you need to set is the domain on which the server runs.
```
vim config.json
```
Find and change the following line of json file:
```
"server" : {
    "host": "https://yourdomainhere"
}
```
## Running

The template contains 2 scripts which use PM2 to launch the bot: `start.sh` and `start.bat`

Edit the bot and set your own app name. If your server is hosting several ChatBot projects, then you must also change the port number and apply the same change in your nginx configuration if applicable.

````
cd ..
vim start.sh
````
Then run the script.
````
bash start.sh
````

Check that the app is launched:
```
pm2 list
```
If an error occurred, use the command line `pm2 log` for more information.



