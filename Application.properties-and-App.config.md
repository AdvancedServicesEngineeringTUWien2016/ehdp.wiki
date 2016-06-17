The application.properties files have been ignored by .gitignore since they contain API keys, e.g. for twitter API.
Therefore, in order to run the Spring Boot Applications, application.properties files have to be created in the following paths:

* ehdp/src/main/resources/application.properties
* shared/src/main/resources/application.properties
* twitterservice/src/main/resources/application.properties
* weatherservice/src/main/resources/application.properties

Each requires the following properties in order to start successfully:

# ehdp

* server.port _the port which the service is running on_
* spring.data.mongodb.uri _the uri where the mongodb is accessible_
* notificationServiceEndpoint _the rest endpoint of the notification service_
* service.name _the name of the service, e.g. ehdp, which is needed for a shared class_
* service.responsible _the email of the responsible person that gets notified on problems_

# shared

* service.name _see above_
* service.responsible _see above_

# twitterservice

server.port _see above - note: this port must match with the entry in the database_
consumer.key _twitter api consumer key_
consumer.secret _twitter api secret_
service.name _see above_
service.responsible _see above_
spring.data.mongodb.uri _see above_
notificationServiceEndpoint _see above_

# weatherservice

server.port _see above_
openWeatherPath _open weather map path_
apiKey _API key for open weather map_
service.name _see above_
service.responsible _see above_
spring.data.mongodb.uri _see above_
notificationServiceEndpoint _see above_

# NotificationService

In C# it is similiar - here a file is called App.config and has to be placed in the root folder. The file must look as follows:

`<?xml version="1.0" encoding="utf-8" ?>
<configuration>
    <startup> 
        <supportedRuntime version="v4.0" sku=".NETFramework,Version=v4.5" />
    </startup>
  <appSettings>
    <add key="address" value="address where the server should start" />
    <add key="smtpsender" value="sender of the mails that get sent" />
    <add key="smtpserver" value="smtp server" />
    <add key="smtpuser" value="smtp user" />
    <add key="smtppass" value="smtp password" />
    <add key="smtpport" value="smtp port" />
  </appSettings>
</configuration>`
