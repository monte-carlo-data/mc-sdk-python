# SlackNotificationSettingsPatch

Settings to change on a Slack workspace. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**reply_warning** | **bool** | Whether replies in an alert&#39;s thread carry a privacy warning. Left out, it is kept. Null turns it off. | [optional] 
**broadcast_updates** | **bool** | Whether updates posted in an alert&#39;s thread are also sent to the channel. Left out, it is kept. Null turns it on. | [optional] 

## Example

```python
from pycarlo2.models.slack_notification_settings_patch import SlackNotificationSettingsPatch

# TODO update the JSON string below
json = "{}"
# create an instance of SlackNotificationSettingsPatch from a JSON string
slack_notification_settings_patch_instance = SlackNotificationSettingsPatch.from_json(json)
# print the JSON string representation of the object
print(SlackNotificationSettingsPatch.to_json())

# convert the object into a dict
slack_notification_settings_patch_dict = slack_notification_settings_patch_instance.to_dict()
# create an instance of SlackNotificationSettingsPatch from a dict
slack_notification_settings_patch_from_dict = SlackNotificationSettingsPatch.from_dict(slack_notification_settings_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


