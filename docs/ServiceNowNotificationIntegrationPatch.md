# ServiceNowNotificationIntegrationPatch

Details to change on a ServiceNow integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | [optional] 
**instance_name** | **str** | Your ServiceNow instance, as in &#x60;https://&lt;instance_name&gt;.service-now.com&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**auth_type** | [**ServiceNowAuthType**](ServiceNowAuthType.md) | How Monte Carlo signs in to ServiceNow. Changing it requires sending the secret of the same auth_type. | [optional] 
**username** | **str** | The ServiceNow user Monte Carlo signs in as, with &#x60;USERNAME_PASSWORD&#x60;. Changing it requires sending the secret of the same auth_type. Left out or null, the stored one is kept. | [optional] 
**password** | **str** | The ServiceNow user&#39;s password, with &#x60;USERNAME_PASSWORD&#x60;. Sent, it replaces the stored credentials. Left out or null, the stored one is kept. Stored by Monte Carlo and never returned. | [optional] 
**oauth_client_id** | **str** | The OAuth client ID, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Changing it requires sending the secret of the same auth_type. Left out or null, the stored one is kept. | [optional] 
**oauth_client_secret** | **str** | The OAuth client secret, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Sent, it replaces the stored credentials. Left out or null, the stored one is kept. Stored by Monte Carlo and never returned. | [optional] 
**oauth_token_endpoint** | **str** | Where Monte Carlo exchanges the OAuth client credentials for a token. Null uses the instance&#39;s own &#x60;oauth_token.do&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**api_base_url** | **str** | The base address of the ServiceNow REST API. Null uses the instance&#39;s &#x60;api/now/&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**default_incident_fields** | **str** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Null clears them. | [optional] 
**webhook_enabled** | **bool** | Whether Monte Carlo accepts incident updates from ServiceNow&#39;s webhook. | [optional] 
**state_mappings** | **str** | How ServiceNow incident states set alert status, as a JSON array of objects with &#x60;servicenow_incident_state&#x60;, a list of state values, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Null clears them. | [optional] 
**status_mappings** | **str** | How alert statuses set the ServiceNow incident state, as a JSON array of objects with &#x60;incident_feedback&#x60;, a list of alert statuses, and &#x60;servicenow_incident_state&#x60;, one state value. Null clears them. | [optional] 
**incident_link_url_pattern** | **str** | An address for links to incidents, with &#x60;{incident_sys_id}&#x60; or &#x60;{incident_number}&#x60; in it. Null links to the incident on the instance. Null clears it. | [optional] 
**create_incidents** | **bool** | Whether Monte Carlo creates incidents. When false, it creates events that ServiceNow can promote to incidents. | [optional] 
**set_description_field** | **bool** | Whether Monte Carlo writes the alert to the incident&#39;s &#x60;description&#x60; field, rather than its comments. | [optional] 
**supports_user_table** | **bool** | Whether the credentials can read the user table. &#x60;USERNAME_PASSWORD&#x60; needs it. | [optional] 
**supports_fetch_fields** | **bool** | Whether the credentials can read the incident table&#39;s field definitions. | [optional] 
**supports_fetch_incident** | **bool** | Whether the credentials can read incidents after creating them. | [optional] 

## Example

```python
from pycarlo2.models.service_now_notification_integration_patch import ServiceNowNotificationIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceNowNotificationIntegrationPatch from a JSON string
service_now_notification_integration_patch_instance = ServiceNowNotificationIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(ServiceNowNotificationIntegrationPatch.to_json())

# convert the object into a dict
service_now_notification_integration_patch_dict = service_now_notification_integration_patch_instance.to_dict()
# create an instance of ServiceNowNotificationIntegrationPatch from a dict
service_now_notification_integration_patch_from_dict = ServiceNowNotificationIntegrationPatch.from_dict(service_now_notification_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


