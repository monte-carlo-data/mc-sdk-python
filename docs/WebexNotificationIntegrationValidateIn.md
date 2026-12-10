# WebexNotificationIntegrationValidateIn

A Webex bot token to check before saving it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**bot_token** | **str** | The bot access token to check. Printable ASCII characters only, with no spaces. Not stored. | 

## Example

```python
from pycarlo2.models.webex_notification_integration_validate_in import WebexNotificationIntegrationValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of WebexNotificationIntegrationValidateIn from a JSON string
webex_notification_integration_validate_in_instance = WebexNotificationIntegrationValidateIn.from_json(json)
# print the JSON string representation of the object
print(WebexNotificationIntegrationValidateIn.to_json())

# convert the object into a dict
webex_notification_integration_validate_in_dict = webex_notification_integration_validate_in_instance.to_dict()
# create an instance of WebexNotificationIntegrationValidateIn from a dict
webex_notification_integration_validate_in_from_dict = WebexNotificationIntegrationValidateIn.from_dict(webex_notification_integration_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


