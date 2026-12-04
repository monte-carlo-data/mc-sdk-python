# AzureDevopsCodeRepositorySettingsPatch

Settings to change on an Azure DevOps integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project_ids** | **List[str]** | Azure DevOps projects whose every repository is selected. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. | [optional] 
**repositories** | **List[str]** | Azure DevOps repositories selected one by one, as &#x60;&lt;project id&gt;/&lt;repository id&gt;&#x60;. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. | [optional] 

## Example

```python
from pycarlo2.models.azure_devops_code_repository_settings_patch import AzureDevopsCodeRepositorySettingsPatch

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsCodeRepositorySettingsPatch from a JSON string
azure_devops_code_repository_settings_patch_instance = AzureDevopsCodeRepositorySettingsPatch.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsCodeRepositorySettingsPatch.to_json())

# convert the object into a dict
azure_devops_code_repository_settings_patch_dict = azure_devops_code_repository_settings_patch_instance.to_dict()
# create an instance of AzureDevopsCodeRepositorySettingsPatch from a dict
azure_devops_code_repository_settings_patch_from_dict = AzureDevopsCodeRepositorySettingsPatch.from_dict(azure_devops_code_repository_settings_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


