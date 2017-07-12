## Installation

### NodeJS

Use [NVM](https://github.com/creationix/nvm) to get a proper NodeJS installation:

```
wget -qO- https://raw.githubusercontent.com/creationix/nvm/v0.32.0/install.sh | bash
nvm install 6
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
sudo npm install -g node-red-admin
node-red-admin hash-pw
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

If you **don't** use nginx to serve your certification files and rely on Node-RED to do it, then you should also change the `https` setting in this file and uncomment the following lines:
```
    //https: {
    //    key: fs.readFileSync('privatekey.pem'),
    //    cert: fs.readFileSync('certificate.pem')
    //},
```


## Running

The template contains 2 scripts which use PM2 to launch the bot: `start.sh` and `start.bat`

Edit the bot and set your own app name. If your server is hosting several ChatBot projects, then you must also change the port number and apply the same change in your nginx configuration if applicable.

````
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


## Monitoring

Chatbots projects required lots of iterations to grow and provides a better business value. IT and Business monitoring are tools to provides insights to Application Management Team that will grow the bot.

The framework relies on online services that already provide metrics:
- Cloud IaaS (Azure, AWS, Google) 
- NLP services
- 3rd party APIs

[Keymetrics](https://keymetrics.io/) can be use to monitor the NodeJS process itself.

For business monitoring, the framework also provides nodes to log events to Facebook Analytics, Logstach, Azure App Insight, Simple Log File, etc ... that should be added to Node-RED flow.

### Keymetrics

[Keymetrics](https://keymetrics.io/) is built on top of PM2 an advanced process manager designed for Node.js applications. 
It provides a real-time dashboard to monitor ChatBot Server.

```
pm2 link [private_key] [public_key]
```


## NGINX (optional)

### Installation

Node-RED listens to port 1880 by default. If you need to, you can open ports 80 and 443 only and use nginx as a reverse proxy to Node-RED.

If you do so, then you can also use nginx to serve your SSL certificates for the https access instead of Node-RED.

On Ubuntu, you can easily install nginx with the following command lines:
```
sudo apt-get update
sudo apt-get install nginx
```

### Configuration

If you have installed nginx, it is now time to configure it.
```
sudo vim /etc/nginx/site-available/mydomain.com
```

Add the following lines to the file:
```
server {
    #only ports 80 and 443 are open
    listen 80;
    listen 443 ssl http2;

    #server name
    server_name mydomain.com;

    # serve SSL certificates
    ssl_certificate /pathtocertificates/fullchain.pem;
    ssl_certificate_key /pathtocertificates/privkey.pem;
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
    ssl_ciphers EECDH+AES128:RSA+AES128:EECDH+AES256:RSA+AES256:EECDH+3DES:RSA+3DES:!MD5;
    ssl_prefer_server_ciphers On;
    ssl_session_cache shared:SSL:128m;
    ssl_stapling on;
    ssl_stapling_verify on;

    resolver 8.8.8.8;

    location / {

        #redirect any request on http to https
        if ($scheme = http) {
            return 301 https://$server_name$request_uri;
        }

        #pass https requests to node-red
        proxy_pass http://localhost:1880;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_http_version 1.1;

        #ensures node-red's websockets will work
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }

}
````

Enable the configuration and restart nginx.
```
sudo ln -s /etc/nginx/site-available/mydomain.com /etc/nginx/site-enabled/
sudo service nginx restart
```



