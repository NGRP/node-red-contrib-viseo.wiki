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

### Your bot
We provide a [template](http://bot.viseo.io) to easily get started with a Chat bot project with our Framework.

```
wget https://github.com/NGRP/node-red-viseo-bot/archive/master.zip
unzip master.zip
mv node-red-viseo-bot-master {mybot}
```
At this point, you might want to follow our recommandations and [[ version | Best-Practices#versioning ]] your project.

### Node-RED

Install [Node-RED](https://nodered.org/docs/getting-started/installation)
You can find the [latest version here](https://github.com/node-red/node-red/releases/latest).

Download the source code:
```
cd {mybot}/node-red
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

The modules available in the framework are listed in the [template's](http://bot.viseo.io) `package.json` file.

Install those modules:
```
cd ../..
npm install
```

## Configuration

### Configure Node-RED
In our template, the file `/data/node-red-config.js` is a copy of Node-RED's `settings.js` to manage custom configuration.
It sets the following settings:
* All critical files are in the `/data` directory. 
* The flow and credentials are included in this directory
* Any additional node-red-contrib module you would want to install in your project should be in the `/node-red-contrib` folder


You **MUST** update [the password](http://nodered.org/docs/security) defined in this file.

First create a new password with the `node-red-admin` command line:
```
node -e "console.log(require('bcryptjs').hashSync(process.argv[1], 8));" your-password-here
```
Copy the resulting hash.
Then edit your `node-red-config.js` file:
```
cd data
vim node-red-config.js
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



