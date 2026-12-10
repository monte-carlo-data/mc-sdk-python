# AzureDevopsNotificationIntegrationOut

An Azure DevOps organization Monte Carlo creates work items in for alerts.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. | 
**organization** | **str** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. | 
**created_by** | **str** | Email of the person who added the integration. Null when that is not recorded, or the user no longer exists. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_by** | **str** | Email of the person who last changed the integration. Null when that is not recorded, or the user no longer exists. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.azure_devops_notification_integration_out import AzureDevopsNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsNotificationIntegrationOut from a JSON string
azure_devops_notification_integration_out_instance = AzureDevopsNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsNotificationIntegrationOut.to_json())

# convert the object into a dict
azure_devops_notification_integration_out_dict = azure_devops_notification_integration_out_instance.to_dict()
# create an instance of AzureDevopsNotificationIntegrationOut from a dict
azure_devops_notification_integration_out_from_dict = AzureDevopsNotificationIntegrationOut.from_dict(azure_devops_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


