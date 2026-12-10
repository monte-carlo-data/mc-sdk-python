# JiraNotificationIntegrationOut

A Jira site Monte Carlo creates tickets in. Its token and webhook secret are never returned.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**server_url** | **str** | The address of your Jira site, such as &#x60;https://acme.atlassian.net&#x60;. | 
**auth_type** | [**JiraAuthType**](JiraAuthType.md) | How Monte Carlo signs in to Jira. | 
**username** | **str** | The Jira user Monte Carlo signs in as, with basic authentication. Null with token authentication. | 
**default_ticket_fields** | **str** | Values for Jira ticket fields that Monte Carlo fills in on every ticket it creates, as a JSON object keyed by field id. Null when none are set. | 
**webhook_enabled** | **bool** | Whether Monte Carlo accepts ticket updates from Jira&#39;s webhook. | 
**status_mappings** | **str** | How Jira ticket statuses set alert status, as a JSON array of objects with &#x60;jira_status&#x60;, a list of Jira status names or ids, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Null when none are set. | 
**webhook_url** | **str** | The address to configure as the target of a Jira webhook, so ticket updates reach Monte Carlo. Keep it private. | 
**webhook_secret_defined** | **bool** | Whether a webhook secret is stored. | 
**webhook_secret_mismatch** | **bool** | Whether the last webhook event Jira sent was signed with a different secret than the one Monte Carlo holds. | 
**created_by** | **str** | Email of the person who added the integration. Null when unknown. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_by** | **str** | Email of the person who last changed the integration. Null when unknown. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.jira_notification_integration_out import JiraNotificationIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of JiraNotificationIntegrationOut from a JSON string
jira_notification_integration_out_instance = JiraNotificationIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(JiraNotificationIntegrationOut.to_json())

# convert the object into a dict
jira_notification_integration_out_dict = jira_notification_integration_out_instance.to_dict()
# create an instance of JiraNotificationIntegrationOut from a dict
jira_notification_integration_out_from_dict = JiraNotificationIntegrationOut.from_dict(jira_notification_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


