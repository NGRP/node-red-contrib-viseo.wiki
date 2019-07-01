***

* [[The VBM features|Interface-and-nodes#Discover-VISEO-Bot-Maker]]
* [[Available nodes|Interface-and-nodes#Available-nodes]]

***


# The VBM features

# Available channels

| Default | Node information            | Related package           |
| :-----: | :-------------------------- |:--------------------------|
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/alexa.png" width="16" /> **Amazon Alexa** | `node-red-contrib-viseo-amazon` | 
|   ✔️   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/azure.png" width="16" /> **Microsoft Botbuilder** | `node-red-contrib-viseo-botbuilder` | 
|   ✔️   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/socketio.png" width="16" /> **Socket.io** | `node-red-contrib-viseo-bot-socketio` | 
|   ✔️   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/dialogflow.png" width="16" /> **Google Assistant / Dialogflow** | `node-red-contrib-viseo-dialogflow` | 
|   ✔️   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/facebook.png" width="16" /> **Facebook Messenger**  | `node-red-contrib-viseo-facebook` | 
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/iadvize.png" width="16" /> **iAdvize**  | `node-red-contrib-viseo-iadvize` | 
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/sarah.png" width="16" /> **SARAH home automation**  | `node-red-contrib-viseo-sarah` | 
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/wechat.png" width="16" /> **WeChat**  | `node-red-contrib-viseo-wechat` | 
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/zendesk.png" width="16" /> **ZenDesk**  | `node-red-contrib-viseo-zendesk` | 

You can use the **Bot wrapper** (node-red-contrib-viseo-bot-wrapper) in order to simulate or test another channel connection.

# Available packages

The template for the package names is always `node-red-contrib-viseo-[name]`

| Default | Package name | Node | Type or category |
| :-----: | :------ | :--- | :--------------- |
|   ➖   | `...-amazon` | **Amazon Alexa** | 📻 channels |
|   ➖   | `...-aws` | **AWS Rekognition** (vision) <br>  **AWS Lex** (NLP) | 🖼️ image <br> 💬 language |
|   ➖   | `...-bear` | **Bear2b** | 🖼️ image |
|   ➖   | `...-blink` | **Blink** | 🖼️ image |
|   ✔️   | `...-botbuilder` | **Microsoft Botbuilder** | 📻 channels |
|   ✔️   | `...-bot-message` | **Message** <br> **Repeat last message** <br> **Profile** <br> **Event**<br> **Continue** <br> **Transaction** <br> **Custom message** | ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory |
|   ✔️   | `...-bot-soketio` | **Bot Socket.io** | 📻 channels |
|   ➖   | `...-bot-wrapper` | **Bot Wrapper** | 📻 channels |
|   ➖   | `...-chatbase` | to **Chatbase** | 📊 logs |
|   ✔️   | `...-credentials` | **Credentials** | 🛠️ tools |
|   ✔️   | `...-dialogflow` | **Google Dialogflow** <br> **Dialogflow handoff** <br> **Dialogflow** (NLP) | 📻 channels <br> 🖐️ channels helpers <br> 💬 language |
|   ➖   | `...-ethjs` | **Transaction** <br> **Account** | 🃏 miscellaneous <br> 🃏 miscellaneous |
|   ✔️   | `...-facebook` | **Messenger** <br> **Messenger handover** <br> **Messenger takeover** <br> **Messenger profile** <br> **Messenger settings** <br> to **Facebook Analytics** | 📻 channels <br> 🖐️ channels helpers <br> 🖐️ channels helpers <br> 🖐️ channels helpers <br> 🖐️ channels helpers <br> 📊 logs |
|   ➖   | `...-ffmpeg` | **FMPEG** command | 🖼️ image |
|   ✔️   | `...-file` | **XLSX file** <br> **Get lines** <br> **Log line** | 💾 data <br> 💾 data <br> 📊 logs |
|   ➖   | `...-google-actions` | **Google Action** | 🃏 miscellaneous |
|   ➖   | `...-google-maps` | **Google Maps** | 🃏 miscellaneous |
|   ➖   | `...-google-speech` | **Google Speech** | 🔉 audio |
|   ✔️   | `...-google-spreadsheet` | **Google Spreadsheet** | 💾 data |
|   ➖   | `...-google-youtube` | **Youtube search** <br> **Youtube playlist** | 🃏 miscellaneous <br> 🃏 miscellaneous |
|   ✔️   | `...-help` | **HTML comment** <br> **Nodes** <br> **Diff3** | 🛠️ tools <br> 🛠️ tools <br> 🛠️ tools |
|   ➖   | `...-iadvize` | **iAdvize** | 📻 channels |
|   ➖   | `...-inbenta` | **Inbenta** (NLP) | 💬 language |
|   ➖   | `...-jimp` | **Jimp** | 🖼️ image |
|   ➖   | `...-log` | to **File** <br> to **Microsoft Azure** | 📊 logs |
|   ✔️   | `...-loop` | **Loop** | 🛠️ tools |
|   ➖   | `...-ms-decision` | **Microsoft Content Moderator** | 💬 language |
|   ➖   | `...-ms-graph` | **Microsoft Excel** <br> **Microsoft Graph** | 💾 data <br> 🃏 miscellaneous |
|   ➖   | `...-ms-language` | **Microsoft text analytics** <br> **Microsoft luis** (NLP)<br> **Microsoft QnA maker** | 💬 language <br> 💬 language <br> 💬 language |
|   ➖   | `...-ms-search` | **Microsoft spell check** <br> **Microsoft search** | 💬 language <br> 💬 language |
|   ➖   | `...-ms-speech` | **Microsoft Speech** | 🔉 audio |
|   ➖   | `...-ms-vision` | **Microsoft  video indexer** <br> **Microsoft  computer vision** <br> **Microsoft  Face** | 🖼️ image <br> 🖼️ image <br> 🖼️ image |
|   ➖   | `...-nlp-js` | **NLP.js** (NLP) | 💬 language |
|   ✔️   | `...-mongodb` | **MongoDB** for **NoSQL** | config |
|   ✔️   | `...-nedb` | **NEDB** for **NoSQL** | config |
|   ✔️   | `...-nosql` | **NoSQL** | 💾 data |
|   ➖   | `...-qrcode` | **QRDecode** | 🖼️ image |
|   ✔️   | `...-random` | **Random** | 🛠️ tools |
|   ➖   | `...-recast` | **Recast** | 💬 language |
|   ✔️   | `...-repeat` | **Repeat** | 🛠️ tools |
|   ➖   | `...-salesforce` | **Salesforce** | 🃏 miscellaneous |
|   ➖   | `...-sarah` | **SARAH** <br> **SARAH speak** | 📻 channels <br> 🖐️ channels helpers |
|   ➖   | `...-sensit` | **Sensit** | 🃏 miscellaneous |
|   ➖   | `...-soap` | **SOAP request** | 🃏 miscellaneous |
|   ➖   | `...-socketio` | **Socket.io in** <br> **Socket.io out** | 🃏 miscellaneous <br> 🃏 miscellaneous |
|   ➖   | `...-soundex` | **Soundex** | 💬 language |
|   ➖   | `...-sox` | **SoX** command | 🔉 audio |
|   ✔️   | `...-tokenizer`| **Tokenizer** | 🛠️ tools |
|   ➖   | `...-trello` | **Trello cards** <br> **Trello webhooks** | 🃏 miscellaneous <br> 🃏 miscellaneous |
|   ➖   | `...-wechat` | **WeChat** | 📻 channels |
|   ➖   | `...-zendesk` | **Zendesk** <br> **Zendesk handover** | 📻 channels <br> 🖐️ channels helpers |
