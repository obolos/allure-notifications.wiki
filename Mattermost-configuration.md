# 1. Mattermost notification configuration

To receive Mattermost notifications, you need to fill in the part of the configuration file referring to Mattermost

Configuration template for Mattermost notifications:
```
  "mattermost": {
    "url": "...",
    "token": "...",
    "chat": "..."
  }
``` 
* "url" - Mattermost Server URL
* "token" - Bot token
* "chat" - Chat ID

Next, let's look at how to get this data

## 1.1. Create Mattermost Workspace (_if you don`t have it_)

* Go to https://customers.mattermost.com/cloud/connect-workspace and click on "Create a workspace"

<img src="https://user-images.githubusercontent.com/108834841/185465631-9fd93fbf-ff8e-41c9-b481-e6e3b0103e9a.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185465631-9fd93fbf-ff8e-41c9-b481-e6e3b0103e9a.png" width="750" height="450" /><br/>

<br/>

* Sign Up with Google or GitHub


<img src="https://user-images.githubusercontent.com/108834841/185466256-38980e2e-2808-4a8d-add7-dff7c2666e2c.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185466256-38980e2e-2808-4a8d-add7-dff7c2666e2c.png" width="450" height="450" /><br/>

<br/>

* Choose your deployment method and click to "Continue"

<img src="https://user-images.githubusercontent.com/108834841/185466743-89f7c310-2883-43b5-bd90-5af450971bb3.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185466743-89f7c310-2883-43b5-bd90-5af450971bb3.png" width="750" height="450" /><br/>

<br/>

* Enter your organization name and click to "Continue"

<img src="https://user-images.githubusercontent.com/108834841/185467195-a8d9d976-ffc6-48f5-89f6-662df9878757.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185467195-a8d9d976-ffc6-48f5-89f6-662df9878757.png" width="750" height="450" /><br/>


<br/>

* Create a password and click to "Continue"

<img src="https://user-images.githubusercontent.com/108834841/185467362-f550506f-00f8-49ff-aa6b-090927e8fbe7.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185467362-f550506f-00f8-49ff-aa6b-090927e8fbe7.png" width="750" height="450" /><br/>

<br/>

* Mattermost redirects you in the created organization

<img src="https://user-images.githubusercontent.com/108834841/185467688-1bc76b6e-fe3f-421a-b9fc-4c07cedf69c9.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185467688-1bc76b6e-fe3f-421a-b9fc-4c07cedf69c9.png" width="650" height="450" /><br/>

<br/>


## 1.2. Create Bot Account

* Log in to Mattermost with your administrator account<br/>
* Click Main Menu icon and then click **System Console**

<img src="https://user-images.githubusercontent.com/108834841/185468929-af938290-e1d3-4d07-81e7-614e8da72ceb.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185468929-af938290-e1d3-4d07-81e7-614e8da72ceb.png" width="350" height="400" /><br/>

<br/>

* Scroll down to **INTEGRATIONS** section and click **Bot Accounts**

<img src="https://user-images.githubusercontent.com/108834841/185469457-70c03fc3-6ad9-48b5-bb88-0077982728b6.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185469457-70c03fc3-6ad9-48b5-bb88-0077982728b6.png" width="200" height="700" /><br/>

<br/>

* Select **true** for **Enable Bot Account Creation**, and click **Save**

<img src="https://user-images.githubusercontent.com/108834841/185470038-0eae22b5-4d8c-4276-8a50-ebddb766e3d3.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185470038-0eae22b5-4d8c-4276-8a50-ebddb766e3d3.png" width="900" height="250" /><br/>

<br/>

* Click the Main Menu icon on the System Console, then click **Switch to your team**

<img src="https://user-images.githubusercontent.com/108834841/185470537-19c6a5a8-6547-49fa-95b6-00c0e6be6523.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185470537-19c6a5a8-6547-49fa-95b6-00c0e6be6523.png" width="350" height="400" /><br/>

<br/>

* Click the Main Menu icon from the main screen of Mattermost, and click **Integrations**

<img src="https://user-images.githubusercontent.com/108834841/185470725-c9dd0bc9-f823-467b-8764-4391c75ac15c.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185470725-c9dd0bc9-f823-467b-8764-4391c75ac15c.png" width="350" height="400" /><br/>

<br/>

* Select **Bot Accounts**

