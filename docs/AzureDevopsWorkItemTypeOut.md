# AzureDevopsWorkItemTypeOut

A work item type in an Azure DevOps project, such as Bug or Task.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The work item type&#39;s name. | 

## Example

```python
from pycarlo2.models.azure_devops_work_item_type_out import AzureDevopsWorkItemTypeOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsWorkItemTypeOut from a JSON string
azure_devops_work_item_type_out_instance = AzureDevopsWorkItemTypeOut.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsWorkItemTypeOut.to_json())

# convert the object into a dict
azure_devops_work_item_type_out_dict = azure_devops_work_item_type_out_instance.to_dict()
# create an instance of AzureDevopsWorkItemTypeOut from a dict
azure_devops_work_item_type_out_from_dict = AzureDevopsWorkItemTypeOut.from_dict(azure_devops_work_item_type_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


