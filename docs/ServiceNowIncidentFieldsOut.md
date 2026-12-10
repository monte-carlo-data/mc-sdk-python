# ServiceNowIncidentFieldsOut

A list of `ServiceNowIncidentFieldOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[ServiceNowIncidentFieldOut]**](ServiceNowIncidentFieldOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.service_now_incident_fields_out import ServiceNowIncidentFieldsOut

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceNowIncidentFieldsOut from a JSON string
service_now_incident_fields_out_instance = ServiceNowIncidentFieldsOut.from_json(json)
# print the JSON string representation of the object
print(ServiceNowIncidentFieldsOut.to_json())

# convert the object into a dict
service_now_incident_fields_out_dict = service_now_incident_fields_out_instance.to_dict()
# create an instance of ServiceNowIncidentFieldsOut from a dict
service_now_incident_fields_out_from_dict = ServiceNowIncidentFieldsOut.from_dict(service_now_incident_fields_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


