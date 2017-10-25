Some Best Practices using VISEO Bot Maker. 


## Privacy

The European Regulation for the Protection of Personal Data (**GDPR**) was adopted on April 27, 2016 after 4 years of involved negotiations. Being a directly applicable regulation in each of the Member States (that is, not requiring a national law to implement), it should enable the harmonization of the statutes having to do with the protection of personal data within the European Union and bring the principles of protection into line with the realities of the digital era. It will go into effect on May 25, 2018.

See [this article about GDPR](https://blog.yeswehack.com/2017/03/15/european-regulation-for-the-protection-of-personal-data-and-data-security/)

### Database

NeDB Database file should be encrypted on the server to ensure security. Otherwise use trusted third party database like CosmoDB (Microsoft) or Firebase (Google).

### Files

Do not serve "secret" files _as is_ from `webapp/static/`. You should instead 
- generate tokenized filename and/or check if user is logged.
- or use cloud buckets like Amazon S3

## Scalability

In a Nutshell, Node-RED is an HTTP server (ExpressJS) developped by IBM and used to handle data from IoT sensors. It is also distributed on Raspbian (for Raspberry Pi) so it should correctly handle bot message as well.

### Gatling

Running Gatling with 500 users with an Azure Standard DS2 v2 (2 vcpus, 7 GB memory), on a Node-RED with a 5 questions Message flow will **handle 60req/s**

![Gatling](https://github.com/NGRP/node-red-contrib-viseo/raw/master/doc/500users_10252017.jpg)

![Keymetrics](https://github.com/NGRP/node-red-contrib-viseo/raw/master/doc/500users_memory_10252017.jpg)

- There is a 2000ms timeout (GoogleHome limitation)
- The server do not crash
- If the flow perform heavy action like HTTP request it will downgrade the results

### Load Balancer

When a Message perform a prompt, a callback is stored **in memory** to jump to the next message later. So IP/Session affinity is required for an architecture with a LoadBalancer.

On Azure you should use a:
- Azure Traffic Manager to handle FailOver
- Application Gateway to perform smart session affinity

You should also use Database As A Service like [Azure CosmoDB](https://azure.microsoft.com/fr-fr/services/cosmos-db/) to handle scalability.


## Node Development

### Naming and Scope

- All packages should be named `node-red-contrib-viseo-*` to scope and find libraries.
- Packages should define a big features (like a MongoDB Node) or set of REST Services (like Microsoft Cognitive Services) 

_The implementation between Microsoft Computer Vision and Microsoft LUIS is really close whereas Google Computer vision is far from Microsoft implementation. So `node-red-contrib-viseo-microsoft` and `node-red-contrib-viseo-google` is better than `node-red-contrib-viseo-computervision`_


### Input / Ouputs

Nodes properties should be dynamic and set/get the data from the flow. Node Helper library provides `setByString()` and `getByString()` function to work with deep data.

```
  let property = helper.getByString(data, 'path.to[3].property', 'default')
```

Node `Message` from `BotBuilder` package has improved features (see `marshall()`) :
- search/replace all `message {with.properties} text` using `helper.resolve()`
- translate all properties in curent bot language
- use Mustache `some {{{mustach code}}} here`

## Team Work

### Versioning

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




