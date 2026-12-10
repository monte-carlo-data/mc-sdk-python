# JiraIssueTypeOut

A type a ticket in the project can have.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The issue type&#39;s id. Set it as the &#x60;issuetype&#x60; id in &#x60;default_ticket_fields&#x60;. | 
**name** | **str** | The issue type&#39;s name, such as &#x60;Bug&#x60;. | 

## Example

```python
from pycarlo2.models.jira_issue_type_out import JiraIssueTypeOut

# TODO update the JSON string below
json = "{}"
# create an instance of JiraIssueTypeOut from a JSON string
jira_issue_type_out_instance = JiraIssueTypeOut.from_json(json)
# print the JSON string representation of the object
print(JiraIssueTypeOut.to_json())

# convert the object into a dict
jira_issue_type_out_dict = jira_issue_type_out_instance.to_dict()
# create an instance of JiraIssueTypeOut from a dict
jira_issue_type_out_from_dict = JiraIssueTypeOut.from_dict(jira_issue_type_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


