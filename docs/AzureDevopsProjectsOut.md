# AzureDevopsProjectsOut

A list of `AzureDevopsProjectOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AzureDevopsProjectOut]**](AzureDevopsProjectOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.azure_devops_projects_out import AzureDevopsProjectsOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsProjectsOut from a JSON string
azure_devops_projects_out_instance = AzureDevopsProjectsOut.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsProjectsOut.to_json())

# convert the object into a dict
azure_devops_projects_out_dict = azure_devops_projects_out_instance.to_dict()
# create an instance of AzureDevopsProjectsOut from a dict
azure_devops_projects_out_from_dict = AzureDevopsProjectsOut.from_dict(azure_devops_projects_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


