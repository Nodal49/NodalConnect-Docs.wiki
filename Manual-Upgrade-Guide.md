# Manually upgrade NodalConnect.

Follow the guide below to manually upgrade NodalConnect.<br>
> [!IMPORTANT] 
> This guide is provided as a general reference only, as individual installations may have different requirements.
> Nodal49 is not responsible for damages or losses when attempting to self upgrade.\
> For assistance with an upgrade please contact us via email.

## Before You Begin

Before starting the upgrade:

1. Download the new NodalConnect release package.
2. Confirm that you have administrator access to the server.
3. Schedule an appropriate maintenance window.
4. Ensure that no critical integrations or scheduled processes are actively using NodalConnect.

The following files are especially important:

* `application-local.properties`
* `nodalConnect.xml`
* `jdata-meta.db`
* `nodalConnect.jar`

> [!WARNING]
> The `jdata-meta.db` file contains NodalConnect configuration data. Do not delete, replace, or move this file unless instructed by Nodal49 Support.

## Stop and Uninstall the Active Service

Open **Command Prompt as Administrator**.

Navigate to the NodalConnect installation directory:

Navigate to the installation directory:

```bat
cd {your-installation-directory}
```
Stop the service:

```bat
nodalconnect stop
```
Uninstall the service:

```bat
nodalconnect uninstall
```

Uninstalling the service does not delete the files in the installation directory.

<img width="848" height="222" alt="Screenshot of terminal output" src="https://github.com/user-attachments/assets/e0a80e55-c229-4d5e-a035-543774fe085a" />

## Prepare the installation directory
Create an `old` directory inside the NodalConnect installation directory.

Move the following files into the `old` directory:

* The existing `nodalConnect.jar` file
* Any `.log` or `.gz` files located directly in the NodalConnect installation directory

Do not move the following items:

* `jdata-meta.db`
* `application-local.properties`
* `nodalConnect.xml`
* The `Logs` directory
* The Java runtime directory

Place the new `nodalConnect.jar` file and the new `application.properties.template` file in the installation directory.

*The directory should look similiar to this*

```text
nodalConnect/
├── jdk-17-jre/
├── Logs/
│   ├── app/
│   └── service/
├── old/
│   ├── nodalConnect.jar
│   ├── *.gz
│   └── *.log
├── application-local.properties
├── application.properties.template
├── jdata-meta.db
├── nodalConnect.exe
├── nodalConnect.jar
└── nodalConnect.xml
```

## Format the properties file

> [!IMPORTANT]
> Save a copy of the existing `application-local.properties` file in a safe location before continuing.

Open the new `application.properties.template` file in a text editor.

Compare the template with the existing `application-local.properties` file and transfer the required configuration values into the new template.

Only use properties included in the new template unless Nodal49 Support has instructed you to add another property.

For properties that begin with `#`:

* Leave the line commented if the setting is not required.
* Remove the `#` to enable the setting.
* Replace the example value with the value used by your installation.

Save the completed template as:

```text
application-local.properties
```

Place it in the NodalConnect installation directory, replacing the previous version only after confirming that a backup has been saved.

Example:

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

> [!CAUTION]
> The properties file may contain passwords, certificate information, database credentials, or other sensitive values. Do not email or publicly share the file without removing sensitive information.

## Verify `nodalConnect.xml`

> [!IMPORTANT]
> Save a copy of the existing `nodalConnect.xml` file in a safe location before making changes.

Open `nodalConnect.xml` in a text editor.

Confirm that the `JAVA_HOME` value matches the Java runtime directory in the NodalConnect installation directory.

For example, when the Java directory is named `jdk-17-jre`, the setting should be:

```xml
<env name="JAVA_HOME" value="%BASE%\jdk-17-jre" />
```

Add the `<logpath>` setting if it is not already present.

The completed file should look similar to this:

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

Confirm that the following directory exists:

```text
Logs/service/
```

## Install and restart the service

Open **Command Prompt as Administrator**.

Navigate to the installation directory:

```bat
cd {your-installation-directory}
```
Install the service:

```bat
nodalconnect install
```
Start the service:

```bat
nodalconnect start
```

Check the service status:

```bat
nodalConnect status
```

The service should report that it is running.

## Verify the Upgrade

Once the service has started open the NodalConnect Web UI.

> [!IMPORTANT] 
> Contact Nodal49 Support if you do not have login credentials.

Complete the following checks:

1. Sign in to the NodalConnect Web UI.
2. Confirm that the expected executables are still visible.
3. Test each configured database connection.
4. Run a test request against an appropriate executable.
5. Review the application logs for startup errors.

The first database connection test may take longer while the connection pool initializes. Subsequent tests should normally complete more quickly.

When a database connection test fails:

1. Edit the connection.
2. Re-enter the database password.
3. Save the connection.
4. Run the test again.
5. Review `Logs/app` if the test continues to fail.

Do not delete the `old` directory until:

* The service starts successfully.
* Database connections have been tested.
* At least one appropriate executable has been tested.
* You have confirmed that a rollback is no longer required.

## Support

For upgrade assistance, contact Nodal49 Support by email.