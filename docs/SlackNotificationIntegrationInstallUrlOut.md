# SlackNotificationIntegrationInstallUrlOut

Where to install Monte Carlo's alerting app in a Slack workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Open this address in a browser to install the app in a Slack workspace. The workspace is connected to the Monte Carlo account you are signed in to in that browser, and then appears as a Slack integration. The address works once, and expires. | 

## Example

```python
from pycarlo2.models.slack_notification_integration_install_url_out import SlackNotificationIntegrationInstallUrlOut

# TODO update the JSON string below
json = "{}"
# create an instance of SlackNotificationIntegrationInstallUrlOut from a JSON string
slack_notification_integration_install_url_out_instance = SlackNotificationIntegrationInstallUrlOut.from_json(json)
# print the JSON string representation of the object
print(SlackNotificationIntegrationInstallUrlOut.to_json())

# convert the object into a dict
slack_notification_integration_install_url_out_dict = slack_notification_integration_install_url_out_instance.to_dict()
# create an instance of SlackNotificationIntegrationInstallUrlOut from a dict
slack_notification_integration_install_url_out_from_dict = SlackNotificationIntegrationInstallUrlOut.from_dict(slack_notification_integration_install_url_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


