# JiraNotificationIntegrationPatch

Details to change on a Jira integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | [optional] 
**server_url** | **str** | The address of your Jira site, such as &#x60;https://acme.atlassian.net&#x60;. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**auth_type** | [**JiraAuthType**](JiraAuthType.md) | How Monte Carlo signs in to Jira. Changing it requires sending &#x60;token&#x60; again. | [optional] 
**username** | **str** | The Jira user Monte Carlo signs in as, with basic authentication. Changing it requires sending &#x60;token&#x60; again. Basic authentication cannot do without one. | [optional] 
**token** | **str** | With basic authentication, the user&#39;s API token, or password on Jira Server and Data Center. With token authentication, a personal access token. Sent, it replaces the stored one. Left out or null, the stored one is kept. Stored by Monte Carlo and never returned. | [optional] 
**default_ticket_fields** | **str** | Values for Jira ticket fields that Monte Carlo fills in on every ticket it creates, as a JSON object keyed by field id. Null clears them. | [optional] 
**webhook_enabled** | **bool** | Whether Monte Carlo accepts ticket updates from Jira&#39;s webhook. | [optional] 
**webhook_secret** | **str** | The secret Jira signs its webhook events with. Sent, it replaces the stored one. Left out or null, the stored one is kept. Stored by Monte Carlo and never returned. | [optional] 
**status_mappings** | **str** | How Jira ticket statuses set alert status, as a JSON array of objects with &#x60;jira_status&#x60;, a list of Jira status names or ids, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Null clears them. | [optional] 

## Example

```python
from pycarlo2.models.jira_notification_integration_patch import JiraNotificationIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of JiraNotificationIntegrationPatch from a JSON string
jira_notification_integration_patch_instance = JiraNotificationIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(JiraNotificationIntegrationPatch.to_json())

# convert the object into a dict
jira_notification_integration_patch_dict = jira_notification_integration_patch_instance.to_dict()
# create an instance of JiraNotificationIntegrationPatch from a dict
jira_notification_integration_patch_from_dict = JiraNotificationIntegrationPatch.from_dict(jira_notification_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


