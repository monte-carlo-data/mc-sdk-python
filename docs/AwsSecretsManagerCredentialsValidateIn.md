# AwsSecretsManagerCredentialsValidateIn

Candidate AWS Secrets Manager credentials to validate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deployment_id** | **UUID** | Deployment that runs the validations. It has to be one &#x60;GET /deployments&#x60; lists, and it has to be able to reach the system the credentials are for. | 
**connection_type** | **str** | What the credentials are for, hyphenated, such as &#x60;snowflake&#x60; or &#x60;bigquery&#x60;. Decides which checks run. | 
**bq_project_id** | **str** | BigQuery project the connection reads from. Only for a BigQuery connection. | [optional] 
**sql_warehouse_id** | **str** | Databricks SQL warehouse the connection runs queries on. Required for a &#x60;databricks-sql-warehouse&#x60; or &#x60;databricks-metastore-sql-warehouse&#x60; connection. | [optional] 
**catalog** | **str** | Data catalog to query, for an &#x60;athena&#x60; or &#x60;presto&#x60; connection. Omit it to use the default, &#x60;AwsDataCatalog&#x60; for Athena. | [optional] 
**workgroup** | **str** | Athena workgroup to run queries in. Only for an &#x60;athena&#x60; connection. Omit it to use the &#x60;primary&#x60; workgroup. | [optional] 
**aws_secret** | **str** | Name or ARN of the AWS Secrets Manager secret holding the connection&#39;s credentials. | 
**aws_region** | **str** | AWS region of the secret. Omit it to use the deployment&#39;s own region. | [optional] 
**assumable_role** | **str** | ARN of a role the deployment assumes to read the secret. Omit it to read as itself. | [optional] 
**external_id** | **str** | External id the assumed role&#39;s trust policy requires, if it requires one. | [optional] 

## Example

```python
from pycarlo2.models.aws_secrets_manager_credentials_validate_in import AwsSecretsManagerCredentialsValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of AwsSecretsManagerCredentialsValidateIn from a JSON string
aws_secrets_manager_credentials_validate_in_instance = AwsSecretsManagerCredentialsValidateIn.from_json(json)
# print the JSON string representation of the object
print(AwsSecretsManagerCredentialsValidateIn.to_json())

# convert the object into a dict
aws_secrets_manager_credentials_validate_in_dict = aws_secrets_manager_credentials_validate_in_instance.to_dict()
# create an instance of AwsSecretsManagerCredentialsValidateIn from a dict
aws_secrets_manager_credentials_validate_in_from_dict = AwsSecretsManagerCredentialsValidateIn.from_dict(aws_secrets_manager_credentials_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


