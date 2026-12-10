# AzureDevopsWorkItemTypesOut

A list of `AzureDevopsWorkItemTypeOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AzureDevopsWorkItemTypeOut]**](AzureDevopsWorkItemTypeOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.azure_devops_work_item_types_out import AzureDevopsWorkItemTypesOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsWorkItemTypesOut from a JSON string
azure_devops_work_item_types_out_instance = AzureDevopsWorkItemTypesOut.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsWorkItemTypesOut.to_json())

# convert the object into a dict
azure_devops_work_item_types_out_dict = azure_devops_work_item_types_out_instance.to_dict()
# create an instance of AzureDevopsWorkItemTypesOut from a dict
azure_devops_work_item_types_out_from_dict = AzureDevopsWorkItemTypesOut.from_dict(azure_devops_work_item_types_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


