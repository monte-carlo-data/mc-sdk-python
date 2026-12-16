# PostgresCredentialsOut

PostgreSQL credentials Monte Carlo stores. The password is never returned.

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
**user** | **str** | Database user Monte Carlo logs in as. | 
**ssl_ca_data** | **str** | PEM text of the CA certificate the server&#39;s certificate is checked against. Null when none is set. | 
**ssl_disabled** | **bool** | Connect without TLS. Null when unset. | 
**ssl_verify_cert** | **bool** | Check the server&#39;s certificate against the CA. Null when unset. | 
**ssl_verify_identity** | **bool** | Check the certificate and that it names the host. Null when unset. | 
**ssl_skip_cert_verification** | **bool** | Encrypt the connection without checking the server&#39;s certificate. Null when unset. | 
**rds_proxy** | **bool** | Whether &#x60;host&#x60; is an Amazon RDS Proxy endpoint. Null when unset. | 
**auth_mode** | [**PostgresAuthMode**](PostgresAuthMode.md) | How Monte Carlo signs in. &#x60;password&#x60; takes &#x60;password&#x60;. &#x60;managed_identity&#x60; is for Azure Database for PostgreSQL: it signs in as the Azure managed identity of the deployment&#39;s collection agent, which must run in Azure. It takes no secret, and an optional &#x60;identity_client_id&#x60;. &#x60;user&#x60; is then the PostgreSQL role the identity signs in as. Its &#x60;host&#x60; must end in &#x60;.postgres.database.azure.com&#x60;, &#x60;.postgres.database.usgovcloudapi.net&#x60;, &#x60;.postgres.database.chinacloudapi.cn&#x60;, and it cannot be combined with &#x60;rds_proxy&#x60; or &#x60;ssl_disabled&#x60;. | 
**identity_client_id** | **str** | Client ID of the user-assigned managed identity Monte Carlo signs in as, for &#x60;managed_identity&#x60;. Leave it out to sign in as the agent&#39;s system-assigned identity. Null when none is set. | 

## Example

```python
from pycarlo2.models.postgres_credentials_out import PostgresCredentialsOut

# TODO update the JSON string below
json = "{}"
# create an instance of PostgresCredentialsOut from a JSON string
postgres_credentials_out_instance = PostgresCredentialsOut.from_json(json)
# print the JSON string representation of the object
print(PostgresCredentialsOut.to_json())

# convert the object into a dict
postgres_credentials_out_dict = postgres_credentials_out_instance.to_dict()
# create an instance of PostgresCredentialsOut from a dict
postgres_credentials_out_from_dict = PostgresCredentialsOut.from_dict(postgres_credentials_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


