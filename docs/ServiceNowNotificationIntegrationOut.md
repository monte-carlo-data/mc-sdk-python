# ServiceNowNotificationIntegrationOut

A ServiceNow instance Monte Carlo creates incidents in. Its password or client secret is never returned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**instance_name** | **str** | Your ServiceNow instance, as in &#x60;https://&lt;instance_name&gt;.service-now.com&#x60;. | 
**auth_type** | [**ServiceNowAuthType**](ServiceNowAuthType.md) | How Monte Carlo signs in to ServiceNow. | 
**username** | **str** | The ServiceNow user Monte Carlo signs in as, with &#x60;USERNAME_PASSWORD&#x60;. Null otherwise. | 
**oauth_client_id** | **str** | The OAuth client ID, with &#x60;OAUTH_CLIENT_CREDENTIALS&#x60;. Null otherwise. | 
**oauth_token_endpoint** | **str** | Where Monte Carlo exchanges the OAuth client credentials for a token. Null uses the instance&#39;s own &#x60;oauth_token.do&#x60;. | 
**api_base_url** | **str** | The base address of the ServiceNow REST API. Null uses the instance&#39;s &#x60;api/now/&#x60;. | 
**default_incident_fields** | **str** | Values for incident fields that Monte Carlo fills in on every incident it creates, as a JSON object keyed by field name. Null when none are set. | 
**webhook_enabled** | **bool** | Whether Monte Carlo accepts incident updates from ServiceNow&#39;s webhook. | 
**state_mappings** | **str** | How ServiceNow incident states set alert status, as a JSON array of objects with &#x60;servicenow_incident_state&#x60;, a list of state values, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Null when none are set. | 
**status_mappings** | **str** | How alert statuses set the ServiceNow incident state, as a JSON array of objects with &#x60;incident_feedback&#x60;, a list of alert statuses, and &#x60;servicenow_incident_state&#x60;, one state value. Null when none are set. | 
**incident_link_url_pattern** | **str** | An address for links to incidents, with &#x60;{incident_sys_id}&#x60; or &#x60;{incident_number}&#x60; in it. Null links to the incident on the instance. | 
**create_incidents** | **bool** | Whether Monte Carlo creates incidents. When false, it creates events that ServiceNow can promote to incidents. | 
**set_description_field** | **bool** | Whether Monte Carlo writes the alert to the incident&#39;s &#x60;description&#x60; field, rather than its comments. | 
**supports_user_table** | **bool** | Whether the credentials can read the user table. &#x60;USERNAME_PASSWORD&#x60; needs it. | 
**supports_fetch_fields** | **bool** | Whether the credentials can read the incident table&#39;s field definitions. | 
**supports_fetch_incident** | **bool** | Whether the credentials can read incidents after creating them. | 
**webhook_url** | **str** | The address to configure as the target of a ServiceNow webhook, so incident updates reach Monte Carlo. Keep it private. | 
**created_by** | **str** | Email of the person who added the integration. Null when unknown. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_by** | **str** | Email of the person who last changed the integration. Null when unknown. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.service_now_notification_integration_out import ServiceNowNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of ServiceNowNotificationIntegrationOut from a JSON string
service_now_notification_integration_out_instance = ServiceNowNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(ServiceNowNotificationIntegrationOut.to_json())

# convert the object into a dict
service_now_notification_integration_out_dict = service_now_notification_integration_out_instance.to_dict()
# create an instance of ServiceNowNotificationIntegrationOut from a dict
service_now_notification_integration_out_from_dict = ServiceNowNotificationIntegrationOut.from_dict(service_now_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


