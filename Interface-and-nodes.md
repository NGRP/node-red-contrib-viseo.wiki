***

* [[The VBM features|Interface-and-nodes#Discover-VISEO-Bot-Maker]]
* [[Available nodes|Interface-and-nodes#Available-nodes]]

***


# The VBM features

# Available channels

| Default | Node information            | Related package           |
| :-----: | :-------------------------- |:--------------------------|
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/alexa.png" width="16" /> **Amazon Alexa** | node-red-contrib-viseo-amazon | 
|   ✔️   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/azure.png" width="16" /> **Microsoft Botbuilder** | node-red-contrib-viseo-botbuilder | 
|   ✔️   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/socketio.png" width="16" /> **Socket.io** | node-red-contrib-viseo-bot-socketio | 
|   ✔️   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/dialogflow.png" width="16" /> **Google Assistant / Dialogflow** | node-red-contrib-viseo-dialogflow | 
|   ✔️   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/facebook.png" width="16" /> **Facebook Messenger**  | node-red-contrib-viseo-facebook | 
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/iadvize.png" width="16" /> **iAdvize**  | node-red-contrib-viseo-iadvize | 
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/sarah.png" width="16" /> **SARAH home automation**  | node-red-contrib-viseo-sarah | 
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/wechat.png" width="16" /> **WeChat**  | node-red-contrib-viseo-wechat | 
|   ➖   | <img src="https://raw.githubusercontent.com/NGRP/node-red-contrib-viseo/migration-0.19/doc/icons/zendesk.png" width="16" /> **ZenDesk**  | node-red-contrib-viseo-zendesk | 

You can use the **Bot wrapper** (node-red-contrib-viseo-bot-wrapper) in order to simulate or test another channel connection.

# Available packages

| Default | Package | Node | Type or category |
| :-----: | :------ | :--- | :--------------- |
|   ➖   | node-red-contrib-viseo-amazon | **Amazon Alexa** | 📻 channels |
|   ➖   | node-red-contrib-viseo-aws | **AWS Rekognition** (vision) <br>  **AWS Lex** (NLP) | 🖼️ image <br> 💬 language |
|   ➖   | node-red-contrib-viseo-bear | **Bear2b** | 🖼️ image |
|   ➖   | node-red-contrib-viseo-blink | **Blink** | 🖼️ image |
|   ✔️   | node-red-contrib-viseo-botbuilder | **Microsoft Botbuilder** | 📻 channels |
|   ✔️   | node-red-contrib-viseo-bot-message | **Message** <br> **Repeat last message** <br> **Profile** <br> **Event**<br> **Continue** <br> **Transaction** <br> **Custom message** | ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory <br> ⚙️ bot factory |
|   ✔️   | node-red-contrib-viseo-bot-soketio | **Bot Socket.io** | 📻 channels |
|   ➖   | node-red-contrib-viseo-bot-wrapper | **Bot Wrapper** | 📻 channels |
|   ➖   | node-red-contrib-viseo-chatbase | to **Chatbase** | 📊 logs |
|   ✔️   | node-red-contrib-viseo-credentials | **Credentials** | 🛠️ tools |
|   ✔️   | node-red-contrib-viseo-dialogflow | **Google Dialogflow** <br> **Dialogflow handoff** <br> **Dialogflow** (NLP) | 📻 channels <br> 🖐️ channels helpers <br> 💬 language |
|   ➖   | node-red-contrib-viseo-ethjs | **Transaction** <br> **Account** | 🃏 miscellaneous <br> 🃏 miscellaneous |
|   ✔️   | node-red-contrib-facebook | **Messenger** <br> **Messenger handover** <br> **Messenger takeover** <br> **Messenger profile** <br> **Messenger settings** <br> to **Facebook Analytics** | 📻 channels <br> 🖐️ channels helpers <br> 🖐️ channels helpers <br> 🖐️ channels helpers <br> 🖐️ channels helpers <br> 📊 logs |
|   ➖   | node-red-contrib-ffmpeg | **FMPEG** command | 🖼️ image |
|   ✔️   | node-red-contrib-file | **XLSX file** <br> **Get lines** <br> **Log line** | 💾 data <br> 💾 data <br> 📊 logs |
|   ➖   | node-red-contrib-google-actions | **Google Action** | 🃏 miscellaneous |
|   ➖   | node-red-contrib-google-maps | **Google Maps** | 🃏 miscellaneous |
|   ➖   | node-red-contrib-google-speech | **Google Speech** | 🔉 audio |
|   ✔️   | node-red-contrib-google-spreadsheet | **Google Spreadsheet** | 💾 data |
|   ➖   | node-red-contrib-google-youtube | **Youtube search** <br> **Youtube playlist** | 🃏 miscellaneous <br> 🃏 miscellaneous |
|   ✔️   | node-red-contrib-help | **HTML comment** <br> **Nodes** <br> **Diff3** | 🛠️ tools <br> 🛠️ tools <br> 🛠️ tools |
|   ➖   | node-red-contrib-iadvize | **iAdvize** | 📻 channels |
|   ➖   | node-red-contrib-inbenta | **Inbenta** (NLP) | 💬 language |
|   ➖   | node-red-contrib-jimp | **Jimp** | 🖼️ image |
|   ➖   | node-red-contrib-log | to **File** <br> to **Microsoft Azure** | 📊 logs |
|   ✔️   | node-red-contrib-loop | **Loop** | 🛠️ tools |
|   ➖   | node-red-contrib-ms-decision | **Microsoft Content Moderator** | 💬 language |
|   ➖   | node-red-contrib-ms-graph | **Microsoft Excel** <br> **Microsoft Graph** | 💾 data <br> 🃏 miscellaneous |
|   ➖   | node-red-contrib-ms-language | **Microsoft text analytics** <br> **Microsoft luis** (NLP)<br> **Microsoft QnA maker** | 💬 language <br> 💬 language <br> 💬 language |
|   ➖   | node-red-contrib-ms-search | **Microsoft spell check** <br> **Microsoft search** | 💬 language <br> 💬 language |
|   ➖   | node-red-contrib-ms-speech | **Microsoft Speech** | 🔉 audio |
|   ➖   | node-red-contrib-ms-vision | **Microsoft  video indexer** <br> **Microsoft  computer vision** <br> **Microsoft  Face** | 🖼️ image <br> 🖼️ image <br> 🖼️ image |
|   ➖   | node-red-contrib-nlp-js | **NLP.js** (NLP) | 💬 language |
|   ✔️   | node-red-contrib-mongodb| **MongoDB** for **NoSQL** | config |
|   ✔️   | node-red-contrib-nedb| **NEDB** for **NoSQL** | config |
|   ✔️   | node-red-contrib-nosql | **NoSQL** | 💾 data |
|   ➖   | node-red-contrib-qrcode | **QRDecode** | 🖼️ image |
|   ✔️   | node-red-contrib-random | **Random** | 🛠️ tools |
|   ➖   | node-red-contrib-recast | **Recast** | 💬 language |
|   ✔️   | node-red-contrib-repeat | **Repeat** | 🛠️ tools |
|   ➖   | node-red-contrib-salesforce | **Salesforce** | 🃏 miscellaneous |
|   ➖   | node-red-contrib-sarah | **SARAH** <br> **SARAH speak** | 📻 channels <br> 🖐️ channels helpers |
|   ➖   | node-red-contrib-sensit | **Sensit** | 🃏 miscellaneous |
|   ➖   | node-red-contrib-soap | **SOAP request** | 🃏 miscellaneous |
|   ➖   | node-red-contrib-socketio | **Socket.io in** <br> **Socket.io out** | 🃏 miscellaneous <br> 🃏 miscellaneous |
|   ➖   | node-red-contrib-soundex | **Soundex** | 💬 language |
|   ➖   | node-red-contrib-sox | **SoX** command | 🔉 audio |
|   ✔️   | node-red-contrib-tokenizer | **Tokenizer** | 🛠️ tools |
|   ➖   | node-red-contrib-trello | **Trello cards** <br> **Trello webhooks** | 🃏 miscellaneous <br> 🃏 miscellaneous |
|   ➖   | node-red-contrib-wechat | **WeChat** | 📻 channels |
|   ➖   | node-red-contrib-zendesk | **Zendesk** <br> **Zendesk handover** | 📻 channels <br> 🖐️ channels helpers |
