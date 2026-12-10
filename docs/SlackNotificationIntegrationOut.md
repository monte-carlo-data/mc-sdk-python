# SlackNotificationIntegrationOut

A Slack workspace Monte Carlo's alerting app is installed in. It is connected in the app, and a reinstall gives it a new id.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The workspace name. Null when Slack never sent one. Read-only. | 
**status** | [**NotificationIntegrationStatus**](NotificationIntegrationStatus.md) | Whether the integration can deliver alerts. | 
**channel_count** | **int** | How many notification channels deliver alerts through the integration, including channels that belong to no audience. | 
**team_id** | **str** | The Slack workspace id, such as &#x60;T0123ABCD&#x60;. Null for an app installed across a whole Enterprise Grid organization. | 
**enterprise_id** | **str** | The Enterprise Grid organization id. Null outside Enterprise Grid. | 
**health** | **str** | &#x60;OK&#x60;, or the reason Slack gave when the app&#39;s access stopped working. | 
**created_by** | **str** | The user who connected the workspace. | 
**created_time** | **datetime** | When the workspace was connected. | 

## Example

```python
from pycarlo2.models.slack_notification_integration_out import SlackNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of SlackNotificationIntegrationOut from a JSON string
slack_notification_integration_out_instance = SlackNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(SlackNotificationIntegrationOut.to_json())

# convert the object into a dict
slack_notification_integration_out_dict = slack_notification_integration_out_instance.to_dict()
# create an instance of SlackNotificationIntegrationOut from a dict
slack_notification_integration_out_from_dict = SlackNotificationIntegrationOut.from_dict(slack_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


