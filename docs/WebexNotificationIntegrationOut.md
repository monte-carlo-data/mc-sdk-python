# WebexNotificationIntegrationOut

A Webex bot Monte Carlo posts alerts to Webex rooms with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. | 
**created_by** | **str** | Email of the person who added the integration. Null when that is not recorded, or the user no longer exists. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_by** | **str** | Email of the person who last changed the integration. Null when that is not recorded, or the user no longer exists. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.webex_notification_integration_out import WebexNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of WebexNotificationIntegrationOut from a JSON string
webex_notification_integration_out_instance = WebexNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(WebexNotificationIntegrationOut.to_json())

# convert the object into a dict
webex_notification_integration_out_dict = webex_notification_integration_out_instance.to_dict()
# create an instance of WebexNotificationIntegrationOut from a dict
webex_notification_integration_out_from_dict = WebexNotificationIntegrationOut.from_dict(webex_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


