# ServiceNowIncidentFieldOut

An incident field Monte Carlo can fill in. Read-only fields are left out.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The field&#39;s name in ServiceNow. Use it as a key in &#x60;default_incident_fields&#x60;. | 
**name** | **str** | The field&#39;s label, such as &#x60;Assignment group&#x60;. | 

## Example

```python
from pycarlo2.models.service_now_incident_field_out import ServiceNowIncidentFieldOut

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceNowIncidentFieldOut from a JSON string
service_now_incident_field_out_instance = ServiceNowIncidentFieldOut.from_json(json)
# print the JSON string representation of the object
print(ServiceNowIncidentFieldOut.to_json())

# convert the object into a dict
service_now_incident_field_out_dict = service_now_incident_field_out_instance.to_dict()
# create an instance of ServiceNowIncidentFieldOut from a dict
service_now_incident_field_out_from_dict = ServiceNowIncidentFieldOut.from_dict(service_now_incident_field_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


