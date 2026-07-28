# Executables Management

The **Executables** page is used to configure the Executables that clients can run through NodalConnect.

![NodalConnect Executables page](images/executables/executables-main.png)

An executable can call a stored procedure or run a SQL `SELECT` query.

> [!IMPORTANT]
> Changes made on this page affect API clients using the executable. Executables should only be managed by authorized administrators.

## Actions

| Action | Description |
|---|---|
| [**New Executable**](#create-new-executable) | Opens the page for creating new Executables. |
| [**Filter**](#search-for-executables) | Filters the grid using the search fields. |
| **Clear** | Clears the filter. |
| **Edit** | Opens the Edit page for the Executable. |
| **Copy** | Creates a copy of the Executable. |
| [**API**](#api-samples) | Opens the sample window with and example request/response. |
| **Delete** | Deletes the Executable. |

> [!WARNING]
> Deleting an executable may cause existing API integrations to fail. Confirm that it is no longer being used before deleting it.

## Search for Executables

![Filter Executables](images/executables/executables-filter.png)

Enter search criteria and use the drop-downs then select `Filter`.

Select `Clear` to remove all filters and display the complete list.

## Create New Executable

Select **New Executable** in the upper-right corner of the page.<br>
This will open the `New Executable` window.

![New Executable Page](images/executables/new-executable-main-fields.png)

Fill in the details in the fields.
- Input Parameters must be entered.
- Result columns are optional.

<!--
| Field | Description |
|---|---|
| **Name** | Enter a unique name that will be used to call this executable |
| **Executable type** | Select SQL Query or Stored procedure from the dropdown. |
| **Procedure Name** | Name of the stored procedure to be used. Visible when type = `Stored Procedure`. |
| **SQL Query** | Type in the query to be used (Only Select statements are allowed for SQL Query types). Visible when type = `SQL Query`. |
| **Active** | Set to True to allow this executable to be called. |
| **Description** | Short free form description. |
| **Target Database** | Select the database to execute this against, the default will be used if not specified. |
| **Max Batch Size** | Allows batch executions. The request body will be different from non batch types. |
| [**Parameter Definitions**](#parameter-definitions) | Edit input parameters (auto detect with `Detect Parameters` button). |
| [**Result Columns**](#result-columns) | Result Columns that will be in response (auto detect with `Detect from Database` button). |
| [**Sample API Request**](#api-samples) | Shows the expected request and response bodies. |
 | **Detect parameters** | Automatically detect and build Parameter Definitions from Query or Procedure. | -->

| Field | Description |
|---|---|
| **Name** | Enter a unique name that API clients will use to call the executable. |
| **Executable Type** | Select **SQL Query** or **Stored Procedure**. |
| **Procedure Name** | Enter the stored procedure name. This field is visible when the executable type is **Stored Procedure**. |
| **SQL Query** | Enter the query to run. Only `SELECT` statements are permitted. This field is visible when the executable type is **SQL Query**. |
| **Active** | Set to `true` to allow the executable to be called. |
| **Description** | Enter a brief description of the executable's purpose. |
| **Target Database** | Select the database connection used by the executable. The default connection is used when no target is selected. |
| **Max Batch Size** | Sets the maximum number of requests that can be included in one batch. Enabling batching changes the request and response formats. |
| [**Parameter Definitions**](#parameter-definitions) | Configures parameters. Parameters can be detected using **Detect Parameters**. |
| [**Result Columns**](#result-columns) | Describes columns returned in the result set. Columns can be detected using **Detect from Database**. |
| [**Sample API Request**](#api-samples) | Displays example request and response bodies for the executable. |


## Parameter Definitions

Parameter definitions allow NodalConnect to validate incoming requests before sending them to the database.

They can be automatically added by using the **Detect Parameters** button, or manually added.

![Parameter Definition Fields](images/executables/parameter-definitions.png)

| Field | Description |
|---|---|
| **Parameter Name** | Must match the parameter name used by the SQL query or stored procedure. |
| [**Type**](#data-types) | Specifies the expected data type. |
| **Mode** | Specifies whether the parameter is `IN`, `OUT`, or `INOUT`. |
| **Max Length** | Sets the maximum permitted length for a `STRING` parameter. Values that exceed this limit are rejected before the database is called. |
| **Required** | Determines whether the input must be included in the request. Requests missing a required value are rejected before the database is called. |

> [!NOTE]
> `OUT` parameters are returned by the executable and are not supplied as request inputs.

## Result Columns

Result-column definitions are optional, but they make the generated API examples more accurate and easier to understand.

When result columns are configured, the sample response shows the expected field names and data types.

Use **Detect from Database** to detect result columns automatically.

- For SQL queries, input parameters are replaced with `NULL` during detection.
- For stored procedures, NodalConnect opens a window requesting values for any required input parameters.

> [!WARNING]
> Detecting result columns requires NodalConnect to run the executable against the database.
>
> A stored procedure that inserts, updates, or deletes data may make permanent database changes during detection. Only use this feature with safe test values and an appropriate database environment.


![Result-Column Definition Fields](images/executables/result-column-definitions.png)

| Field | Description |
|---|---|
| **Column Name** | The name of the column returned in the result set. |
| [**Type**](#data-types) | The data type of the returned column. |

## API Samples

API samples can be viewed by selecting the **API** action or from the create and edit pages.

The sample window displays the expected request and response bodies for clients calling the executable.

For the most accurate samples, detect or manually configure both the parameter definitions and result columns.

![Single Request Sample](images/executables/api-sample-request-single.png)

### Standard Request
A basic Executable request body with no input parameters would look like this:

```json
{
  "name": "simpleExecutable",
  "inputs": {}
}
```

And the response body would look like this:

```json
{
  "executableCode": "simpleExecutable",
  "outParams": {},
  "rows": []
}
```

### Batched Request
**Enabling Batching changes the request/response format**

Request with batching enabled:

```json
{
  "name": "simpleExecutable",
  "inputs": [
    {},
    {}
  ]
}
```

Response with Batching:

```json
{
  "executableCode": "simpleExecutable",
  "totalRequests": 2,
  "successCount": 2,
  "failureCount": 0,
  "results": [
    {
      "index": 0,
      "success": true,
      "result": {
        "executableCode": "simpleExecutable",
        "outParams": {},
        "rows": []
      },
      "error": null
    },
    {
      "index": 1,
      "success": true,
      "result": {
        "executableCode": "simpleExecutable",
        "outParams": {},
        "rows": []
      },
      "error": null
    }
  ]
}
```

Each item in `inputs` represents one execution. 
Results are returned in the same order and include an `index` value identifying the corresponding input.

## Data Types

| Data Type | Description | Example
|---|---|---|
| **STRING** | Text. | ```{"param": "value"}``` |
| **INTEGER** | Whole Number. | ```{"param": 25}``` |
| **DECIMAL** | Decimal Number. | ```{"param": 25.135}``` |
| **DATE** | Date. | ```{"param": "2025-01-01"}``` |
| **TIMESTAMP** | Datetime, no zone. | ```{"param": "2025-01-01T12:00:00"}``` |
| **BOOLEAN** | True or False. | ```{"param": true}``` |

