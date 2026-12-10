# SlackNotificationSettingsOut

How alerts behave in a Slack workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reply_warning** | **bool** | Whether replies in an alert&#39;s thread carry a privacy warning. | 
**broadcast_updates** | **bool** | Whether updates posted in an alert&#39;s thread are also sent to the channel. | 

## Example

```python
from pycarlo2.models.slack_notification_settings_out import SlackNotificationSettingsOut

# TODO update the JSON string below
json = "{}"
# create an instance of SlackNotificationSettingsOut from a JSON string
slack_notification_settings_out_instance = SlackNotificationSettingsOut.from_json(json)
# print the JSON string representation of the object
print(SlackNotificationSettingsOut.to_json())

# convert the object into a dict
slack_notification_settings_out_dict = slack_notification_settings_out_instance.to_dict()
# create an instance of SlackNotificationSettingsOut from a dict
slack_notification_settings_out_from_dict = SlackNotificationSettingsOut.from_dict(slack_notification_settings_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


