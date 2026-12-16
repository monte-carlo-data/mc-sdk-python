# AzureSqlDatabaseCredentialsChangeValidateIn

A change to existing Azure SQL Database credentials to validate before it is made.  Takes the same fields as an update, with the same rules. The stored credentials are not changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deployment_id** | **UUID** | Deployment that runs the validations. It has to be one &#x60;GET /deployments&#x60; lists, and it has to be able to reach the system the credentials are for. | 
**host** | **str** | Hostname of the database endpoint. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**port** | **int** | Port the database listens on. | [optional] 
**db_name** | **str** | Database to connect to. | [optional] 
**user** | **str** | SQL login Monte Carlo signs in as, for &#x60;sql&#x60;. | [optional] 
**password** | **str** | New password of the database user. | [optional] 
**auth_mode** | [**AzureSqlDatabaseAuthMode**](AzureSqlDatabaseAuthMode.md) | How Monte Carlo signs in. &#x60;sql&#x60; takes &#x60;user&#x60; and &#x60;password&#x60;. &#x60;managed_identity&#x60; signs in as the Azure managed identity of the deployment&#39;s collection agent, which must run in Azure. It takes no secret, and an optional &#x60;identity_client_id&#x60;. Its &#x60;host&#x60; must end in &#x60;.database.windows.net&#x60;, &#x60;.database.usgovcloudapi.net&#x60; or &#x60;.database.chinacloudapi.cn&#x60;. | [optional] 
**identity_client_id** | **str** | Client ID of the user-assigned managed identity Monte Carlo signs in as, for &#x60;managed_identity&#x60;. Leave it out to sign in as the agent&#39;s system-assigned identity. | [optional] 

## Example

```python
from pycarlo2.models.azure_sql_database_credentials_change_validate_in import AzureSqlDatabaseCredentialsChangeValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of AzureSqlDatabaseCredentialsChangeValidateIn from a JSON string
azure_sql_database_credentials_change_validate_in_instance = AzureSqlDatabaseCredentialsChangeValidateIn.from_json(json)
# print the JSON string representation of the object
print(AzureSqlDatabaseCredentialsChangeValidateIn.to_json())

# convert the object into a dict
azure_sql_database_credentials_change_validate_in_dict = azure_sql_database_credentials_change_validate_in_instance.to_dict()
# create an instance of AzureSqlDatabaseCredentialsChangeValidateIn from a dict
azure_sql_database_credentials_change_validate_in_from_dict = AzureSqlDatabaseCredentialsChangeValidateIn.from_dict(azure_sql_database_credentials_change_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


