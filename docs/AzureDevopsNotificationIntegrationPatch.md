# AzureDevopsNotificationIntegrationPatch

Details to change on an Azure DevOps integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**organization** | **str** | The Azure DevOps organization name, as in &#x60;dev.azure.com/&lt;organization&gt;&#x60;. Letters, digits and hyphens only. Left out, the organization is kept. A new one needs &#x60;personal_access_token&#x60; sent with it. Without one, an integration connected with OAuth answers 422 &#x60;requires_reauthorization&#x60;: authorize it again for the new organization in the app. It can&#39;t be cleared: null answers 422. | [optional] 
**personal_access_token** | **str** | A new personal access token, which replaces the integration&#39;s credentials. Printable ASCII characters only, with no spaces. An integration connected with OAuth switches to the token. Left out or null, the credentials are kept. Never returned. | [optional] 

## Example

```python
from pycarlo2.models.azure_devops_notification_integration_patch import AzureDevopsNotificationIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of AzureDevopsNotificationIntegrationPatch from a JSON string
azure_devops_notification_integration_patch_instance = AzureDevopsNotificationIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(AzureDevopsNotificationIntegrationPatch.to_json())

# convert the object into a dict
azure_devops_notification_integration_patch_dict = azure_devops_notification_integration_patch_instance.to_dict()
# create an instance of AzureDevopsNotificationIntegrationPatch from a dict
azure_devops_notification_integration_patch_from_dict = AzureDevopsNotificationIntegrationPatch.from_dict(azure_devops_notification_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


