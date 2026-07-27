# Follow these steps to manually upgrade your installation of NodalConnect.

## Stop and uninstall the active service

Using the CMD terminal run the following commands to uninstall the service.

Navigate to the installation directory
```bat
cd {your-installation-directory}
```
Stop the service
```bat
nodalconnect stop
```
Uninstall the service
```bat
nodalconnect uninstall
```
<img width="848" height="222" alt="Screenshot 2026-07-27 075844" src="https://github.com/user-attachments/assets/e0a80e55-c229-4d5e-a035-543774fe085a" />

## Prepare the installation directory
Create a new folder to hold the old files temporarily.

Move the old JAR file into old/.

Move any log or archive files that are directly under nodalConnect/ into old/.

```
nodalConnect/
├── jdk-17-jre/
├── Logs/
|   ├── app/
|   └── service/
├── old/
|   ├── nodalConnect.jar
|   ├── ***.gz
|   └── ***.log
├── application-local.properties
├── jdata-meta.db
├── nodalConnect.exe
└── nodalConnect.xml
```
