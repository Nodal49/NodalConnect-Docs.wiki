# API Key Management

The **API Keys** page is used to configure the API Keys that clients can use to access NodalConnect.

![NodalConnect API Keys Page](images/api-keys/api-keys-main.png)

API Keys are used to Authenticate/Authorize inbound requests to NodalConnect.

## Actions

| Action | Description |
|---|---|
| [**Generate New Key**](#create-new-api-key) | Opens the page for creating new keys. |
| [**Edit**](#edit-api-key) | Opens the Edit page for the key. |
| **Deactivate/Activate** | Disables an active key or Activates a disabled key. |
| **Delete** | Deletes the key. |

## Create New API Key

Select **Generate New Key** in the upper-right corner of the page.<br>
This will open the `New API Key` window.

![New API Key Page](images/api-keys/new-api-key.png)

Fill in the details in the fields.
- Key name must be unique.
- Expiration date is optional.

| Field | Description |
|---|---|
| **Key Name** | Enter a unique name that can identify the API client. |
| **Expiration Date** | `Optional` Enter an expiry date. |
| **Executable Permissions** | Check to allow all, or uncheck to choose executables individually. |
| **Admin Privileges** | Check to give client access to executable management API. |
| **Generate Key** | Press this button to receive the generated key. |

> [!WARNING]
> Admin privileges grant the client CRUD operations on the executables, this should be treated as equivalent to Web UI access.
> Do not give admin privileges to 3rd parties.

![New API Key Success Page](images/api-keys/new-api-key-success.png)

> [!NOTE]
> This is the only time the entire API key will be visible.

Save the key in a secure place, then navigate back.

## Edit API Key

This will allow you to modify:
- Key Name
- Expiration Date
- Executable Permissions
- Admin Privileges
