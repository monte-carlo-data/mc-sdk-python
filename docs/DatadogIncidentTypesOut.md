# DatadogIncidentTypesOut

A list of `DatadogIncidentTypeOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[DatadogIncidentTypeOut]**](DatadogIncidentTypeOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.datadog_incident_types_out import DatadogIncidentTypesOut

# TODO update the JSON string below
json = "{}"
# create an instance of DatadogIncidentTypesOut from a JSON string
datadog_incident_types_out_instance = DatadogIncidentTypesOut.from_json(json)
# print the JSON string representation of the object
print(DatadogIncidentTypesOut.to_json())

# convert the object into a dict
datadog_incident_types_out_dict = datadog_incident_types_out_instance.to_dict()
# create an instance of DatadogIncidentTypesOut from a dict
datadog_incident_types_out_from_dict = DatadogIncidentTypesOut.from_dict(datadog_incident_types_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


