# NotificationIntegrationValidationOut

Whether the tool accepted the credentials. Nothing was saved.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ok** | **bool** | True when the tool accepted the credentials, or, for a tool that can&#39;t check them without an alert, when their format is right. | 
**code** | [**CredentialsCheckCode**](CredentialsCheckCode.md) | What the check found. Branch on this value, not on &#x60;message&#x60;. | 
**message** | **str** | What the check found, for a person to read. Its wording can change. The tool&#39;s own reply is not shown. | 

## Example

```python
from pycarlo2.models.notification_integration_validation_out import NotificationIntegrationValidationOut

# TODO update the JSON string below
json = "{}"
# create an instance of NotificationIntegrationValidationOut from a JSON string
notification_integration_validation_out_instance = NotificationIntegrationValidationOut.from_json(json)
# print the JSON string representation of the object
print(NotificationIntegrationValidationOut.to_json())

# convert the object into a dict
notification_integration_validation_out_dict = notification_integration_validation_out_instance.to_dict()
# create an instance of NotificationIntegrationValidationOut from a dict
notification_integration_validation_out_from_dict = NotificationIntegrationValidationOut.from_dict(notification_integration_validation_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


