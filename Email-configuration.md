### 1. Get "from address" configuration, for gmail it looks like
-Dmail.host=smtp.gmail.com
 -Dmail.port=465
 -Dmail.username=noreplyallurereport@gmail.com
 -Dmail.password=qzwxecrvtb123456789
 -Dmail.to=
* Chat with @BotFather (with respect) and he will give you a bot
* Remember <b>telegram bot secret</b><br/>
* Add bot to your telegram chat (with admin permissions)<br/>
* Get <b>telegram chat id</b>, you can find it here -> https://api.telegram.org/bot{telegram_bot_secret}/getUpdates<br/>
### 2. Add allure-notifications.jar to your autotests project<br/>
* Download latest release https://github.com/qa-guru/allure-notifications/releases
or build .jar yourself:<br/>
`gradle jar` -> `build/libs/allure-notifications-*.jar`
* Put allure-notifications-*.jar in your in your autotests project root (sorry, but kiss).
### 3. Configure Jenkins (for example)
* Install Post build plugin https://plugins.jenkins.io/postbuild-task:
* Run .jar in postbuild task, after allure-report is generated (!!!).<br/> 

![](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/jenkins_config.png)

```
java  \
"-Dmessenger=email" \
"-Dmail.host=smtp.gmail.com" \
"-Dmail.port=465" \
"-Dmail.username=noreplyallurereport@gmail.com" \
"-Dmail.password=12345..." \
"-Dmail.to=where@to.send, where@to.send.more" \
"-Dproject.name=${JOB_BASE_NAME}" \             <- jenkins environment var
"-Dbuild.launch.name=Some release 2.0" \
"-Dbuild.env=https://prod.your.site" \
"-Dbuild.report.link=${BUILD_URL}" \            <- jenkins environment var
"-Dlang=en" \
"-Denable.chart=true" \
"-Dallure.report.folder=./allure-report/" \
-jar allure-notifications-2.2.1.jar
```