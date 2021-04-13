1. Create APP
2. Create new channel in your Workspace
3. Add your APP to channel
4. Configure your autotests project and CI

### 1. Create APP
* Go to https://api.slack.com/apps & click Create New App <br/>
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_1.png)
* Give name for your app and select your Workspace<br/>
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_2.png)
* Open your app, go to OAuth & Permissions. Grant permissions **chat:write**, **files:write**<br/>
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_3.png)
* Install it to your Workspace<br/>
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_4.png)
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_5.png)
* Remember **app token**<br/>
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_6.png)
### 2. Create new channel in your Workspace
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_7.png)
### 3. Add your APP to channel<br/>
* Add APP to Apps
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_8.png)
* Go to APP profile and add it to channel<br/>
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_9.png)
![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/slack_guide/Screenshot_10.png)
### 4. Configure your autotests project and CI<br/>
* Download latest release https://github.com/qa-guru/allure-notifications/releases
or build .jar yourself: gradle jar -> build/libs/allure-notifications-*.jar
* Put allure-notifications-*.jar in your in your autotests project root (sorry, but kiss).
* Run it as postbuild task, after allure-report is generated.<br/> 
For example, Jenkins postbuild task (Post build plugin required https://plugins.jenkins.io/postbuild-task/):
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