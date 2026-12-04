# AzureDevopsCodeRepositoryIntegrationPatch

Details to change on an Azure DevOps integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. Null clears it. | [optional] 
**personal_access_token** | **str** | A new personal access token, which replaces the integration&#39;s credentials. Printable ASCII characters only, with no spaces. An integration connected with OAuth switches to the token. Sending the token it already uses changes nothing. Left out, the credentials are kept. Never returned. | [optional] 

## Example

```python
from pycarlo2.models.azure_devops_code_repository_integration_patch import AzureDevopsCodeRepositoryIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsCodeRepositoryIntegrationPatch from a JSON string
azure_devops_code_repository_integration_patch_instance = AzureDevopsCodeRepositoryIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsCodeRepositoryIntegrationPatch.to_json())

# convert the object into a dict
azure_devops_code_repository_integration_patch_dict = azure_devops_code_repository_integration_patch_instance.to_dict()
# create an instance of AzureDevopsCodeRepositoryIntegrationPatch from a dict
azure_devops_code_repository_integration_patch_from_dict = AzureDevopsCodeRepositoryIntegrationPatch.from_dict(azure_devops_code_repository_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


