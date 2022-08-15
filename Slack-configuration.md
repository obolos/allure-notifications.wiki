# 1. Slack notification configuration

To receive Slack notifications, you need to fill in the part of the configuration file referring to Slack

Configuration template for Slack notifications:
```
"slack": {
    "token": "...",
    "chat": "...",
    "replyTo": ""
}
``` 
* "token" - Bot user OAuth token
* "chat" - Chat name
* "replyTo" - Leave the field blank

Next, let's look at how to get this data

### 1. Create APP
* Go to https://api.slack.com/apps & click Create New App <br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_1.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_1.png" width="600" height="400" />

* Give name for your app and select your Workspace<br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" width="600" height="400" />

* Open your app, go to OAuth & Permissions. Grant permissions **chat:write**, **files:write**<br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" width="600" height="400" />
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_3.png)
* Install it to your Workspace<br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" width="600" height="400" />
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_4.png)
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" width="600" height="400" />
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_5.png)
* Remember **app token**<br/>
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" width="600" height="400" />
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_6.png)
### 2. Create new channel in your Workspace
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" width="600" height="400" />
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_7.png)
### 3. Add your APP to channel<br/>
* Add APP to Apps
<img src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" data-canonical-src="https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png" width="600" height="400" />
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_8.png)
* Go to APP profile and add it to channel<br/>
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_9.png)
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_10.png)
### 4. Add allure-notifications.jar to your autotests project<br/>
* Download latest release https://github.com/qa-guru/allure-notifications/releases
or build .jar yourself:<br/>
`gradle jar` -> `build/libs/allure-notifications-*.jar`
* Put allure-notifications-*.jar in your in your autotests project root (sorry, but kiss).
### 5. Configure Jenkins (for example)
* Install Post build plugin https://plugins.jenkins.io/postbuild-task:
* Run .jar in postbuild task, after allure-report is generated (!!!).<br/> 
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/jenkins_config.png)
```
java  \
"-Dchat.id=#allure_notifications_channel" \
"-Dbot.token=xoxb-1687076169986-..." \
"-Dproject.name=${JOB_BASE_NAME}" \             <- jenkins environment var
"-Dbuild.launch.name=Some release 2.0" \
"-Dbuild.env=https://prod.your.site" \
"-Dbuild.report.link=${BUILD_URL}" \            <- jenkins environment var
"-Dlang=en" \
"-Denable.chart=true" \
"-Dallure.report.folder=./allure-report/" \
-jar allure-notifications-2.2.1.jar
```