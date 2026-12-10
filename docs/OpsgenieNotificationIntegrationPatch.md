# OpsgenieNotificationIntegrationPatch

Details to change on an Opsgenie integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**api_key** | **str** | A new API key, which replaces the stored one. Notification channels that use the integration send with the new key. Left out or null, the stored key is kept. Never returned. | [optional] 
**region** | [**OpsgenieRegion**](OpsgenieRegion.md) | A new Opsgenie region. Changing it requires sending &#x60;api_key&#x60; too, so the stored key is never sent to another region. Left out, the region is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**webhook_enabled** | **bool** | Whether Monte Carlo applies alert updates that Opsgenie sends to &#x60;webhook_url&#x60;. Left out, the setting is kept. It can&#39;t be cleared: null answers 422. | [optional] 
**webhook_secret_name** | **str** | A new header for the webhook secret. Left out, it is kept. Null clears it and the stored webhook secret, and answers 422 when sent with a new &#x60;webhook_secret&#x60;. | [optional] 
**webhook_secret** | **str** | A new webhook secret, which replaces the stored one. It requires a &#x60;webhook_secret_name&#x60;, sent or stored. Printable ASCII with no spaces. Left out or null, the stored secret is kept. Never returned. | [optional] 

## Example

```python
from pycarlo2.models.opsgenie_notification_integration_patch import OpsgenieNotificationIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of OpsgenieNotificationIntegrationPatch from a JSON string
opsgenie_notification_integration_patch_instance = OpsgenieNotificationIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(OpsgenieNotificationIntegrationPatch.to_json())

# convert the object into a dict
opsgenie_notification_integration_patch_dict = opsgenie_notification_integration_patch_instance.to_dict()
# create an instance of OpsgenieNotificationIntegrationPatch from a dict
opsgenie_notification_integration_patch_from_dict = OpsgenieNotificationIntegrationPatch.from_dict(opsgenie_notification_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


