# AzureDevopsCodeRepositorySettingsOut

The projects and repositories an Azure DevOps integration covers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_ids** | **List[str]** | Azure DevOps projects whose every repository is selected. Sorted. | 
**repositories** | **List[str]** | Azure DevOps repositories selected one by one, as &#x60;&lt;project id&gt;/&lt;repository id&gt;&#x60;. Sorted. | 

## Example

```python
from pycarlo2.models.azure_devops_code_repository_settings_out import AzureDevopsCodeRepositorySettingsOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsCodeRepositorySettingsOut from a JSON string
azure_devops_code_repository_settings_out_instance = AzureDevopsCodeRepositorySettingsOut.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsCodeRepositorySettingsOut.to_json())

# convert the object into a dict
azure_devops_code_repository_settings_out_dict = azure_devops_code_repository_settings_out_instance.to_dict()
# create an instance of AzureDevopsCodeRepositorySettingsOut from a dict
azure_devops_code_repository_settings_out_from_dict = AzureDevopsCodeRepositorySettingsOut.from_dict(azure_devops_code_repository_settings_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


