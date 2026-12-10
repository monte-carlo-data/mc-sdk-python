# PagerDutyNotificationIntegrationPatch

Details to change on a PagerDuty integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**routing_key** | **str** | A new Events API v2 or Event Orchestration routing key, which replaces the stored one. Notification channels that use the integration send with the new key. Left out or null, the stored key is kept. Never returned. | [optional] 
**webhook_enabled** | **bool** | Whether Monte Carlo applies incident updates that PagerDuty sends to &#x60;webhook_url&#x60;. Left out, the setting is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**webhook_secret** | **str** | A new webhook subscription secret, which replaces the stored one and clears &#x60;webhook_secret_mismatch&#x60;. Left out or null, the stored secret is kept. Never returned. | [optional] 

## Example

```python
from pycarlo2.models.pager_duty_notification_integration_patch import PagerDutyNotificationIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of PagerDutyNotificationIntegrationPatch from a JSON string
pager_duty_notification_integration_patch_instance = PagerDutyNotificationIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(PagerDutyNotificationIntegrationPatch.to_json())

# convert the object into a dict
pager_duty_notification_integration_patch_dict = pager_duty_notification_integration_patch_instance.to_dict()
# create an instance of PagerDutyNotificationIntegrationPatch from a dict
pager_duty_notification_integration_patch_from_dict = PagerDutyNotificationIntegrationPatch.from_dict(pager_duty_notification_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


