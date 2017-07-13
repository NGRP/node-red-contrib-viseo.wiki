Now that you've [[ installed your bot | Getting started ]], you might want to add a few features to your installation to ensure better security, better performance, and enhance the behaviors of your bot.

## HTTPS
Both the Node-RED editor and your bot endpoint should be accessible via HTTPS only. SSL certification of your service is now basic requirement.

You can hand this responsability down to Node-RED by editing the template's `data/node-red-config.js` file and uncommenting and changing the following lines:
```
    //https: {
    //    key: fs.readFileSync('privatekey.pem'),
    //    cert: fs.readFileSync('certificate.pem')
    //},
```
Note that if you do so, the nodejs user should have the permissions required to serve the certification files.

If he doesn't, we recommend you use [[ nginx | Advanced-usage#nginx-as-a-reverse-proxy ]] as a reverse proxy who would serve the files.


## NGINX as a reverse proxy

Node-RED listens to port 1880 by default. If you need to, you can open ports 80 and 443 only and use nginx as a reverse proxy to Node-RED.

If you do so, then you can also use nginx to serve your SSL certificates for the https access instead of Node-RED.


### Installation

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

