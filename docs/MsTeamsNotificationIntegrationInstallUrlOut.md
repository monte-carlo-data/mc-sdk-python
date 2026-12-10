# MsTeamsNotificationIntegrationInstallUrlOut

Where to add Monte Carlo's app to a Microsoft Teams team.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Open this address to add the app to a team in Microsoft Teams. The app then shows a security code in the team. Enter that code in the Monte Carlo app to link the team to your account. | 

## Example

```python
from pycarlo2.models.ms_teams_notification_integration_install_url_out import MsTeamsNotificationIntegrationInstallUrlOut

# TODO update the JSON string below
json = "{}"
# create an instance of MsTeamsNotificationIntegrationInstallUrlOut from a JSON string
ms_teams_notification_integration_install_url_out_instance = MsTeamsNotificationIntegrationInstallUrlOut.from_json(json)
# print the JSON string representation of the object
print(MsTeamsNotificationIntegrationInstallUrlOut.to_json())

# convert the object into a dict
ms_teams_notification_integration_install_url_out_dict = ms_teams_notification_integration_install_url_out_instance.to_dict()
# create an instance of MsTeamsNotificationIntegrationInstallUrlOut from a dict
ms_teams_notification_integration_install_url_out_from_dict = MsTeamsNotificationIntegrationInstallUrlOut.from_dict(ms_teams_notification_integration_install_url_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


