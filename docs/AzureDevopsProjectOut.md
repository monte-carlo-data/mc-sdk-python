# AzureDevopsProjectOut

An Azure DevOps project the integration can see.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The project&#39;s id. | 
**name** | **str** | The project&#39;s name. Pass it as &#x60;project&#x60; to list its work item types. | 

## Example

```python
from pycarlo2.models.azure_devops_project_out import AzureDevopsProjectOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsProjectOut from a JSON string
azure_devops_project_out_instance = AzureDevopsProjectOut.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsProjectOut.to_json())

# convert the object into a dict
azure_devops_project_out_dict = azure_devops_project_out_instance.to_dict()
# create an instance of AzureDevopsProjectOut from a dict
azure_devops_project_out_from_dict = AzureDevopsProjectOut.from_dict(azure_devops_project_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


