# AzureDevopsNotificationIntegrationValidateIn

An Azure DevOps organization and personal access token to check before saving them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**organization** | **str** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. | 
**personal_access_token** | **str** | The personal access token to check. Printable ASCII characters only, with no spaces. Not stored. | 

## Example

```python
from pycarlo2.models.azure_devops_notification_integration_validate_in import AzureDevopsNotificationIntegrationValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsNotificationIntegrationValidateIn from a JSON string
azure_devops_notification_integration_validate_in_instance = AzureDevopsNotificationIntegrationValidateIn.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsNotificationIntegrationValidateIn.to_json())

# convert the object into a dict
azure_devops_notification_integration_validate_in_dict = azure_devops_notification_integration_validate_in_instance.to_dict()
# create an instance of AzureDevopsNotificationIntegrationValidateIn from a dict
azure_devops_notification_integration_validate_in_from_dict = AzureDevopsNotificationIntegrationValidateIn.from_dict(azure_devops_notification_integration_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


