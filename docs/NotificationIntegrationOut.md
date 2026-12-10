# NotificationIntegrationOut

A connection between Monte Carlo and a tool alerts are delivered to, such as a Jira site, a PagerDuty service or a Slack workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**kind** | [**NotificationIntegrationKind**](NotificationIntegrationKind.md) | The tool the integration delivers alerts to. | 
**name** | **str** | The integration&#39;s name. For Slack and Microsoft Teams, the workspace or team name. Null when Slack never sent a workspace name. | 
**status** | [**NotificationIntegrationStatus**](NotificationIntegrationStatus.md) | Whether the integration can deliver alerts. | 
**is_browser_installed** | **bool** | True for Slack and Microsoft Teams, which are installed from the app in a browser. The API cannot create them. | 
**channel_count** | **int** | How many notification channels deliver alerts through the integration, including channels that belong to no audience. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. Null for Slack, which keeps no such time. | 

## Example

```python
from pycarlo2.models.notification_integration_out import NotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationIntegrationOut from a JSON string
notification_integration_out_instance = NotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(NotificationIntegrationOut.to_json())

# convert the object into a dict
notification_integration_out_dict = notification_integration_out_instance.to_dict()
# create an instance of NotificationIntegrationOut from a dict
notification_integration_out_from_dict = NotificationIntegrationOut.from_dict(notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


