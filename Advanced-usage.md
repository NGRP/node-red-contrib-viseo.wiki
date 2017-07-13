Now that you've [[ installed your bot | Getting started ]], you might want to add a few features to your installation to ensure better security, better performance, and enhance the behaviors of your bot.

### HTTPS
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

