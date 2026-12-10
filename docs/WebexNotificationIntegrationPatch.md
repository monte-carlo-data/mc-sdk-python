# WebexNotificationIntegrationPatch

Details to change on a Webex integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**bot_token** | **str** | A new bot access token, which replaces the stored one. Printable ASCII characters only, with no spaces. Left out or null, the stored token is kept. Never returned. | [optional] 

## Example

```python
from pycarlo2.models.webex_notification_integration_patch import WebexNotificationIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of WebexNotificationIntegrationPatch from a JSON string
webex_notification_integration_patch_instance = WebexNotificationIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(WebexNotificationIntegrationPatch.to_json())

# convert the object into a dict
webex_notification_integration_patch_dict = webex_notification_integration_patch_instance.to_dict()
# create an instance of WebexNotificationIntegrationPatch from a dict
webex_notification_integration_patch_from_dict = WebexNotificationIntegrationPatch.from_dict(webex_notification_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


