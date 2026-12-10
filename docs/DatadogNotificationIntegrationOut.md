# DatadogNotificationIntegrationOut

A Datadog account Monte Carlo creates incidents in. Its keys are never returned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**site** | **str** | Your Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;datadoghq.eu&#x60; or &#x60;us5.datadoghq.com&#x60;. | 
**default_incident_fields** | **str** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Null when none are set. | 
**default_incident_type_id** | **str** | The id of the Datadog incident type Monte Carlo gives the incidents it creates. Null uses Datadog&#39;s default type. | 
**created_by** | **str** | Email of the person who added the integration. Null when unknown. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_by** | **str** | Email of the person who last changed the integration. Null when unknown. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.datadog_notification_integration_out import DatadogNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of DatadogNotificationIntegrationOut from a JSON string
datadog_notification_integration_out_instance = DatadogNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(DatadogNotificationIntegrationOut.to_json())

# convert the object into a dict
datadog_notification_integration_out_dict = datadog_notification_integration_out_instance.to_dict()
# create an instance of DatadogNotificationIntegrationOut from a dict
datadog_notification_integration_out_from_dict = DatadogNotificationIntegrationOut.from_dict(datadog_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


