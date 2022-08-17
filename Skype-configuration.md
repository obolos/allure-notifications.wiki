# 1. Skype notification configuration

To receive Skype notifications, you need to fill in the part of the configuration file referring to Skype

Configuration template for Skype notifications:
```
  "skype": {
    "appId": "...",
    "appSecret": "...",
    "serviceUrl": "...",
    "conversationId": "...",
    "botId": "...",
    "botName": "..."
  }
``` 

* "appId" - Application (client) ID
* "appSecret" - Client Secret
* "serviceUrl" - The base URI for requests
* "conversationId" - Conversation ID
* "botId" - Bot ID
* "botName" - Bot name

Next, let's look at how to get this data

## 1.1. Create Skype Bot
* Go to https://dev.botframework.com/bots and Sign In to your Microsoft account <br/>
<img src="https://user-images.githubusercontent.com/108834841/185210565-d9720168-a5a9-4840-b5aa-b89f1969cd26.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210565-d9720168-a5a9-4840-b5aa-b89f1969cd26.png" width="650" height="350" />

* Accept Terms of service
* Go to https://dev.botframework.com/bots/new 

<img src="https://user-images.githubusercontent.com/108834841/185210691-ca41feaf-7e77-4233-a759-255b2aebdcc8.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210691-ca41feaf-7e77-4233-a759-255b2aebdcc8.png" width="650" height="950" />


* Upload png bot image, fill Display Name and Bot Handle
* Go to https://webhook.site/ and copy your unique URL
<img src="https://user-images.githubusercontent.com/108834841/185210751-b9de4504-3977-4f7d-8409-597fae46c0e6.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210751-b9de4504-3977-4f7d-8409-597fae46c0e6.png" width="500" height="350" />

* Paste this URL to Messaging endpoint
* Click on Create Microsoft App ID and password
<img src="https://user-images.githubusercontent.com/108834841/185210784-e273830b-7d5f-4c0e-84a3-66fd16699e94.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210784-e273830b-7d5f-4c0e-84a3-66fd16699e94.png" width="500" height="350" />

* Click on Register an application
<img src="https://user-images.githubusercontent.com/108834841/185210801-38c07605-2630-4c40-80d0-6e85ee1d1e01.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210801-38c07605-2630-4c40-80d0-6e85ee1d1e01.png" width="500" height="350" />

* Input application name and select Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox) and click Register
<img src="https://user-images.githubusercontent.com/108834841/185210862-525e2f6f-1240-4668-b901-94492a170668.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210862-525e2f6f-1240-4668-b901-94492a170668.png" width="500" height="350" />

* Save your Application (client) ID and go to Certificates & secrets
<img src="https://user-images.githubusercontent.com/108834841/185210884-8d0bc85f-67b0-4572-b90b-b4a0a4ab9dc2.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210884-8d0bc85f-67b0-4572-b90b-b4a0a4ab9dc2.png" width="500" height="350" />

* In Client secrets section click New client secret
<img src="https://user-images.githubusercontent.com/108834841/185210903-7e2d4314-9206-43aa-ba72-aeee4193e108.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210903-7e2d4314-9206-43aa-ba72-aeee4193e108.png" width="500" height="350" />

* Add any description and click Add
<img src="https://user-images.githubusercontent.com/108834841/185210920-9ed64d8d-263b-47e2-9acc-762d19a69fcc.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210920-9ed64d8d-263b-47e2-9acc-762d19a69fcc.png" width="500" height="350" />

* Save secrets value 
<img src="https://user-images.githubusercontent.com/108834841/185210938-27b51a16-ef46-4117-b80b-5f50be343477.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210938-27b51a16-ef46-4117-b80b-5f50be343477.png" width="500" height="350" />

* Return to https://dev.botframework.com/bots/new and paste Application ID and select v1.3 Schema
<img src="https://user-images.githubusercontent.com/108834841/185210967-b8c03f68-25e1-4d8f-a9f5-694c6ff2d953.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210967-b8c03f68-25e1-4d8f-a9f5-694c6ff2d953.png" width="500" height="350" />

* Agree with service terms and click on Register

