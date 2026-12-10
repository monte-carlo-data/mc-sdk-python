# ServiceNowNotificationIntegrationIn

A ServiceNow instance for Monte Carlo to create incidents in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**instance_name** | **str** | Your ServiceNow instance, as in &#x60;https://&lt;instance_name&gt;.service-now.com&#x60;. | 
**auth_type** | [**ServiceNowAuthType**](ServiceNowAuthType.md) | How Monte Carlo signs in to ServiceNow. Defaults to &#x60;USERNAME_PASSWORD&#x60;. | [optional] 
**username** | **str** | The ServiceNow user Monte Carlo signs in as, with &#x60;USERNAME_PASSWORD&#x60;. | [optional] 
**password** | **str** | The ServiceNow user&#39;s password, with &#x60;USERNAME_PASSWORD&#x60;. Stored by Monte Carlo and never returned. | [optional] 
**oauth_client_id** | **str** | The OAuth client ID, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. | [optional] 
**oauth_client_secret** | **str** | The OAuth client secret, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Stored by Monte Carlo and never returned. | [optional] 
**oauth_token_endpoint** | **str** | Where Monte Carlo exchanges the OAuth client credentials for a token. Null uses the instance&#39;s own &#x60;oauth_token.do&#x60;. | [optional] 
**api_base_url** | **str** | The base address of the ServiceNow REST API. Null uses the instance&#39;s &#x60;api/now/&#x60;. | [optional] 
**supports_user_table** | **bool** | Whether the credentials can read the user table. &#x60;USERNAME_PASSWORD&#x60; needs it. Defaults to true. | [optional] [default to True]
**supports_fetch_fields** | **bool** | Whether the credentials can read the incident table&#39;s field definitions. Defaults to true. | [optional] [default to True]
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**default_incident_fields** | **str** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Left out, none are set. | [optional] 
**webhook_enabled** | **bool** | Whether Monte Carlo accepts incident updates from ServiceNow&#39;s webhook. Defaults to false. | [optional] [default to False]
**state_mappings** | **str** | How ServiceNow incident states set alert status, as a JSON array of objects with &#x60;servicenow_incident_state&#x60;, a list of state values, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Left out, none are set. | [optional] 
**status_mappings** | **str** | How alert statuses set the ServiceNow incident state, as a JSON array of objects with &#x60;incident_feedback&#x60;, a list of alert statuses, and &#x60;servicenow_incident_state&#x60;, one state value. Left out, none are set. | [optional] 
**incident_link_url_pattern** | **str** | An address for links to incidents, with &#x60;{incident_sys_id}&#x60; or &#x60;{incident_number}&#x60; in it. Null links to the incident on the instance. | [optional] 
**create_incidents** | **bool** | Whether Monte Carlo creates incidents. When false, it creates events that ServiceNow can promote to incidents. Defaults to true. | [optional] [default to True]
**set_description_field** | **bool** | Whether Monte Carlo writes the alert to the incident&#39;s &#x60;description&#x60; field, rather than its comments. Defaults to false. | [optional] [default to False]
**supports_fetch_incident** | **bool** | Whether the credentials can read incidents after creating them. Defaults to true. | [optional] [default to True]

## Example

```python
from pycarlo2.models.service_now_notification_integration_in import ServiceNowNotificationIntegrationIn

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceNowNotificationIntegrationIn from a JSON string
service_now_notification_integration_in_instance = ServiceNowNotificationIntegrationIn.from_json(json)
# print the JSON string representation of the object
print(ServiceNowNotificationIntegrationIn.to_json())

# convert the object into a dict
service_now_notification_integration_in_dict = service_now_notification_integration_in_instance.to_dict()
# create an instance of ServiceNowNotificationIntegrationIn from a dict
service_now_notification_integration_in_from_dict = ServiceNowNotificationIntegrationIn.from_dict(service_now_notification_integration_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


