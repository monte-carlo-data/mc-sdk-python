# WebexNotificationIntegrationIn

What to connect a Webex bot with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. It does not need to be unique. | 
**bot_token** | **str** | The access token of the Webex bot that posts the alerts. Printable ASCII characters only, with no spaces. Stored by Monte Carlo and never returned. | 

## Example

```python
from pycarlo2.models.webex_notification_integration_in import WebexNotificationIntegrationIn

# TODO update the JSON string below
json = "{}"
# create an instance of WebexNotificationIntegrationIn from a JSON string
webex_notification_integration_in_instance = WebexNotificationIntegrationIn.from_json(json)
# print the JSON string representation of the object
print(WebexNotificationIntegrationIn.to_json())

# convert the object into a dict
webex_notification_integration_in_dict = webex_notification_integration_in_instance.to_dict()
# create an instance of WebexNotificationIntegrationIn from a dict
webex_notification_integration_in_from_dict = WebexNotificationIntegrationIn.from_dict(webex_notification_integration_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


