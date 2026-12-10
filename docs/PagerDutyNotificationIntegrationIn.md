# PagerDutyNotificationIntegrationIn

What to connect a PagerDuty service with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. It does not need to be unique. | 
**routing_key** | **str** | The routing key of the service&#39;s Events API v2 integration, or of an Event Orchestration: 32 letters and digits. No other integration in your account may use it. Stored by Monte Carlo and never returned. | 
**webhook_enabled** | **bool** | Whether Monte Carlo applies incident updates that PagerDuty sends to the integration&#39;s &#x60;webhook_url&#x60;. | [optional] [default to False]
**webhook_secret** | **str** | The secret of the PagerDuty webhook subscription, for checking the signature of its events. Stored by Monte Carlo and never returned. | [optional] 

## Example

```python
from pycarlo2.models.pager_duty_notification_integration_in import PagerDutyNotificationIntegrationIn

# TODO update the JSON string below
json = "{}"
# create an instance of PagerDutyNotificationIntegrationIn from a JSON string
pager_duty_notification_integration_in_instance = PagerDutyNotificationIntegrationIn.from_json(json)
# print the JSON string representation of the object
print(PagerDutyNotificationIntegrationIn.to_json())

# convert the object into a dict
pager_duty_notification_integration_in_dict = pager_duty_notification_integration_in_instance.to_dict()
# create an instance of PagerDutyNotificationIntegrationIn from a dict
pager_duty_notification_integration_in_from_dict = PagerDutyNotificationIntegrationIn.from_dict(pager_duty_notification_integration_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