<img src="https://user-images.githubusercontent.com/108834841/185470902-277c7d79-a16a-42ea-bf6a-8b9988b15e53.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185470902-277c7d79-a16a-42ea-bf6a-8b9988b15e53.png" width="650" height="300" /><br/>

<br/>

* Add a new bot account
  * Click **Bot Accounts** > **Add Bot Account**
  * Specify **Username** and System **Admin** for **Role**

<img src="https://user-images.githubusercontent.com/108834841/185471663-1203bcba-7602-47c0-b61e-33e4c580dc70.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185471663-1203bcba-7602-47c0-b61e-33e4c580dc70.png" width="650" height="600" /><br/>

<br/>

* Click **Create Bot Account**. A successful notification dialog displays. On this dialog you can find a **Token**

<img src="https://user-images.githubusercontent.com/108834841/185472065-fe0bb4b8-dc7e-4896-85dd-0e6a95496e31.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185472065-fe0bb4b8-dc7e-4896-85dd-0e6a95496e31.png" width="750" height="300" /><br/>

<br/>

* Copy this **Token**. You will need this token for configuration steps later

## 1.3. Adding bot to Channel

* Open your Workspace and click on "Create New Channel"

<img src="https://user-images.githubusercontent.com/108834841/185473238-c21c9b9d-fd42-4c16-8fd3-3537abc6bf7d.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185473238-c21c9b9d-fd42-4c16-8fd3-3537abc6bf7d.png" width="450" height="400" /><br/>

<br/>

* Enter channel name, select "Private Channel" and create channel

<img src="https://user-images.githubusercontent.com/108834841/185473547-4d6daac0-d883-4ffa-9b43-6a5215f05b3f.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185473547-4d6daac0-d883-4ffa-9b43-6a5215f05b3f.png" width="450" height="400" /><br/>

<br/>

* Click on "Add members to this private channel", input any symbole and click on option "Invite them to the team"

<img src="https://user-images.githubusercontent.com/108834841/185474197-c6087ade-17cb-49cd-a6aa-165f9f07eb79.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185474197-c6087ade-17cb-49cd-a6aa-165f9f07eb79.png" width="650" height="400" /><br/>

<br/>

* Found bot and click on "Invite"

<img src="https://user-images.githubusercontent.com/108834841/185475097-4bc69983-45e4-46b2-b4de-67c0b98546e7.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185475097-4bc69983-45e4-46b2-b4de-67c0b98546e7.png" width="550" height="400" /><br/>

<br/>

* Confirm invitation for bot

<img src="https://user-images.githubusercontent.com/108834841/185475554-471f0f56-ed8a-4dd4-9ed3-23ca340e51c1.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185475554-471f0f56-ed8a-4dd4-9ed3-23ca340e51c1.png" width="650" height="400" /><br/>

<br/>

* Click on "Add members to this private channel", found and add your bot

<img src="https://user-images.githubusercontent.com/108834841/185476925-de6e44a1-b1ef-440f-92f4-202e8b87cf42.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185476925-de6e44a1-b1ef-440f-92f4-202e8b87cf42.png" width="750" height="400" /><br/>

<br/>

* Click on "Info" and copy this **chat id**. You will need this ID for configuration steps later

<img src="https://user-images.githubusercontent.com/108834841/185477382-a6dce126-4775-443c-baad-a09d862f0ec0.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185477382-a6dce126-4775-443c-baad-a09d862f0ec0.png" width="850" height="500" /><br/>

<br/>

The final configuration will look like this:
```
   "mattermost": {
    "url": "allurenotification.cloud.mattermost.com",
    "token": "o1b4d6sceifazdoa1xd1bqgg2a",
    "chat": "u2u6edx22prddm22zb1z2kdqhr"
  }
```

# 2. Adding allure-notifications.jar to your autotests project<br/>
* Download latest release https://github.com/qa-guru/allure-notifications/releases
or build .jar<br/>
`gradle jar` -> `build/libs/allure-notifications-*.jar`
* Put allure-notifications-*.jar in your in your autotests project root

# 3. Mattermostbot notification example

<img src="https://user-images.githubusercontent.com/108834841/185478179-7ab156fb-4b79-4881-9aa1-331c7ddbc370.png" data-canonical-src="https://user-images.githubusercontent.com/108834841/185478179-7ab156fb-4b79-4881-9aa1-331c7ddbc370.png" width="950" height="500" /><br/>
