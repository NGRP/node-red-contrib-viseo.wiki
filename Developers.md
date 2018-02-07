Best practices for developers using VISEO Bot Maker. 

## Developments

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

## Developing new Nodes

- [[My first node | My-first-node]]
