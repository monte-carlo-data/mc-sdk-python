# DatadogNotificationIntegrationPatch

Details to change on a Datadog integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | [optional] 
**site** | **str** | Your Datadog site, such as &#x60;datadoghq.com&#x60;, &#x60;datadoghq.eu&#x60; or &#x60;us5.datadoghq.com&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**api_key** | **str** | A Datadog API key. Send it with &#x60;application_key&#x60; to replace the stored keys. Left out or null, the stored keys are kept. Stored by Monte Carlo and never returned. | [optional] 
**application_key** | **str** | A Datadog application key with the &#x60;user_access_read&#x60;, &#x60;incident_write&#x60;, &#x60;teams_read&#x60; and &#x60;apm_service_catalog_read&#x60; scopes. Send it with &#x60;api_key&#x60; to replace the stored keys. Left out or null, the stored keys are kept. Stored by Monte Carlo and never returned. | [optional] 
**default_incident_fields** | **str** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Null clears them. | [optional] 
**default_incident_type_id** | **str** | The id of the Datadog incident type Monte Carlo gives the incidents it creates. Null uses Datadog&#39;s default type. | [optional] 

## Example

```python
from pycarlo2.models.datadog_notification_integration_patch import DatadogNotificationIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of DatadogNotificationIntegrationPatch from a JSON string
datadog_notification_integration_patch_instance = DatadogNotificationIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(DatadogNotificationIntegrationPatch.to_json())

# convert the object into a dict
datadog_notification_integration_patch_dict = datadog_notification_integration_patch_instance.to_dict()
# create an instance of DatadogNotificationIntegrationPatch from a dict
datadog_notification_integration_patch_from_dict = DatadogNotificationIntegrationPatch.from_dict(datadog_notification_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