<img src="https://user-images.githubusercontent.com/108834841/185210998-04b3951a-e9a3-4c12-bf26-5c60b52fca6c.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185210998-04b3951a-e9a3-4c12-bf26-5c60b52fca6c.png" width="650" height="950" />

## 1.2. Create channel
* Delete Web Chat channel
<img src="https://user-images.githubusercontent.com/108834841/185211017-7223b266-fdde-49e3-a1c7-14ebd6b22dde.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211017-7223b266-fdde-49e3-a1c7-14ebd6b22dde.png" width="500" height="350" />
<img src="https://user-images.githubusercontent.com/108834841/185211047-4071755b-85ab-4f0a-a42e-b97449d157d2.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211047-4071755b-85ab-4f0a-a42e-b97449d157d2.png" width="500" height="350" />

* In More channels section select Skype
<img src="https://user-images.githubusercontent.com/108834841/185211067-81788fb2-e243-43ff-b2b9-ff69774c9025.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211067-81788fb2-e243-43ff-b2b9-ff69774c9025.png" width="500" height="350" />

* Go to Groups tab and select Enable adding to a group
* Click on Save button and agree with terms
<img src="https://user-images.githubusercontent.com/108834841/185211217-82762bbf-f9a4-4c64-9068-16c8d1c729db.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211217-82762bbf-f9a4-4c64-9068-16c8d1c729db.png" width="500" height="350" />



## 1.3. Add bot to Skype
* Go to https://join.skype.com/bot/<app_id>
* Click on Add to Contacts button
<img src="https://user-images.githubusercontent.com/108834841/185211238-c6a5560d-88c3-46b1-8d00-d34d1fc3c316.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211238-c6a5560d-88c3-46b1-8d00-d34d1fc3c316.png" width="500" height="350" />



* Create a group and add bot to this group
<img src="https://user-images.githubusercontent.com/108834841/185211261-3725f956-84d3-4eca-8a4c-9423efcb15c3.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211261-3725f956-84d3-4eca-8a4c-9423efcb15c3.png" width="500" height="350" />




## 1.4. Get conversation ID and Bot ID
* In your group mention your bot, e.g. `@myBot text` and press Enter
<img src="https://user-images.githubusercontent.com/108834841/185211294-b4d98416-71ca-4f2f-841b-e93d9fa65251.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211294-b4d98416-71ca-4f2f-841b-e93d9fa65251.png" width="800" height="350" />





* Go to https://webhook.site/
* You will see content bellow
```json
{
  "text": "<some_text>",
  "type": "message",
  "channelId": "skype",
  "serviceUrl": "https://smba.trafficmanager.net/apis/",
  "conversation": {
    "isGroup": true,
    "id": "<some_id>"
  },
  "recipient": {
    "id": "<some_bot_id>",
    "name": "<some_bot_name>"
  }
}
```


* Save serviceUrl (without `https://`), conversation Id, Bot Id and Bot Name
<img src="https://user-images.githubusercontent.com/108834841/185211314-796ce073-69f0-45fc-a4f9-1e0815b64966.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211314-796ce073-69f0-45fc-a4f9-1e0815b64966.png" width="550" height="350" />


* Input them in configuration file


The final configuration will look like this:
```
  "skype": {
    "appId": "7789aa4c-3a77-77a7-baa7-a7a7e7757a77",
    "appSecret": "s7c3Q~2iEZCrfIxsZzaCOuU9I.RxaN_kN1CLBcIo",
    "serviceUrl": "smba.trafficmanager.net/apis/",
    "conversationId": "22:876b5e336c8e4a43567aa93572453cf5@thread.skype",
    "botId": "11:2233da4c-3b91-6c3-bed6-b2b2e8857a25",
    "botName": "TestConfigBotAllure"
  }
```

# 2. Adding allure-notifications.jar to your autotests project<br/>
* Download latest release https://github.com/qa-guru/allure-notifications/releases
or build .jar<br/>
`gradle jar` -> `build/libs/allure-notifications-*.jar`
* Put allure-notifications-*.jar in your in your autotests project root

# 3. Skype notification example

<img src="https://user-images.githubusercontent.com/108834841/185211332-c84b74c8-5c29-4c3b-b608-07d46b8d615f.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185211332-c84b74c8-5c29-4c3b-b608-07d46b8d615f.png" width="400" height="400" />
