# OpsgenieNotificationIntegrationOut

An Opsgenie API integration Monte Carlo sends alerts to.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. | 
**region** | [**OpsgenieRegion**](OpsgenieRegion.md) | The Opsgenie region alerts are sent to. Null for an integration that sends to another Opsgenie address, set up before regions were offered. | 
**webhook_enabled** | **bool** | Whether Monte Carlo applies alert updates that Opsgenie sends to &#x60;webhook_url&#x60;. | 
**webhook_url** | **str** | The address to set as the target of an Opsgenie webhook integration. Anyone who has it can send events to the integration, so share it only with Opsgenie. | 
**webhook_secret_name** | **str** | The header the Opsgenie webhook sends its secret in. Null when none is set. | 
**webhook_secret_defined** | **bool** | Whether a secret is stored for checking webhook events. | 
**webhook_secret_mismatch** | **bool** | Whether the latest webhook event had a missing secret, or one that did not match the stored secret. Setting a new &#x60;webhook_secret&#x60; or &#x60;webhook_secret_name&#x60; clears it. | 
**created_by** | **str** | Email of the person who added the integration. Null when that is not recorded, or the user no longer exists. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_by** | **str** | Email of the person who last changed the integration. Null when that is not recorded, or the user no longer exists. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.opsgenie_notification_integration_out import OpsgenieNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of OpsgenieNotificationIntegrationOut from a JSON string
opsgenie_notification_integration_out_instance = OpsgenieNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(OpsgenieNotificationIntegrationOut.to_json())

# convert the object into a dict
opsgenie_notification_integration_out_dict = opsgenie_notification_integration_out_instance.to_dict()
# create an instance of OpsgenieNotificationIntegrationOut from a dict
opsgenie_notification_integration_out_from_dict = OpsgenieNotificationIntegrationOut.from_dict(opsgenie_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


