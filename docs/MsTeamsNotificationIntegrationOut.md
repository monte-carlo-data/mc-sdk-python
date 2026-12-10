# MsTeamsNotificationIntegrationOut

A Microsoft Teams team Monte Carlo's app is linked to. It is linked from Teams.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The team name. Read-only. | 
**status** | [**NotificationIntegrationStatus**](NotificationIntegrationStatus.md) | Whether the integration can deliver alerts. | 
**channel_count** | **int** | How many notification channels deliver alerts through the integration, including channels that belong to no audience. | 
**team_id** | **str** | The Microsoft Teams team id. | 
**created_time** | **datetime** | When the team was linked. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.ms_teams_notification_integration_out import MsTeamsNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of MsTeamsNotificationIntegrationOut from a JSON string
ms_teams_notification_integration_out_instance = MsTeamsNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(MsTeamsNotificationIntegrationOut.to_json())

# convert the object into a dict
ms_teams_notification_integration_out_dict = ms_teams_notification_integration_out_instance.to_dict()
# create an instance of MsTeamsNotificationIntegrationOut from a dict
ms_teams_notification_integration_out_from_dict = MsTeamsNotificationIntegrationOut.from_dict(ms_teams_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


