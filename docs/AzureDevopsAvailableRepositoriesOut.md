# AzureDevopsAvailableRepositoriesOut

A list of `AzureDevopsAvailableRepositoryOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AzureDevopsAvailableRepositoryOut]**](AzureDevopsAvailableRepositoryOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.azure_devops_available_repositories_out import AzureDevopsAvailableRepositoriesOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsAvailableRepositoriesOut from a JSON string
azure_devops_available_repositories_out_instance = AzureDevopsAvailableRepositoriesOut.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsAvailableRepositoriesOut.to_json())

# convert the object into a dict
azure_devops_available_repositories_out_dict = azure_devops_available_repositories_out_instance.to_dict()
# create an instance of AzureDevopsAvailableRepositoriesOut from a dict
azure_devops_available_repositories_out_from_dict = AzureDevopsAvailableRepositoriesOut.from_dict(azure_devops_available_repositories_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


