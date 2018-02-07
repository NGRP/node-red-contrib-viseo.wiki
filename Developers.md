Best practices for developers using VISEO Bot Maker. 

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

## Getting Started

- [[My first node | My-first-node]]
