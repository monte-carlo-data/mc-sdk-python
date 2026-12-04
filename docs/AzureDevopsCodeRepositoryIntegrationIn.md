# AzureDevopsCodeRepositoryIntegrationIn

What to connect an Azure DevOps organization with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization** | **str** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. | 
**personal_access_token** | **str** | An Azure DevOps personal access token with access to the organization. Printable ASCII characters only, with no spaces. Stored by Monte Carlo and never returned. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. Left out, it has none. | [optional] 

## Example

```python
from pycarlo2.models.azure_devops_code_repository_integration_in import AzureDevopsCodeRepositoryIntegrationIn

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsCodeRepositoryIntegrationIn from a JSON string
azure_devops_code_repository_integration_in_instance = AzureDevopsCodeRepositoryIntegrationIn.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsCodeRepositoryIntegrationIn.to_json())

# convert the object into a dict
azure_devops_code_repository_integration_in_dict = azure_devops_code_repository_integration_in_instance.to_dict()
# create an instance of AzureDevopsCodeRepositoryIntegrationIn from a dict
azure_devops_code_repository_integration_in_from_dict = AzureDevopsCodeRepositoryIntegrationIn.from_dict(azure_devops_code_repository_integration_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


