<h6>Telegram config</h6>

0. Create telegram bot in @BotFather and add it to your telegram chat (with admin permissions).<br/>
Remember <b>telegram bot secret</b><br/>
Remember <b>telegram chat id</b>, you can find here -> https://api.telegram.org/bot{telegram_bot_secret}/getUpdates (bot needs admin rights)<br/>
1. Download latest release https://github.com/qa-guru/allure-notifications/releases or build .jar yourself: <br/>
`gradle jar` -> build/libs/allure-notifications-*.jar <br/>
2. Put allure-notifications-*.jar in your in your autotests project root (sorry, but kiss). <br/>
3. Run it after allure-report is generated, 
for example Jenkins postbuild task (Post build plugin required https://plugins.jenkins.io/postbuild-task/): <br/>

![jenkins config](readme_images/jenkins_config.png)
