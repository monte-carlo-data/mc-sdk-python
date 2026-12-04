# AzureDevopsAvailableRepositoryOut

An Azure DevOps repository the integration can see.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**repository** | **str** | The repository as &#x60;&lt;project id&gt;/&lt;repository id&gt;&#x60;, the form the settings&#39; &#x60;repositories&#x60; take. | 
**project_id** | **str** | The repository&#39;s project, in the form the settings&#39; &#x60;project_ids&#x60; take. | 
**project_name** | **str** | The project&#39;s name. | 
**name** | **str** | The repository&#39;s name. | 
**selected** | **bool** | Whether the repository is in the settings&#39; &#x60;repositories&#x60;. | 
**project_selected** | **bool** | Whether the repository&#39;s project is in the settings&#39; &#x60;project_ids&#x60;. | 

## Example

```python
from pycarlo2.models.azure_devops_available_repository_out import AzureDevopsAvailableRepositoryOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsAvailableRepositoryOut from a JSON string
azure_devops_available_repository_out_instance = AzureDevopsAvailableRepositoryOut.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsAvailableRepositoryOut.to_json())

# convert the object into a dict
azure_devops_available_repository_out_dict = azure_devops_available_repository_out_instance.to_dict()
# create an instance of AzureDevopsAvailableRepositoryOut from a dict
azure_devops_available_repository_out_from_dict = AzureDevopsAvailableRepositoryOut.from_dict(azure_devops_available_repository_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


