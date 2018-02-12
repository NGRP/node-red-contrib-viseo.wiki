The European Regulation for the Protection of Personal Data (**GDPR**) was adopted on April 27, 2016 after 4 years of involved negotiations. Being a directly applicable regulation in each of the Member States (that is, not requiring a national law to implement), it should enable the harmonization of the statutes having to do with the protection of personal data within the European Union and bring the principles of protection into line with the realities of the digital era. It will go into effect on May 25, 2018.

See [this article about GDPR](https://blog.yeswehack.com/2017/03/15/european-regulation-for-the-protection-of-personal-data-and-data-security/)

## Server

### BackOffice

The conversation flow is designed with the Node-RED UI.
- The UI is secured by an HTTPs access
- The UI is secured by a BCrypt password 
- The UI can be disabled in production.
- The UI can be limited to dedicated IP Addresses

### Backup

All server backup should be perform with state of the art process.

The conversation flow (and other datas) should be stored in a secured GIT in order to handle revision and helps migration from development to qualification to production.

All credential data are crypted in a dedicated files scoped to a given server state. The cryptographic key MUST NOT be store in the GIT.

### Files

Do not serve "secret" files _as is_ from `webapp/static/`. You should instead 
- generate tokenized filename and/or check if user is logged.
- or use cloud buckets like Amazon S3


## User Data

The conversation flow is designed with variable informations retrieve from 3rd Party APIs.
- In order to query these APIs, the server MUST store some credential data
- Some data are cached to reduce API calls (limited to 2000ms by DialogFlow)

The bot designer should design a solution
- to display CGU
- to let users see and clean there own data.
- to allow customers to clean user's data.
- A clean can be also performed after a given amount of days of inactivity

### Logs

The Node-RED server generate a lot of logs:
- from Debug Nodes
- from `console.log()`

Node-RED's settings provides an option to control log level, files, ...
- Developers should also be careful of data written in logs
- IT should also rotate or delete log's files.

### Database

- NeDB Database file should be encrypted on the server to ensure security. 
- MongoDB has an option to encrypt it's database files
- Trusted third party database like CosmoDB (Microsoft) or Firebase (Google) are also secured

### Statistics

Thirds Party APIs provides statistics and analytics dashboard BUT data should be anonymized.
- Facebook analytics directly store Messenger statistics and can receive Events
- Microsoft Azure AppInsight or Google ChatBase provide an API
- Elastic search can also be used to perform onPremise analytics (with developments)

## REST APIs

The communication between 3rd Party APIs and Node-RED **MUST** use HTTPs. 

### Microsoft

Most Microsoft APIs can be geolocated in a Europe region.

#### Bot Framework

- Communication between the Node-RED server and Microsoft is secured in HTTPs. 
- A Token is exchange in internal APIs to avoid man in the middle attacks. 
- Microsoft front end is designed to handle various attacks like DDOS. 
- Microsoft servers are scalable, there is no dedicated IP Address to filter with a Firewall

#### Cognitive Services


### Google

Google explain in a [dedicated document](https://www.google.com/cloud/security/gdpr/) all the efforts done to be compliant with GDPR for Google Cloud Platform (GCP) and Google Suite (GSuite). Google also update it's [data processing terms](https://cloud.google.com/terms/data-processing-terms) (see section 10)

#### DialogFlow

As of 22/11/2017, Dialogflow Enterprise Edition is covered by the Google Cloud Platform Terms of Service, including the Data Privacy and Security Terms. Enterprise Edition users are also eligible for Cloud Support packages, and the Enterprise Edition will soon provide SLAs with committed availability levels.

