# OpsgenieNotificationIntegrationValidateIn

An Opsgenie API key to check before saving it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**api_key** | **str** | The API key to check, shaped like a UUID. Not stored. | 
**region** | [**OpsgenieRegion**](OpsgenieRegion.md) | The Opsgenie region to check the key in. | 

## Example

```python
from pycarlo2.models.opsgenie_notification_integration_validate_in import OpsgenieNotificationIntegrationValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of OpsgenieNotificationIntegrationValidateIn from a JSON string
opsgenie_notification_integration_validate_in_instance = OpsgenieNotificationIntegrationValidateIn.from_json(json)
# print the JSON string representation of the object
print(OpsgenieNotificationIntegrationValidateIn.to_json())

# convert the object into a dict
opsgenie_notification_integration_validate_in_dict = opsgenie_notification_integration_validate_in_instance.to_dict()
# create an instance of OpsgenieNotificationIntegrationValidateIn from a dict
opsgenie_notification_integration_validate_in_from_dict = OpsgenieNotificationIntegrationValidateIn.from_dict(opsgenie_notification_integration_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


