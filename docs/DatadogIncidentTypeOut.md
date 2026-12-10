# DatadogIncidentTypeOut

An incident type configured in Datadog.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The incident type&#39;s id. Set it as &#x60;default_incident_type_id&#x60;. | 
**name** | **str** | The incident type&#39;s name. | 

## Example

```python
from pycarlo2.models.datadog_incident_type_out import DatadogIncidentTypeOut

# TODO update the JSON string below
json = "{}"
# create an instance of DatadogIncidentTypeOut from a JSON string
datadog_incident_type_out_instance = DatadogIncidentTypeOut.from_json(json)
# print the JSON string representation of the object
print(DatadogIncidentTypeOut.to_json())

# convert the object into a dict
datadog_incident_type_out_dict = datadog_incident_type_out_instance.to_dict()
# create an instance of DatadogIncidentTypeOut from a dict
datadog_incident_type_out_from_dict = DatadogIncidentTypeOut.from_dict(datadog_incident_type_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


