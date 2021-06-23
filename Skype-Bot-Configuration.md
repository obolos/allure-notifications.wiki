### 1. Create Skype Bot
* Go to https://dev.botframework.com/bots and Sign In to your Microsoft account
* Accept Terms of service
* Go to https://dev.botframework.com/bots/new 
* Upload png bot image, fill Display Name and Bot Handle
* Go to https://webhook.site/ and copy your unique URL
* Paste this URL to Messaging endpoint
* Click on Create Microsoft App ID and password
* Click on Register an application
* Input application name and select Accounts in any organizational directory (Any Azure AD directory - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox) and click Register
* Save your Application (client) ID and go to Certificates & secrets
* In Client secrets section click New client secret
* Add any description and click Add
* Save secrets value 
* Paste Application ID and Select v1.3 Schema
* Agree with service terms and click on Register

### 2. Create channel
* Delete Web Chat channel
* In More channels section select Skype
* Go to Groups tab and select Enable adding to a group
* Click on Save button and agree with terms

### 3. Add bot to Skype
* Go to https://join.skype.com/bot/<app_id>
* Click on Add to Contacts button
* Create a group and add bot to this group

### 4. Get conversation ID and Bot ID
* In your group mention your bot, e.g. `@myBot text` and press Enter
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
* Input them in configuration file