# 1. Email notification configuration

To receive email notifications, you need to fill in the part of the configuration file responsible for sending emails.

Configuration template for email notifications:
```
"mail": 
{  
    "host": "...",
    "port": "...",
    "username": "...",
    "password": "...",
    "securityProtocol": "...",
    "from": "...",
    "recipient": "..."  
}
``` 
Next, we will consider setting up email notifications using the gmail mail service as an example:

* "host" - The SMTP server to connect to. For gmail it is "smtp.gmail.com"

* "port" - The SMTP server port to connect to. We use 465

* "username" - User to authenticate to the SMTP server. We use gmail name

* "password":
1. Go to https://myaccount.google.com/security
2. Choose "App Passwords"

![Image 3](https://user-images.githubusercontent.com/108834841/181620306-3762d1f0-b02d-45b1-96b4-0b07c65a4d9d.png)

3. In the "Select app" field, select "Mail"
4. In the "Select device" field, select "Windows computer"
5. Click the "Generate" button

![Image 4](https://user-images.githubusercontent.com/108834841/181620611-aa6d1695-1765-4a26-86a0-cc20bdd74b35.png)

6. Add the generated password to the "password" field of the configuration file

![Image 5](https://user-images.githubusercontent.com/108834841/181620673-3e3c3cfb-aa74-4407-be47-6561d46a1981.png)

* "securityProtocol": (optional: can be omitted or set to null) - one of the following security protocols:
   * SSL - use SSL to connect (make sure the SSL port is used)
   * STARTTLS - use of the STARTTLS command (if supported by the server) to switch the connection to a TLS-protected connection before issuing any login commands. If the server does not support STARTTLS, the connection continues without the use of TLS

* "from" - Email address to use for SMTP MAIL command, this sets the envelope return address. We use gmail name.

* "recipient" - Comma-separated list of recipient email addresses (_In the "recipient" field, you can specify a list of email addresses - a@a.a, b@b.b, c@c.c ..._)

The final configuration will look like this:

```
"mail": 
{  
    "host": "smtp.gmail.com",
    "port": "465",
    "username": "mail1@gmail.com",
    "password": "abcqwertyabc",
    "securityProtocol": "SSL",
    "from": "mail1@gmail.ru",
    "recipient": "mail2@mail.com, mail3@mail.com, mail4@mail.com"  
}
``` 

# 2. Add allure-notifications.jar to your autotests project<br/>
* Download latest release https://github.com/qa-guru/allure-notifications/releases
or build .jar yourself:<br/>
`gradle jar` -> `build/libs/allure-notifications-*.jar`
* Put allure-notifications-*.jar in your in your autotests project root (sorry, but kiss).

# 3. Configure Jenkins (for example)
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

# 4. Email notification example

![Image 6](https://user-images.githubusercontent.com/108834841/181620854-df036630-345b-4025-b8ea-4dfef8305919.png)

