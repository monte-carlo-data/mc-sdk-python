# AuditLogObjectRefOut

An ID a call received, with the name of the argument that carried it.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The name of the argument that carried the ID. | 
**value** | **str** | The ID. | 

## Example

```python
from pycarlo2.models.audit_log_object_ref_out import AuditLogObjectRefOut

# TODO update the JSON string below
json = "{}"
# create an instance of AuditLogObjectRefOut from a JSON string
audit_log_object_ref_out_instance = AuditLogObjectRefOut.from_json(json)
# print the JSON string representation of the object
print(AuditLogObjectRefOut.to_json())

# convert the object into a dict
audit_log_object_ref_out_dict = audit_log_object_ref_out_instance.to_dict()
# create an instance of AuditLogObjectRefOut from a dict
audit_log_object_ref_out_from_dict = AuditLogObjectRefOut.from_dict(audit_log_object_ref_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


