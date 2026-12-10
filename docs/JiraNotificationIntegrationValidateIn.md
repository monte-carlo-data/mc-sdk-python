# JiraNotificationIntegrationValidateIn

Jira sign-in details to check, without saving them.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**server_url** | **str** | The address of your Jira site, such as &#x60;https://acme.atlassian.net&#x60;. | 
**auth_type** | [**JiraAuthType**](JiraAuthType.md) | How Monte Carlo signs in to Jira. Defaults to &#x60;BASIC&#x60;. | [optional] 
**username** | **str** | The Jira user Monte Carlo signs in as, with basic authentication. Required with &#x60;BASIC&#x60;, and refused with &#x60;TOKEN&#x60;. | [optional] 
**token** | **str** | With basic authentication, the user&#39;s API token, or password on Jira Server and Data Center. With token authentication, a personal access token. Used for this check and not kept. | 

## Example

```python
from pycarlo2.models.jira_notification_integration_validate_in import JiraNotificationIntegrationValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of JiraNotificationIntegrationValidateIn from a JSON string
jira_notification_integration_validate_in_instance = JiraNotificationIntegrationValidateIn.from_json(json)
# print the JSON string representation of the object
print(JiraNotificationIntegrationValidateIn.to_json())

# convert the object into a dict
jira_notification_integration_validate_in_dict = jira_notification_integration_validate_in_instance.to_dict()
# create an instance of JiraNotificationIntegrationValidateIn from a dict
jira_notification_integration_validate_in_from_dict = JiraNotificationIntegrationValidateIn.from_dict(jira_notification_integration_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


