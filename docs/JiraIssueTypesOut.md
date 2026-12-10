# JiraIssueTypesOut

A list of `JiraIssueTypeOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[JiraIssueTypeOut]**](JiraIssueTypeOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.jira_issue_types_out import JiraIssueTypesOut

# TODO update the JSON string below
json = "{}"
# create an instance of JiraIssueTypesOut from a JSON string
jira_issue_types_out_instance = JiraIssueTypesOut.from_json(json)
# print the JSON string representation of the object
print(JiraIssueTypesOut.to_json())

# convert the object into a dict
jira_issue_types_out_dict = jira_issue_types_out_instance.to_dict()
# create an instance of JiraIssueTypesOut from a dict
jira_issue_types_out_from_dict = JiraIssueTypesOut.from_dict(jira_issue_types_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


