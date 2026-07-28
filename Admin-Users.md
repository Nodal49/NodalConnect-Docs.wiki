# Admin User Management

The **Admin Users** page is used to configure users that will access the NodalConnect web UI.

![NodalConnect Admin users Page](images/admin-users/admin-users-main.png)

## Actions

| Action | Description |
|---|---|
| [**Add User**](#create-new-admin-user) | Opens the page for adding admin users. |
| [**Edit**](#edit-admin-user) | Opens the Edit page for the user. |
| **Delete** | Deletes an admin user. |

## Create New Admin User

Select **Add User** in the upper-right corner of the page.<br>
This will open the `Add Admin User` window.

![New User Page](images/admin-users/new-admin-users.png)

| Fields | Description |
|---|---|
| **Username** | Username that the new admin will use to log in. |
| **Password** | Set the initial password for the new admin. |
| **Email** | `Optional` Enter the new admin's email. |
| [**Role**](#admin-roles) | Select **Admin** or **Super Admin**. |

## Edit Admin User

Allows you to change:
- Username
- Password
- Email
- [Role](#admin-roles)
- Account Enabled

## Admin Roles

Super Admins can manage other users and access all system settings.<br>
Admins can manage connections, executables, API keys, and view logs.

| Feature | Admin | Super Admin |
|---|---|---|
| **Dashboard** | :green_circle: | :green_circle: |
| **Database Connections** | :green_circle: | :green_circle: |
| **Executables** | :green_circle: | :green_circle: |
| **API Keys** | :green_circle: | :green_circle: |
| **Execution Logs** | :green_circle: | :green_circle: |
| **Audit Log** | :green_circle: | :green_circle: |
| **Log Settings** | :red_circle: | :green_circle: |
| **Cargo Spectre** | :green_circle: | :green_circle: |
| **Admin Users** | :red_circle: | :green_circle: |
| **License** | :red_circle: | :green_circle: |
| **Updates** | :red_circle: | :green_circle: |

