# JiraProjectOut

A Jira project the integration's user can see.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The project&#39;s id. Set it as the &#x60;project&#x60; id in &#x60;default_ticket_fields&#x60;, and pass it to &#x60;list_jira_notification_integration_issue_types&#x60;. | 
**key** | **str** | The project&#39;s key, such as &#x60;PAY&#x60;. | 
**name** | **str** | The project&#39;s name. | 

## Example

```python
from pycarlo2.models.jira_project_out import JiraProjectOut

# TODO update the JSON string below
json = "{}"
# create an instance of JiraProjectOut from a JSON string
jira_project_out_instance = JiraProjectOut.from_json(json)
# print the JSON string representation of the object
print(JiraProjectOut.to_json())

# convert the object into a dict
jira_project_out_dict = jira_project_out_instance.to_dict()
# create an instance of JiraProjectOut from a dict
jira_project_out_from_dict = JiraProjectOut.from_dict(jira_project_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


