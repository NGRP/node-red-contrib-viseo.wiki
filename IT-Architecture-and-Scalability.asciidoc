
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
