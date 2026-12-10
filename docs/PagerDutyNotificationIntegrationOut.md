# PagerDutyNotificationIntegrationOut

A PagerDuty service Monte Carlo sends alerts to through the Events API.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. | 
**webhook_enabled** | **bool** | Whether Monte Carlo applies incident updates that PagerDuty sends to &#x60;webhook_url&#x60;. | 
**webhook_url** | **str** | The address to set as the target of a PagerDuty webhook subscription. Anyone who has it can send events to the integration, so share it only with PagerDuty. | 
**webhook_secret_defined** | **bool** | Whether a secret is stored for checking the signature of webhook events. | 
**webhook_secret_mismatch** | **bool** | Whether the latest webhook event had a missing signature, or one that did not match the stored secret. Setting a new &#x60;webhook_secret&#x60; clears it. | 
**created_by** | **str** | Email of the person who added the integration. Null when that is not recorded, or the user no longer exists. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_by** | **str** | Email of the person who last changed the integration. Null when that is not recorded, or the user no longer exists. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.pager_duty_notification_integration_out import PagerDutyNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of PagerDutyNotificationIntegrationOut from a JSON string
pager_duty_notification_integration_out_instance = PagerDutyNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(PagerDutyNotificationIntegrationOut.to_json())

# convert the object into a dict
pager_duty_notification_integration_out_dict = pager_duty_notification_integration_out_instance.to_dict()
# create an instance of PagerDutyNotificationIntegrationOut from a dict
pager_duty_notification_integration_out_from_dict = PagerDutyNotificationIntegrationOut.from_dict(pager_duty_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


