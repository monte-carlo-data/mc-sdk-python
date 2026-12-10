# OpsgenieNotificationIntegrationIn

What to connect an Opsgenie API integration with.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. It does not need to be unique. | 
**api_key** | **str** | The API key of the Opsgenie API integration, shaped like a UUID. No other integration in your account may use it. Stored by Monte Carlo and never returned. | 
**region** | [**OpsgenieRegion**](OpsgenieRegion.md) | The Opsgenie region of your account. Monte Carlo sends the key there. | 
**webhook_enabled** | **bool** | Whether Monte Carlo applies alert updates that Opsgenie sends to the integration&#39;s &#x60;webhook_url&#x60;. Turning it on with a secret needs &#x60;webhook_secret_name&#x60; too. | [optional] [default to False]
**webhook_secret_name** | **str** | The header the Opsgenie webhook sends its secret in. Set it with &#x60;webhook_secret&#x60;. | [optional] 
**webhook_secret** | **str** | The secret the Opsgenie webhook sends in &#x60;webhook_secret_name&#x60;. Requires &#x60;webhook_secret_name&#x60;. Printable ASCII with no spaces. Stored by Monte Carlo and never returned. | [optional] 

## Example

```python
from pycarlo2.models.opsgenie_notification_integration_in import OpsgenieNotificationIntegrationIn

# TODO update the JSON string below
json = "{}"
# create an instance of OpsgenieNotificationIntegrationIn from a JSON string
opsgenie_notification_integration_in_instance = OpsgenieNotificationIntegrationIn.from_json(json)
# print the JSON string representation of the object
print(OpsgenieNotificationIntegrationIn.to_json())

# convert the object into a dict
opsgenie_notification_integration_in_dict = opsgenie_notification_integration_in_instance.to_dict()
# create an instance of OpsgenieNotificationIntegrationIn from a dict
opsgenie_notification_integration_in_from_dict = OpsgenieNotificationIntegrationIn.from_dict(opsgenie_notification_integration_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


