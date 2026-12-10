# DatadogNotificationIntegrationValidateIn

Datadog keys to check, with their site, without saving them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site** | **str** | Your Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;datadoghq.eu&#x60; or &#x60;us5.datadoghq.com&#x60;. | 
**api_key** | **str** | A Datadog API key. Used for this check and not kept. | 
**application_key** | **str** | A Datadog application key with the &#x60;user_access_read&#x60;, &#x60;incident_write&#x60;, &#x60;teams_read&#x60; and &#x60;apm_service_catalog_read&#x60; scopes. Used for this check and not kept. | 

## Example

```python
from pycarlo2.models.datadog_notification_integration_validate_in import DatadogNotificationIntegrationValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of DatadogNotificationIntegrationValidateIn from a JSON string
datadog_notification_integration_validate_in_instance = DatadogNotificationIntegrationValidateIn.from_json(json)
# print the JSON string representation of the object
print(DatadogNotificationIntegrationValidateIn.to_json())

# convert the object into a dict
datadog_notification_integration_validate_in_dict = datadog_notification_integration_validate_in_instance.to_dict()
# create an instance of DatadogNotificationIntegrationValidateIn from a dict
datadog_notification_integration_validate_in_from_dict = DatadogNotificationIntegrationValidateIn.from_dict(datadog_notification_integration_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


