# Manually upgrade NodalConnect.

Follow the guide below to manually upgrade NodalConnect.\
This guide should be used as a reference only, as individual installations may have different requirements.
Nodal49 is not responsible for damages or losses when attempting to self upgrade.\
For assistance with an upgrade please contact us via email.

## Stop and uninstall the active service

Using the CMD terminal run the following commands to uninstall the service.
- Navigate to the installation directory

```bat
cd {your-installation-directory}
```
- Stop the service

```bat
nodalconnect stop
```
- Uninstall the service

```bat
nodalconnect uninstall
```
<img width="848" height="222" alt="Screenshot 2026-07-27 075844" src="https://github.com/user-attachments/assets/e0a80e55-c229-4d5e-a035-543774fe085a" />

## Prepare the installation directory
Create a new folder to hold the old files temporarily.

Move the old JAR file into old/.

Move any log or archive files that are directly under nodalConnect/ into old/.

Place the new JAR file in the directory.

*The directory should look like very similiar to this*

```
nodalConnect/
├── jdk-17-jre/
├── Logs/
|   ├── app/
|   └── service/
├── old/
|   ├── nodalConnect.jar *old*
|   ├── ***.gz
|   └── ***.log
├── application-local.properties
├── jdata-meta.db
├── nodalConnect.exe
├── nodalConnect.jar *new*
└── nodalConnect.xml
```

## Format the properties file

**Save a copy of the current application-local.properties file to somewhere safe.**

Open the application.properties.template file in a text editor.
<ins>Do not add any new properties to this new file</ins>, only update the values and un-comment lines where needed.
Save the template as “application-local.properties” and place it in the installation directory (replacing the old version).

```properties
############## Web Server Settings ##############
spring.config.activate.on-profile=local
# server.port=8081
# server.servlet.context-path=/nodal

############## SSL Configuration ##############
server.ssl.enabled=false
# server.ssl.key-store=file:C:/path/to/your/local-copy.pfx
# server.ssl.key-store-password=YOUR_PFX_PASSWORD
# server.ssl.key-store-type=PKCS12
# server.ssl.key-alias=YOUR_ALIAS

############## Api Documentation Settings ##############
# Open Api Docs #
springdoc.api-docs.enabled=true
springdoc.cache.disabled=false
springdoc.api-docs.path=/v3/api-docs
# Swagger UI # 
springdoc.swagger-ui.enabled=true
springdoc.swagger-ui.path=/swagger-ui.html
springdoc.swagger-ui.tryItOutEnabled=false

############## Database connection Pool ##############
# Connection pool settings (per database connection)
# nodalconnect.pool.max-size=5
# nodalconnect.pool.min-idle=1
# nodalconnect.pool.connection-timeout-ms=5000
# nodalconnect.pool.idle-timeout-ms=300000
# nodalconnect.pool.max-lifetime-ms=600000

############## Cargo Spectre Settings ##############
# cargospectre.procedure-name=NODAL_CARGOSPECTRE_UPDATE_ITEM

############## Logging Settings ##############
logging.file.path=Logs/app
logging.level.root=INFO
```
## Verify/Update the nodalConnect.xml
**Save a copy of the current nodalConnect.xml file to somewhere safe.**

Ensure  "JAVA_HOME" matches the java folder in the installation directory ie.* *jdk-17-jre* *.

Add the ```<logpath>``` property if it is not present.

```xml
<service>
  <id>nodalConnectService</id>
  <name>NodalConnect</name>
  <description>NodalConnect API Service</description>

  <env name="JAVA_HOME" value="%BASE%\jdk-17-jre" />

  <executable>%JAVA_HOME%\bin\java.exe</executable>
  <arguments>-jar "%BASE%\nodalConnect.jar" --spring.profiles.active=local</arguments>
  <workingdirectory>%BASE%</workingdirectory>

  <logpath>%BASE%\Logs\service</logpath>
  <log mode="roll-by-size">
   <sizeThreshold>10485760</sizeThreshold>
   <keepFiles>8</keepFiles>
  </log>

 <onfailure action="restart" delay="10 sec" />
 <onfailure action="restart" delay="20 sec" />
 <onfailure action="restart" delay="30 sec" />
 <stoptimeout>30 sec</stoptimeout>
</service>
```
## Install and restart the service

Using the CMD terminal run the following commands to install the service.

Navigate to the installation directory
```bat
cd {your-installation-directory}
```
Install the service
```bat
nodalconnect install
```
Start the service
```bat
nodalconnect start
```

## Verify the update was succesfull
Once the service has started open the NodalConnect webUI.
> \[!IMPORTANT] 
> If you do not have login credentials contact us when the service is up and we can generate them for you.

1. Navigate through the UI, confirming executables are still visible.
2. Test all of the database connections.
   - <img width="808" height="192" alt="Screenshot 2026-07-27 084510" src="https://github.com/user-attachments/assets/bbe7dd5a-c388-4c30-a354-4f7ea60758aa" />
   - The first test may take over 1000ms, but subsequent tests will be much faster.
   - If a test fails, Edit the connection and re-enter the password then try again.
3. Once all test are succesfull you can delete the old/ directory and it's contents.

> \[!NOTE] 
> If you need assistance please contact me via email.