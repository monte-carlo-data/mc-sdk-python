# AzureDevopsNotificationIntegrationIn

What to connect an Azure DevOps organization with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. It does not need to be unique. | 
**organization** | **str** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. | 
**personal_access_token** | **str** | An Azure DevOps personal access token that can read the organization&#39;s projects and create work items. Printable ASCII characters only, with no spaces. Stored by Monte Carlo and never returned. | 

## Example

```python
from pycarlo2.models.azure_devops_notification_integration_in import AzureDevopsNotificationIntegrationIn

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsNotificationIntegrationIn from a JSON string
azure_devops_notification_integration_in_instance = AzureDevopsNotificationIntegrationIn.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsNotificationIntegrationIn.to_json())

# convert the object into a dict
azure_devops_notification_integration_in_dict = azure_devops_notification_integration_in_instance.to_dict()
# create an instance of AzureDevopsNotificationIntegrationIn from a dict
azure_devops_notification_integration_in_from_dict = AzureDevopsNotificationIntegrationIn.from_dict(azure_devops_notification_integration_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


