1. Create telegram bot in @BotFather and add it to your telegram chat (with admin permissions).<br/>
* Remember <b>telegram bot secret</b><br/>
* Remember <b>telegram chat id</b>, you can find here -> https://api.telegram.org/bot{telegram_bot_secret}/getUpdates (bot needs admin rights)<br/>
2. Download latest release https://github.com/qa-guru/allure-notifications/releases<br/> 
or build .jar yourself: `gradle jar` -> build/libs/allure-notifications-*.jar <br/>
3. Put allure-notifications-*.jar in your in your autotests project root (sorry, but kiss). <br/>
4. Run it after allure-report is generated, 
for example Jenkins postbuild task (Post build plugin required https://plugins.jenkins.io/postbuild-task/): <br/>

![jenkins config](https://github.com/qa-guru/allure-notifications/raw/master/readme_images/jenkins_config.png)

```
java  \
"-Dchat.id=-1053872341..." \
"-Dbot.token=1265622901:AAHTwGNmvuqc..." \
"-Dproject.name=${JOB_BASE_NAME}" \             <- jenkins environment var
"-Dbuild.launch.name=Some release 2.0" \
"-Dbuild.env=https://prod.your.site" \
"-Dbuild.report.link=${BUILD_URL}" \            <- jenkins environment var
"-Dlang=en" \
"-Denable.chart=true" \
"-Dallure.report.folder=./allure-report/" \
-jar allure-notifications-2.2.1.jar
```