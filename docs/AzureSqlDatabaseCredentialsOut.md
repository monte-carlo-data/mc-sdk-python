# AzureSqlDatabaseCredentialsOut

Azure SQL Database credentials Monte Carlo stores. The password is never returned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the credentials. | 
**connection_type** | **str** | The connection type the credentials are for, such as &#x60;snowflake&#x60;. Fixed once created. | 
**storage_type** | [**CredentialsStorageType**](CredentialsStorageType.md) | Where the secret lives. Fixed once created. | 
**created_time** | **datetime** | When the credentials were created. | 
**host** | **str** | Hostname of the database endpoint. | 
**port** | **int** | Port the database listens on. | 
**db_name** | **str** | Database to connect to. | 
**user** | **str** | SQL login Monte Carlo signs in as, for &#x60;sql&#x60;. Null for &#x60;managed_identity&#x60;. | 
**auth_mode** | [**AzureSqlDatabaseAuthMode**](AzureSqlDatabaseAuthMode.md) | How Monte Carlo signs in. &#x60;sql&#x60; takes &#x60;user&#x60; and &#x60;password&#x60;. &#x60;managed_identity&#x60; signs in as the Azure managed identity of the deployment&#39;s collection agent, which must run in Azure. It takes no secret, and an optional &#x60;identity_client_id&#x60;. Its &#x60;host&#x60; must end in &#x60;.database.windows.net&#x60;, &#x60;.database.usgovcloudapi.net&#x60; or &#x60;.database.chinacloudapi.cn&#x60;. | 
**identity_client_id** | **str** | Client ID of the user-assigned managed identity Monte Carlo signs in as, for &#x60;managed_identity&#x60;. Leave it out to sign in as the agent&#39;s system-assigned identity. Null when none is set. | 

## Example

```python
from pycarlo2.models.azure_sql_database_credentials_out import AzureSqlDatabaseCredentialsOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureSqlDatabaseCredentialsOut from a JSON string
azure_sql_database_credentials_out_instance = AzureSqlDatabaseCredentialsOut.from_json(json)
# print the JSON string representation of the object
print(AzureSqlDatabaseCredentialsOut.to_json())

# convert the object into a dict
azure_sql_database_credentials_out_dict = azure_sql_database_credentials_out_instance.to_dict()
# create an instance of AzureSqlDatabaseCredentialsOut from a dict
azure_sql_database_credentials_out_from_dict = AzureSqlDatabaseCredentialsOut.from_dict(azure_sql_database_credentials_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


