## Basics

### Node-RED documentation

> [Nodes] consist of a pair of files; a JavaScript file that defines what the node does, and an html file that defines the node’s properties, edit dialog and help text.

→ Read [Node-RED documentation](https://nodered.org/docs/creating-nodes/) to learn how to create nodes.   
This Wiki does not give you the basics.

### Nodes location

Your own nodes must be located in the "**node-red-contrib**" folder of your bot. 
Each node should be accompanied by a **package.json** file in order to be loaded in your Node-RED environment.

## QRCode node example

The QRCode node is available [here](https://github.com/NGRP/node-red-contrib-viseo/tree/master/node-red-contrib-qrcode).

### The HTML file

→ Learn the [basics](https://nodered.org/docs/creating-nodes/node-html) first.  
The HTML file consists of 3 main parts: the node's properties, the node's display and the node's informations.

**1. The node's properties :**

```
<script type="text/javascript">
    RED.nodes.registerType('qrDecode', {
        category: 'VISEO_HELPER',
        color: '#3FADB5',
        defaults: {
            name:     { value: undefined },
            input:    { value: undefined },
            output:   { value: undefined },
            pptTypeIn:  { value:"msg"  },
            pptTypeOut: { value:"msg"  },
        },
        inputs: 1,
        outputs: 1,
        icon: 'qr-code.svg',
        align: 'left',
        paletteLabel: 'QRDecode',
        label: function () { return this.name || 'QRDecode' },
        oneditprepare: function() {
            $("#node-input-input") .typedInput({ default: this.pptTypeIn  || 'msg', types:['msg']});
            $("#node-input-output").typedInput({ default: this.pptTypeout || 'msg', types:['msg']});
        }
    });
</script>
```

The _RED.nodes.registerType_ function required the node's type and its definition: 
* _category_, _color_, _icon_, _align_ and _paletteLabel_ refer to the node's display on the Node-RED palette.
* _defaults_ refers to the node editable properties. They are often needed by the JS file.
* _inputs_ and _outputs_ are set at 1 here; we don't need several outputs.
* _oneditprepare_ function is called when the edit dialog is being built. Here, it is used to set the editable input types. 

**2. The node's display :**

```
<script type="text/x-red" data-template-name="qrDecode">
    <div class="form-row">
        <label for="node-input-name"><i class="icon-tag"></i> Name</label>
        <input type="text" id="node-input-name" placeholder="QRDecode">
    </div>
    <div class="form-row">
        <label for="node-input-input"><i class="icon-tag"></i> Input</label>
        <input type="text" id="node-input-input" style="width: 70%" placeholder="prompt.attachments[0].contentUrl"/>  
    </div>
    <div class="form-row">
        <label for="node-input-output"><i class="icon-tag"></i> Output</label>
        <input type="text" id="node-input-output" style="width: 70%" placeholder="payload"/>  
    </div>
</script>
```

Each editable input is linked to a HTML element, except the types here (pptTypeIn and pptTypeOut).   
If the input's name is "myowninput" in the _defaults_ section, the id of the input section should be "node-input-myowninput". Otherwise, the input will not be registered.  
The `<i class="icon-tag">` refers to the icon displayed next to the label.

**3. The node's informations :**

```
<script type="text/x-red" data-help-name="qrDecode">
</script>
```

Here, there isn't any help text to be displayed on Node-RED.   

### The JS file

→ Learn the [basics](https://nodered.org/docs/creating-nodes/node-js) first.  
The JS file consists of a main function, _module.exports_, and the node's behavior functions.

```
module.exports = function(RED) {
  const register = function(config) {
    RED.nodes.createNode(this, config);
    let node = this;
    
    start(RED, node, config);
    this.on('input', (data)  => { input(node, data, config) });
    this.on('close', (done)  => { stop(done) });
  }
  RED.nodes.registerType("qrDecode", register, {});
}
```

The first thing to do in the JS file is to create the node with the _RED.nodes.createNode_ function. This is usually done in the _register_ function.  
All the editable inputs defined in the HTML file can be found in the config object.  

Here, we defined two main methods in our code, _input_ and _stop_.

```
const stop  = (done) => { done(); }
const start = (RED, node, config) => { }
const input = (node, data, config) => {

  let value = helper.getByString(data, config.input || 'prompt.attachments[0].contentUrl');

  // 3. End the node
  let done  = (err, json) => {
    if (err) return node.warn('Decode Error: '+err);
    helper.setByString(data, config.output || 'payload', json);
    node.send(data);
  }

  // 1. Buffer decode it
  if (value instanceof Buffer){
    return decodeBuffer(value, done);
  }

  // 2. URL download Image
  if (typeof value === 'string' && value.indexOf('http') === 0){
    request({ url: value, method: 'GET', encoding : null }, (err, res) => {
        if (err) { return node.warn('HTTP Error: ' + err); }
        decodeBuffer(res.body, done);
    });
  }
}
```

The _input_ method uses the editable inputs (config.input and config.output) and decribes the node's behavior.

```
const decodeBuffer = (buffer, callback) => {

  // 1. Decode image
  jimp.read(buffer, (err, image) => {
    if (err){ return callback(err); }
    
    // 2. Decode QRCode
    let data = jsQr.decodeQRFromImage(image.bitmap.data, image.bitmap.width, image.bitmap.height);

    // 3. Check is JSON
    try { 
      let json = JSON.parse(data); 
      return callback(undefined, json);
    } catch (ex) { /* exception */ }

    // 4. Is string
    if (data.indexOf('http') !== 0) {
      return callback(undefined, { 'text' : data });
    }
    
    // 5. Parse URL parameters
    let qs  = data.indexOf('?')
    if (qs  < 0) return callback(undefined, { url : data });

        qs  = queryString.parse(data.substring(qs+1))
    qs.url  = data
    return callback(undefined, qs);
  });
}
```

In this node, we only have 1 output. A call to _node.send(data)_ sends the message to the output. A call to _node.error(err)_ sends an error to Node-RED and stops the flow, while a call to _node.warn(err)_ will not stop the flow.

### The JSON file

```
{
    "name"          : "node-red-contrib-viseo-qrcode",
    "version"       : "0.0.4",
    "description"   : "Decodes a given QrCode",
    "dependencies"  : {
        "jsqr": "^0.2.2",
        "jimp": "^0.2.27",
        "request": "^2.81.0",
        "query-string": "^5.0.0",
        "node-red-viseo-helper" : "*"
    },
    "repository" : {
        "type":"git",
        "url":""
    },
    "license": "Apache-2.0",
    "keywords": [ "node-red" ],
    "node-red" : {
        "nodes": {
            "qrcode": "node-qrcode.js"
        }
    }
}
```

If we had several nodes in our folder, we should add them to the 'nodes' section.

