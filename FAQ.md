## Required Configuration

### Development

- Any computer (Linux, Mac, PC) running NodeJS 
- few hundred Mb of Memory 
- few Gb of disk.

A development environment like [Visual Studio Code](https://code.visualstudio.com/) and GIT should also be installed.

### Production VM
- OS: Any Linux (Ubuntu 14)
- Processor: 2 core (1 for NodeJS, 1 for monitoring)
- Memory: 1.5Gb (the process use average 500Mb) 
- Disk: 10Gb

### Domaine and Certificate

Each VM Must have a subdomain name bind to it's IP Address in order to
- generate an SSL Certificate with Let's Encrypt
- bind the external port to internal server with NGinx


## Installation access
To install the framework in a preproduction/production environment you need SSH access to that environment.
Any person who wishes to install the framework needs to provide his ssh public key to get that access.
This [tutorial](https://help.ubuntu.com/community/SSH/OpenSSH/Keys ) describes steps to generate and install SSH keys. 

Windows users need to use Puttygen to generate their key pairs.

## SSL Certificates
You can use [Cerbot](https://certbot.eff.org) to automatically generate your SSL certificates. The tutorial to do so is [here](https://certbot.eff.org/#ubuntutrusty-nginx).

In a Nutshell:
- Bind your IP Address to a domain name
- Open port 80 and 443 on your VM
- Create path to `/var/www/html`
- [[ Install NGINX | Advanced-usage#nginx-as-a-reverse-proxy ]]
- Run CertBot and [[ Setup NGINX | Advanced-usage#nginx-as-a-reverse-proxy ]] for your bot

We advise you to choose the `certonly` option at launch and manually add the following lines to your nginx `server` configuration:
````
server {
    #only ports 80
    listen 80;

    #server name
    server_name demo.my.server;

    location '/.well-known/acme-challenge' {
        root /var/www/html;
    }
}
````

