# JiraProjectsOut

A list of `JiraProjectOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[JiraProjectOut]**](JiraProjectOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.jira_projects_out import JiraProjectsOut

# TODO update the JSON string below
json = "{}"
# create an instance of JiraProjectsOut from a JSON string
jira_projects_out_instance = JiraProjectsOut.from_json(json)
# print the JSON string representation of the object
print(JiraProjectsOut.to_json())

# convert the object into a dict
jira_projects_out_dict = jira_projects_out_instance.to_dict()
# create an instance of JiraProjectsOut from a dict
jira_projects_out_from_dict = JiraProjectsOut.from_dict(jira_projects_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


