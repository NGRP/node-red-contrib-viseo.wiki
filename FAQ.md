## Required Configuration



### Domaine and Certificate

Each VM Must have a subdomain name bind to it's IP Address in order to
- generate an SSL Certificate with Let's Encrypt
- bind the external port to internal server with NGinx


## Installation access
To install the framework in a preproduction/production environment you need SSH access to that environment.
Any person who wishes to install the framework needs to provide his ssh public key to get that access.
This [tutorial](https://help.ubuntu.com/community/SSH/OpenSSH/Keys ) describes steps to generate and install SSH keys. 

Windows users need to use Puttygen to generate their key pairs.

