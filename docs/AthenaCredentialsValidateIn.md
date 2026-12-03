# AthenaCredentialsValidateIn

Candidate Athena credentials to validate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deployment_id** | **UUID** | Deployment that runs the validations. It has to be one &#x60;GET /deployments&#x60; lists, and it has to be able to reach the system the credentials are for. | 
**auth_type** | [**AwsAuthType**](AwsAuthType.md) | How the deployment authenticates to AWS. &#x60;iam_assume_role&#x60;, the default, assumes &#x60;assumable_role&#x60;. &#x60;iam&#x60; uses the collection agent&#39;s own AWS role, and needs a deployment with an AWS collection agent. Omit it for &#x60;iam_assume_role&#x60;. | [optional] 
**assumable_role** | **str** | ARN of the IAM role in your AWS account that the deployment assumes. Required with &#x60;iam_assume_role&#x60;, and refused with &#x60;iam&#x60;. | [optional] 
**external_id** | **str** | External id your role&#39;s trust policy requires, if it requires one. It is not the deployment&#39;s &#x60;aws_external_id&#x60;. Refused with &#x60;iam&#x60;. | [optional] 
**aws_region** | **str** | AWS region to call. Omit it to use the deployment&#39;s own region. | [optional] 
**catalog** | **str** | Athena data catalog to query. Omit it to use &#x60;AwsDataCatalog&#x60;. | [optional] 
**workgroup** | **str** | Athena workgroup to run queries in. Omit it to use the &#x60;primary&#x60; workgroup. The role needs permission to start queries in it. | [optional] 

## Example

```python
from pycarlo2.models.athena_credentials_validate_in import AthenaCredentialsValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of AthenaCredentialsValidateIn from a JSON string
athena_credentials_validate_in_instance = AthenaCredentialsValidateIn.from_json(json)
# print the JSON string representation of the object
print(AthenaCredentialsValidateIn.to_json())

# convert the object into a dict
athena_credentials_validate_in_dict = athena_credentials_validate_in_instance.to_dict()
# create an instance of AthenaCredentialsValidateIn from a dict
athena_credentials_validate_in_from_dict = AthenaCredentialsValidateIn.from_dict(athena_credentials_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


