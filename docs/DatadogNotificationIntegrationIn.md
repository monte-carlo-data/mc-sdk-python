# DatadogNotificationIntegrationIn

A Datadog account for Monte Carlo to create incidents in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**site** | **str** | Your Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;datadoghq.eu&#x60; or &#x60;us5.datadoghq.com&#x60;. | 
**api_key** | **str** | A Datadog API key. Stored by Monte Carlo and never returned. | 
**application_key** | **str** | A Datadog application key with the &#x60;user_access_read&#x60;, &#x60;incident_write&#x60;, &#x60;teams_read&#x60; and &#x60;apm_service_catalog_read&#x60; scopes. Stored by Monte Carlo and never returned. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**default_incident_fields** | **str** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Left out, none are set. | [optional] 
**default_incident_type_id** | **str** | The id of the Datadog incident type Monte Carlo gives the incidents it creates. Left out, Datadog&#39;s default type is used. | [optional] 

## Example

```python
from pycarlo2.models.datadog_notification_integration_in import DatadogNotificationIntegrationIn

# TODO update the JSON string below
json = "{}"
# create an instance of DatadogNotificationIntegrationIn from a JSON string
datadog_notification_integration_in_instance = DatadogNotificationIntegrationIn.from_json(json)
# print the JSON string representation of the object
print(DatadogNotificationIntegrationIn.to_json())

# convert the object into a dict
datadog_notification_integration_in_dict = datadog_notification_integration_in_instance.to_dict()
# create an instance of DatadogNotificationIntegrationIn from a dict
datadog_notification_integration_in_from_dict = DatadogNotificationIntegrationIn.from_dict(datadog_notification_integration_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


