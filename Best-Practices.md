Some Best Practices using VISEO Bot Framework

# Using the Framework

## Nodes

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



## Scalability

TBW.

## Privacy

The European Regulation for the Protection of Personal Data (**GDPR**) was adopted on April 27, 2016 after 4 years of involved negotiations. Being a directly applicable regulation in each of the Member States (that is, not requiring a national law to implement), it should enable the harmonization of the statutes having to do with the protection of personal data within the European Union and bring the principles of protection into line with the realities of the digital era. It will go into effect on May 25, 2018.

See [this article about GDPR](https://blog.yeswehack.com/2017/03/15/european-regulation-for-the-protection-of-personal-data-and-data-security/)

### Database

NeDB Database file should be encrypted on the server to ensure security. Otherwise use trusted third party database like CosmoDB (Microsoft) or Firebase (Google).

### Files

Do not serve "secret" files _as is_ from `webapp/static/`. You should instead 
- generate tokenized filename and/or check if user is logged.
- or use cloud buckets like Amazon S3



<a name="building-a-chatbot"/> # Building a ChatBot 

## Server

In current version, only one BotBuilder server can be used for a given Node-RED instance.

## Messages

# Work processes
## Multi-user editing in Node-RED
## Versioning
## Multi-environment handling

