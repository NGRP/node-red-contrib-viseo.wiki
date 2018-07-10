Now that you've [[ installed your bot | Getting started ]], you might want to add a few features to your installation to ensure better security, better performance, and enhance the behaviors of your bot.

## SSL and Nginx

Both the Node-RED editor and your bot endpoint should be accessible via HTTPS only. SSL certification of your service is now basic requirement.

You can hand this responsability down to [Node-RED configuration](https://nodered.org/docs/configuration). But we recommend to use NGinx to
- manage HTTPs and WSs connections
- serve static files
- regenerate SSL certificates

### Install Nginx

On Ubuntu, you can easily install nginx with the following command lines:
```
sudo apt-get update
sudo apt-get install nginx
```

Create a dedicated configuration file 
```
sudo nano /etc/nginx/sites-available/mydomain.com
sudo ln -s /etc/nginx/sites-available/mydomain.com /etc/nginx/sites-enabled/
sudo service nginx restart
```

### Install Certbot

You can use [Cerbot](https://certbot.eff.org) to automatically generate your SSL certificates. The tutorial to do so is [here](https://certbot.eff.org/#ubuntutrusty-nginx).

```
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository ppa:certbot/certbot
sudo apt-get update
sudo apt-get install python-certbot-nginx 
```

In order to generate a certificate, Certbot must query your server on port 80 to validate you own it. 
Edit Nginx configuration to redirect the port `80` to `/var/www/html`
```
mkdir /var/www/html
sudo nano /etc/nginx/sites-available/mydomain.com
```

Write the following configuration 

```
server {
    listen 80;

    #server name or ip address
    server_name demo.mydomain.com;

    location '/.well-known/acme-challenge' {
        root /var/www/html;
    }
}
```
Then restart the service befire running certbot.

```
sudo service nginx restart
sudo certbot --nginx certonly
```

### Configure Nginx

Now the certificate is available, update the Nginx configuration. If you use the [viseo-bot-template](https://github.com/NGRP/viseo-bot-template/ you can directly link and update it's [Nginx configuration](https://github.com/NGRP/viseo-bot-template/blob/master/conf/nginx.conf).

```
sudo rm /etc/nginx/sites-available/mydomain.com
sudo ln -s ~/[bot]/bot/conf/nginx.conf /etc/nginx/sites-available/mydomain.com 
sudo nano ~/[bot]/bot/conf/nginx.conf
```
Then restart Nginx `sudo service nginx restart`.


### Issues

`Port already in use` indicate that an other server is running on the port 80.
- Try to stop apache2 `sudo services apache2 stop` then retry. 
- If it works uninstall Apache2 `sudo apt-get remove apache2*`

## Monitoring 

In order to improve your Chatbot's business value and reliability, you should monitor it over time. 

Here are some examples of aspects you would want to monitor:
- Business KPIs
- NLP reliability
- Servers statuses

Some metrics are available on online services such as:
- Cloud IaaS (Azure, AWS, Google) 
- NLP services
- [Keymetrics](#keymetrics)

For business monitoring, you can log and monitor your own metrics by integrating into your flow nodes provided by the Framework. They will log events into the following:
- Facebook Analytics
- Logstach
- Azure App Insight
- Local log File


### Keymetrics

[Keymetrics](https://keymetrics.io/) is an online monitoring system built on top of PM2, an advanced process manager designed for Node.js applications. 
It provides a real-time dashboard you can use to monitor your ChatBot Server.

Default metrics are CPU usage, Memory usage, git status, error count and http latency. You can add your own metrics through code (see [docs](http://docs.keymetrics.io/docs/pages/custom-metrics/)). 

To link your server to keymetrics, run:
```
pm2 link [private_key] [public_key]
```
## MongoDB
The VISEO Bot Maker provides connection to NoSQL ([NeDB](https://github.com/louischatriot/nedb), [MongoDB](https://www.mongodb.com/), [CosmosDB](https://azure.microsoft.com/fr-fr/services/cosmos-db/)).

If you choose MongoDB, we advise the following steps.

### Install MongoDB
The documentation to install Ubuntu is [here](https://docs.mongodb.com/manual/tutorial/install-mongodb-on-ubuntu/)

### Allow external connection if running MongoDb on a different server
By default, MongoDB can only be reached as localhost.

On the MongoDB server, edit /etc/mongod.conf
```
net: 
  port: 27017 
  bindIp: 127.0.0.1,[mongodb ip]
```
**mongodb ip** is the IP of the MongoDB server, not the IP of the servers which use MongoDB. 

### Create db users
In mongo shell, create your admin user as well as an applicative user with restricted access rights.

You can create your [mongo shell script](https://docs.mongodb.com/manual/tutorial/write-scripts-for-the-mongo-shell/) with the content below:
```
loginAdmin = "your-admin";
passwordAdmin = "admin-password";
loginUser = "your-application-user";
passwordUser = "user-password";

database="your-database";

db = connect("localhost:27017/admin");
if(db.system.users.find({user: loginAdmin}).count() === 0) {
	db.createUser(
		{
			user: loginAdmin,
			pwd: passwordAdmin,
			roles: [ "root" ]
		}
	);
}

db = db.getSiblingDB(database);

try {

	if(db.system.users.find({user: loginUser}).count() === 0) {
		db.createUser({
			user: loginUser,
			pwd: passwordUser,
			roles: [ { role: "readWrite", db: database } ]
		});
	} else {
		db.grantRolesToUser(loginUser, [{ role: "readWrite", db: database }]);
	}
} catch(err) {
	print(err);
}
```

If your MongoDB is on a distant server, you can run your script as such:
```
mongo [ip]:[port]/admin myscript.js
```
### Enable security
Once you have created your users you should enable security. 

It is highly recommended if you have allowed external connections.
On the MongoDB server, edit /etc/mongod.conf
```
security: 
  authorization: enabled 
```
### Create your collection indexes
To better your performances, create your [indexes](https://docs.mongodb.com/manual/indexes/)

In mongo shell it goes like this:
```
db.createCollection('collection');
db.collection.createIndex( { field: 1 }, { unique: false } );
```

## Docker

TBW.
