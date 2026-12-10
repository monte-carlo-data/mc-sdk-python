# PagerDutyNotificationIntegrationValidateIn

A PagerDuty routing key to check before saving it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**routing_key** | **str** | The Events API v2 or Event Orchestration routing key to check: 32 letters and digits. Not stored. | 

## Example

```python
from pycarlo2.models.pager_duty_notification_integration_validate_in import PagerDutyNotificationIntegrationValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of PagerDutyNotificationIntegrationValidateIn from a JSON string
pager_duty_notification_integration_validate_in_instance = PagerDutyNotificationIntegrationValidateIn.from_json(json)
# print the JSON string representation of the object
print(PagerDutyNotificationIntegrationValidateIn.to_json())

# convert the object into a dict
pager_duty_notification_integration_validate_in_dict = pager_duty_notification_integration_validate_in_instance.to_dict()
# create an instance of PagerDutyNotificationIntegrationValidateIn from a dict
pager_duty_notification_integration_validate_in_from_dict = PagerDutyNotificationIntegrationValidateIn.from_dict(pager_duty_notification_integration_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


