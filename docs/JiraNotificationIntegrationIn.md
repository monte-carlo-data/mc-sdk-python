# JiraNotificationIntegrationIn

A Jira site for Monte Carlo to create tickets in.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**server_url** | **str** | The address of your Jira site, such as &#x60;https://acme.atlassian.net&#x60;. | 
**auth_type** | [**JiraAuthType**](JiraAuthType.md) | How Monte Carlo signs in to Jira. Defaults to &#x60;BASIC&#x60;. | [optional] 
**username** | **str** | The Jira user Monte Carlo signs in as, with basic authentication. Required with &#x60;BASIC&#x60;, and refused with &#x60;TOKEN&#x60;. | [optional] 
**token** | **str** | With basic authentication, the user&#39;s API token, or password on Jira Server and Data Center. With token authentication, a personal access token. Stored by Monte Carlo and never returned. | 
**name** | **str** | The integration&#39;s name in Monte Carlo. Names need not be unique. | 
**default_ticket_fields** | **str** | Values for Jira ticket fields that Monte Carlo fills in on every ticket it creates, as a JSON object keyed by field id. Left out, none are set. | [optional] 
**webhook_enabled** | **bool** | Whether Monte Carlo accepts ticket updates from Jira&#39;s webhook. Defaults to false. | [optional] [default to False]
**webhook_secret** | **str** | The secret Jira signs its webhook events with. Stored by Monte Carlo and never returned. | [optional] 
**status_mappings** | **str** | How Jira ticket statuses set alert status, as a JSON array of objects with &#x60;jira_status&#x60;, a list of Jira status names or ids, and &#x60;incident_feedback&#x60;, such as &#x60;FIXED&#x60;. Left out, none are set. | [optional] 

## Example

```python
from pycarlo2.models.jira_notification_integration_in import JiraNotificationIntegrationIn

# TODO update the JSON string below
json = "{}"
# create an instance of JiraNotificationIntegrationIn from a JSON string
jira_notification_integration_in_instance = JiraNotificationIntegrationIn.from_json(json)
# print the JSON string representation of the object
print(JiraNotificationIntegrationIn.to_json())

# convert the object into a dict
jira_notification_integration_in_dict = jira_notification_integration_in_instance.to_dict()
# create an instance of JiraNotificationIntegrationIn from a dict
jira_notification_integration_in_from_dict = JiraNotificationIntegrationIn.from_dict(jira_notification_integration_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


