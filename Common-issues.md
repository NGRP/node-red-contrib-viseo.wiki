## Node-RED UI

### The "_Missing VISEO Bot Maker key - Read the documentation_" message

If this message appears, get a VISEO Bot Maker key and configure your framework according to [the documentation](https://github.com/NGRP/node-red-contrib-viseo/wiki/Getting-Started-0.1.0#get-a-viseo-bot-maker-key). 

## Conversation

### My bot is not answering anymore

If your bot is not answering while you can see the messages going through the flow (debug nodes), look at the npm packages. Make sure the _node-red-viseo-helper_ package is *unique*:

`npm list node-red-viseo-helper`

All the listed packages have to be _deduped_. If not, please run:

`npm dedupe node-red-viseo-helper`