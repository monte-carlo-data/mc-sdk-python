# ServiceNowNotificationIntegrationValidateIn

ServiceNow sign-in details to check, without saving them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_name** | **str** | Your ServiceNow instance, as in &#x60;https://&lt;instance_name&gt;.service-now.com&#x60;. | 
**auth_type** | [**ServiceNowAuthType**](ServiceNowAuthType.md) | How Monte Carlo signs in to ServiceNow. Defaults to &#x60;USERNAME_PASSWORD&#x60;. | [optional] 
**username** | **str** | The ServiceNow user Monte Carlo signs in as, with &#x60;USERNAME_PASSWORD&#x60;. | [optional] 
**password** | **str** | The ServiceNow user&#39;s password, with &#x60;USERNAME_PASSWORD&#x60;. Used for this check and not kept. | [optional] 
**oauth_client_id** | **str** | The OAuth client ID, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. | [optional] 
**oauth_client_secret** | **str** | The OAuth client secret, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Used for this check and not kept. | [optional] 
**oauth_token_endpoint** | **str** | Where Monte Carlo exchanges the OAuth client credentials for a token. Null uses the instance&#39;s own &#x60;oauth_token.do&#x60;. | [optional] 
**api_base_url** | **str** | The base address of the ServiceNow REST API. Null uses the instance&#39;s &#x60;api/now/&#x60;. | [optional] 
**supports_user_table** | **bool** | Whether the credentials can read the user table. &#x60;USERNAME_PASSWORD&#x60; needs it. Defaults to true. | [optional] [default to True]
**supports_fetch_fields** | **bool** | Whether the credentials can read the incident table&#39;s field definitions. Defaults to true. | [optional] [default to True]

## Example

```python
from pycarlo2.models.service_now_notification_integration_validate_in import ServiceNowNotificationIntegrationValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceNowNotificationIntegrationValidateIn from a JSON string
service_now_notification_integration_validate_in_instance = ServiceNowNotificationIntegrationValidateIn.from_json(json)
# print the JSON string representation of the object
print(ServiceNowNotificationIntegrationValidateIn.to_json())

# convert the object into a dict
service_now_notification_integration_validate_in_dict = service_now_notification_integration_validate_in_instance.to_dict()
# create an instance of ServiceNowNotificationIntegrationValidateIn from a dict
service_now_notification_integration_validate_in_from_dict = ServiceNowNotificationIntegrationValidateIn.from_dict(service_now_notification_integration_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


