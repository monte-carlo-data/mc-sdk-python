# GitlabAvailableProjectsOut

A list of `GitlabAvailableProjectOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[GitlabAvailableProjectOut]**](GitlabAvailableProjectOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.gitlab_available_projects_out import GitlabAvailableProjectsOut

# TODO update the JSON string below
json = "{}"
# create an instance of GitlabAvailableProjectsOut from a JSON string
gitlab_available_projects_out_instance = GitlabAvailableProjectsOut.from_json(json)
# print the JSON string representation of the object
print(GitlabAvailableProjectsOut.to_json())

# convert the object into a dict
gitlab_available_projects_out_dict = gitlab_available_projects_out_instance.to_dict()
# create an instance of GitlabAvailableProjectsOut from a dict
gitlab_available_projects_out_from_dict = GitlabAvailableProjectsOut.from_dict(gitlab_available_projects_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


