# pycarlo2.NotificationsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_azure_devops_notification_integration**](NotificationsApi.md#create_azure_devops_notification_integration) | **POST** /api/v2/notifications/integrations/azure-devops | Create an Azure DevOps integration
[**create_datadog_notification_integration**](NotificationsApi.md#create_datadog_notification_integration) | **POST** /api/v2/notifications/integrations/datadog | Create a Datadog integration
[**create_jira_notification_integration**](NotificationsApi.md#create_jira_notification_integration) | **POST** /api/v2/notifications/integrations/jira | Create a Jira integration
[**create_opsgenie_notification_integration**](NotificationsApi.md#create_opsgenie_notification_integration) | **POST** /api/v2/notifications/integrations/opsgenie | Create an Opsgenie integration
[**create_pagerduty_notification_integration**](NotificationsApi.md#create_pagerduty_notification_integration) | **POST** /api/v2/notifications/integrations/pagerduty | Create a PagerDuty integration
[**create_servicenow_notification_integration**](NotificationsApi.md#create_servicenow_notification_integration) | **POST** /api/v2/notifications/integrations/servicenow | Create a ServiceNow integration
[**create_webex_notification_integration**](NotificationsApi.md#create_webex_notification_integration) | **POST** /api/v2/notifications/integrations/webex | Create a Webex integration
[**delete_azure_devops_notification_integration**](NotificationsApi.md#delete_azure_devops_notification_integration) | **DELETE** /api/v2/notifications/integrations/azure-devops/{integration_id} | Delete an Azure DevOps integration
[**delete_datadog_notification_integration**](NotificationsApi.md#delete_datadog_notification_integration) | **DELETE** /api/v2/notifications/integrations/datadog/{integration_id} | Delete a Datadog integration
[**delete_jira_notification_integration**](NotificationsApi.md#delete_jira_notification_integration) | **DELETE** /api/v2/notifications/integrations/jira/{integration_id} | Delete a Jira integration
[**delete_msteams_notification_integration**](NotificationsApi.md#delete_msteams_notification_integration) | **DELETE** /api/v2/notifications/integrations/msteams/{integration_id} | Unlink a Microsoft Teams notification integration
[**delete_notification_integration**](NotificationsApi.md#delete_notification_integration) | **DELETE** /api/v2/notifications/integrations/{integration_id} | Delete a notification integration
[**delete_opsgenie_notification_integration**](NotificationsApi.md#delete_opsgenie_notification_integration) | **DELETE** /api/v2/notifications/integrations/opsgenie/{integration_id} | Delete an Opsgenie integration
[**delete_pagerduty_notification_integration**](NotificationsApi.md#delete_pagerduty_notification_integration) | **DELETE** /api/v2/notifications/integrations/pagerduty/{integration_id} | Delete a PagerDuty integration
[**delete_servicenow_notification_integration**](NotificationsApi.md#delete_servicenow_notification_integration) | **DELETE** /api/v2/notifications/integrations/servicenow/{integration_id} | Delete a ServiceNow integration
[**delete_slack_notification_integration**](NotificationsApi.md#delete_slack_notification_integration) | **DELETE** /api/v2/notifications/integrations/slack/{integration_id} | Disconnect a Slack notification integration
[**delete_slack_notification_settings**](NotificationsApi.md#delete_slack_notification_settings) | **DELETE** /api/v2/notifications/integrations/slack/{integration_id}/settings | Reset a Slack workspace&#39;s alert settings
[**delete_webex_notification_integration**](NotificationsApi.md#delete_webex_notification_integration) | **DELETE** /api/v2/notifications/integrations/webex/{integration_id} | Delete a Webex integration
[**get_azure_devops_notification_integration**](NotificationsApi.md#get_azure_devops_notification_integration) | **GET** /api/v2/notifications/integrations/azure-devops/{integration_id} | Get an Azure DevOps integration
[**get_datadog_notification_integration**](NotificationsApi.md#get_datadog_notification_integration) | **GET** /api/v2/notifications/integrations/datadog/{integration_id} | Get a Datadog integration
[**get_jira_notification_integration**](NotificationsApi.md#get_jira_notification_integration) | **GET** /api/v2/notifications/integrations/jira/{integration_id} | Get a Jira integration
[**get_msteams_notification_integration**](NotificationsApi.md#get_msteams_notification_integration) | **GET** /api/v2/notifications/integrations/msteams/{integration_id} | Get a Microsoft Teams notification integration
[**get_msteams_notification_integration_install_url**](NotificationsApi.md#get_msteams_notification_integration_install_url) | **GET** /api/v2/notifications/integrations/msteams/install-url | Get the Microsoft Teams app install URL
[**get_notification_integration**](NotificationsApi.md#get_notification_integration) | **GET** /api/v2/notifications/integrations/{integration_id} | Get a notification integration
[**get_opsgenie_notification_integration**](NotificationsApi.md#get_opsgenie_notification_integration) | **GET** /api/v2/notifications/integrations/opsgenie/{integration_id} | Get an Opsgenie integration
[**get_pagerduty_notification_integration**](NotificationsApi.md#get_pagerduty_notification_integration) | **GET** /api/v2/notifications/integrations/pagerduty/{integration_id} | Get a PagerDuty integration
[**get_servicenow_notification_integration**](NotificationsApi.md#get_servicenow_notification_integration) | **GET** /api/v2/notifications/integrations/servicenow/{integration_id} | Get a ServiceNow integration
[**get_slack_notification_integration**](NotificationsApi.md#get_slack_notification_integration) | **GET** /api/v2/notifications/integrations/slack/{integration_id} | Get a Slack notification integration
[**get_slack_notification_integration_by_workspace**](NotificationsApi.md#get_slack_notification_integration_by_workspace) | **GET** /api/v2/notifications/integrations/slack/lookup | Find a Slack notification integration by workspace
[**get_slack_notification_integration_install_url**](NotificationsApi.md#get_slack_notification_integration_install_url) | **GET** /api/v2/notifications/integrations/slack/install-url | Get the Slack app install URL
[**get_slack_notification_settings**](NotificationsApi.md#get_slack_notification_settings) | **GET** /api/v2/notifications/integrations/slack/{integration_id}/settings | Get a Slack workspace&#39;s alert settings
[**get_webex_notification_integration**](NotificationsApi.md#get_webex_notification_integration) | **GET** /api/v2/notifications/integrations/webex/{integration_id} | Get a Webex integration
[**list_azure_devops_notification_projects**](NotificationsApi.md#list_azure_devops_notification_projects) | **GET** /api/v2/notifications/integrations/azure-devops/{integration_id}/projects | List the projects an Azure DevOps integration can see
[**list_azure_devops_notification_work_item_types**](NotificationsApi.md#list_azure_devops_notification_work_item_types) | **GET** /api/v2/notifications/integrations/azure-devops/{integration_id}/work-item-types | List the work item types in an Azure DevOps project
[**list_datadog_notification_integration_incident_types**](NotificationsApi.md#list_datadog_notification_integration_incident_types) | **GET** /api/v2/notifications/integrations/datadog/{integration_id}/incident-types | List a Datadog integration&#39;s incident types
[**list_jira_notification_integration_issue_types**](NotificationsApi.md#list_jira_notification_integration_issue_types) | **GET** /api/v2/notifications/integrations/jira/{integration_id}/issue-types | List the issue types of a Jira project
[**list_jira_notification_integration_projects**](NotificationsApi.md#list_jira_notification_integration_projects) | **GET** /api/v2/notifications/integrations/jira/{integration_id}/projects | List the projects a Jira integration can see
[**list_msteams_notification_integration_channels**](NotificationsApi.md#list_msteams_notification_integration_channels) | **GET** /api/v2/notifications/integrations/msteams/{integration_id}/channels | List a Microsoft Teams team&#39;s channels
[**list_notification_integrations**](NotificationsApi.md#list_notification_integrations) | **GET** /api/v2/notifications/integrations | List notification integrations
[**list_servicenow_notification_integration_incident_fields**](NotificationsApi.md#list_servicenow_notification_integration_incident_fields) | **GET** /api/v2/notifications/integrations/servicenow/{integration_id}/incident-fields | List the incident fields a ServiceNow integration can fill in
[**list_slack_notification_integration_channels**](NotificationsApi.md#list_slack_notification_integration_channels) | **GET** /api/v2/notifications/integrations/slack/{integration_id}/channels | List a Slack workspace&#39;s channels
[**update_azure_devops_notification_integration**](NotificationsApi.md#update_azure_devops_notification_integration) | **PATCH** /api/v2/notifications/integrations/azure-devops/{integration_id} | Update an Azure DevOps integration
[**update_datadog_notification_integration**](NotificationsApi.md#update_datadog_notification_integration) | **PATCH** /api/v2/notifications/integrations/datadog/{integration_id} | Update a Datadog integration
[**update_jira_notification_integration**](NotificationsApi.md#update_jira_notification_integration) | **PATCH** /api/v2/notifications/integrations/jira/{integration_id} | Update a Jira integration
[**update_opsgenie_notification_integration**](NotificationsApi.md#update_opsgenie_notification_integration) | **PATCH** /api/v2/notifications/integrations/opsgenie/{integration_id} | Update an Opsgenie integration
[**update_pagerduty_notification_integration**](NotificationsApi.md#update_pagerduty_notification_integration) | **PATCH** /api/v2/notifications/integrations/pagerduty/{integration_id} | Update a PagerDuty integration
[**update_servicenow_notification_integration**](NotificationsApi.md#update_servicenow_notification_integration) | **PATCH** /api/v2/notifications/integrations/servicenow/{integration_id} | Update a ServiceNow integration
[**update_slack_notification_settings**](NotificationsApi.md#update_slack_notification_settings) | **PATCH** /api/v2/notifications/integrations/slack/{integration_id}/settings | Update a Slack workspace&#39;s alert settings
[**update_webex_notification_integration**](NotificationsApi.md#update_webex_notification_integration) | **PATCH** /api/v2/notifications/integrations/webex/{integration_id} | Update a Webex integration
[**validate_azure_devops_notification_integration**](NotificationsApi.md#validate_azure_devops_notification_integration) | **POST** /api/v2/notifications/integrations/azure-devops/validate | Check an Azure DevOps personal access token
[**validate_datadog_notification_integration**](NotificationsApi.md#validate_datadog_notification_integration) | **POST** /api/v2/notifications/integrations/datadog/validate | Check Datadog keys
[**validate_jira_notification_integration**](NotificationsApi.md#validate_jira_notification_integration) | **POST** /api/v2/notifications/integrations/jira/validate | Check Jira sign-in details
[**validate_opsgenie_notification_integration**](NotificationsApi.md#validate_opsgenie_notification_integration) | **POST** /api/v2/notifications/integrations/opsgenie/validate | Check an Opsgenie API key
[**validate_pagerduty_notification_integration**](NotificationsApi.md#validate_pagerduty_notification_integration) | **POST** /api/v2/notifications/integrations/pagerduty/validate | Check a PagerDuty routing key
[**validate_servicenow_notification_integration**](NotificationsApi.md#validate_servicenow_notification_integration) | **POST** /api/v2/notifications/integrations/servicenow/validate | Check ServiceNow sign-in details
[**validate_webex_notification_integration**](NotificationsApi.md#validate_webex_notification_integration) | **POST** /api/v2/notifications/integrations/webex/validate | Check a Webex bot token


# **create_azure_devops_notification_integration**
> AzureDevopsNotificationIntegrationOut create_azure_devops_notification_integration(azure_devops_notification_integration_in)

Create an Azure DevOps integration

Connect an Azure DevOps organization with a personal access token, for work items.

Monte Carlo checks the token against the organization before saving it. A token Azure DevOps
refuses, or an organization it does not know, returns 422 and nothing is saved. The token is
never returned. To connect with OAuth, use the app.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_notification_integration_in import AzureDevopsNotificationIntegrationIn
from pycarlo2.models.azure_devops_notification_integration_out import AzureDevopsNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    azure_devops_notification_integration_in = pycarlo2.AzureDevopsNotificationIntegrationIn() # AzureDevopsNotificationIntegrationIn | 

    try:
        # Create an Azure DevOps integration
        api_response = api_instance.create_azure_devops_notification_integration(azure_devops_notification_integration_in)
        print("The response of NotificationsApi->create_azure_devops_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->create_azure_devops_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **azure_devops_notification_integration_in** | [**AzureDevopsNotificationIntegrationIn**](AzureDevopsNotificationIntegrationIn.md)|  | 

### Return type

[**AzureDevopsNotificationIntegrationOut**](AzureDevopsNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_datadog_notification_integration**
> DatadogNotificationIntegrationOut create_datadog_notification_integration(datadog_notification_integration_in)

Create a Datadog integration

Connect a Datadog account.

The keys are saved without checking them against Datadog. Check them first with
`validate_datadog_notification_integration`. When Monte Carlo cannot reach its secret
store, the call returns 503 and nothing is saved.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.datadog_notification_integration_in import DatadogNotificationIntegrationIn
from pycarlo2.models.datadog_notification_integration_out import DatadogNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    datadog_notification_integration_in = pycarlo2.DatadogNotificationIntegrationIn() # DatadogNotificationIntegrationIn | 

    try:
        # Create a Datadog integration
        api_response = api_instance.create_datadog_notification_integration(datadog_notification_integration_in)
        print("The response of NotificationsApi->create_datadog_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->create_datadog_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **datadog_notification_integration_in** | [**DatadogNotificationIntegrationIn**](DatadogNotificationIntegrationIn.md)|  | 

### Return type

[**DatadogNotificationIntegrationOut**](DatadogNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_jira_notification_integration**
> JiraNotificationIntegrationOut create_jira_notification_integration(jira_notification_integration_in)

Create a Jira integration

Connect a Jira site.

Monte Carlo signs in to Jira with the details before saving them. Details Jira refuses
return 422 and nothing is saved. When Jira does not answer in time, or is unavailable,
the call returns 503 and nothing is saved. So does a failure to reach Monte Carlo's
secret store.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.jira_notification_integration_in import JiraNotificationIntegrationIn
from pycarlo2.models.jira_notification_integration_out import JiraNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    jira_notification_integration_in = pycarlo2.JiraNotificationIntegrationIn() # JiraNotificationIntegrationIn | 

    try:
        # Create a Jira integration
        api_response = api_instance.create_jira_notification_integration(jira_notification_integration_in)
        print("The response of NotificationsApi->create_jira_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->create_jira_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jira_notification_integration_in** | [**JiraNotificationIntegrationIn**](JiraNotificationIntegrationIn.md)|  | 

### Return type

[**JiraNotificationIntegrationOut**](JiraNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_opsgenie_notification_integration**
> OpsgenieNotificationIntegrationOut create_opsgenie_notification_integration(opsgenie_notification_integration_in)

Create an Opsgenie integration

Connect an Opsgenie API integration with its API key and your Opsgenie region.

The key is stored and never returned. Nothing is sent to Opsgenie: check the key first with
the validate operation. A `webhook_secret` needs a `webhook_secret_name`, even with the
webhook off. Turning on the webhook with a `webhook_secret_name` needs a `webhook_secret`.
Otherwise a 422 answers.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.opsgenie_notification_integration_in import OpsgenieNotificationIntegrationIn
from pycarlo2.models.opsgenie_notification_integration_out import OpsgenieNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    opsgenie_notification_integration_in = pycarlo2.OpsgenieNotificationIntegrationIn() # OpsgenieNotificationIntegrationIn | 

    try:
        # Create an Opsgenie integration
        api_response = api_instance.create_opsgenie_notification_integration(opsgenie_notification_integration_in)
        print("The response of NotificationsApi->create_opsgenie_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->create_opsgenie_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **opsgenie_notification_integration_in** | [**OpsgenieNotificationIntegrationIn**](OpsgenieNotificationIntegrationIn.md)|  | 

### Return type

[**OpsgenieNotificationIntegrationOut**](OpsgenieNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**422** | Unprocessable Entity |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_pagerduty_notification_integration**
> PagerDutyNotificationIntegrationOut create_pagerduty_notification_integration(pager_duty_notification_integration_in)

Create a PagerDuty integration

Connect a PagerDuty service with the integration key of its Events API v2 integration,
or with the routing key of an Event Orchestration.

The key is stored and never returned. Nothing is sent to PagerDuty. The validate operation
checks the key's format.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.pager_duty_notification_integration_in import PagerDutyNotificationIntegrationIn
from pycarlo2.models.pager_duty_notification_integration_out import PagerDutyNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    pager_duty_notification_integration_in = pycarlo2.PagerDutyNotificationIntegrationIn() # PagerDutyNotificationIntegrationIn | 

    try:
        # Create a PagerDuty integration
        api_response = api_instance.create_pagerduty_notification_integration(pager_duty_notification_integration_in)
        print("The response of NotificationsApi->create_pagerduty_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->create_pagerduty_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pager_duty_notification_integration_in** | [**PagerDutyNotificationIntegrationIn**](PagerDutyNotificationIntegrationIn.md)|  | 

### Return type

[**PagerDutyNotificationIntegrationOut**](PagerDutyNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**422** | Unprocessable Entity |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_servicenow_notification_integration**
> ServiceNowNotificationIntegrationOut create_servicenow_notification_integration(service_now_notification_integration_in)

Create a ServiceNow integration

Connect a ServiceNow instance.

The details are saved without signing in to ServiceNow. Check them first with
`validate_servicenow_notification_integration`. When Monte Carlo cannot reach its secret
store, the call returns 503 and nothing is saved.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.service_now_notification_integration_in import ServiceNowNotificationIntegrationIn
from pycarlo2.models.service_now_notification_integration_out import ServiceNowNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    service_now_notification_integration_in = pycarlo2.ServiceNowNotificationIntegrationIn() # ServiceNowNotificationIntegrationIn | 

    try:
        # Create a ServiceNow integration
        api_response = api_instance.create_servicenow_notification_integration(service_now_notification_integration_in)
        print("The response of NotificationsApi->create_servicenow_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->create_servicenow_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_now_notification_integration_in** | [**ServiceNowNotificationIntegrationIn**](ServiceNowNotificationIntegrationIn.md)|  | 

### Return type

[**ServiceNowNotificationIntegrationOut**](ServiceNowNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **create_webex_notification_integration**
> WebexNotificationIntegrationOut create_webex_notification_integration(webex_notification_integration_in)

Create a Webex integration

Connect a Webex bot with its access token.

The token is stored and never returned. Add the bot to each Webex room it should post to.

Answers 503 when Monte Carlo's secret store is unavailable. Nothing is saved, so retry it
later.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.webex_notification_integration_in import WebexNotificationIntegrationIn
from pycarlo2.models.webex_notification_integration_out import WebexNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    webex_notification_integration_in = pycarlo2.WebexNotificationIntegrationIn() # WebexNotificationIntegrationIn | 

    try:
        # Create a Webex integration
        api_response = api_instance.create_webex_notification_integration(webex_notification_integration_in)
        print("The response of NotificationsApi->create_webex_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->create_webex_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webex_notification_integration_in** | [**WebexNotificationIntegrationIn**](WebexNotificationIntegrationIn.md)|  | 

### Return type

[**WebexNotificationIntegrationOut**](WebexNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**201** | Created |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_azure_devops_notification_integration**
> delete_azure_devops_notification_integration(integration_id)

Delete an Azure DevOps integration

Delete an Azure DevOps integration and its stored credentials.

Work items already created stay in Azure DevOps. Answers 409 `integration_in_use` while any
notification channel creates work items through the integration, including a channel that
belongs to no audience. The detail lists those channels. Delete them, or point them at
another integration, first.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Delete an Azure DevOps integration
        api_instance.delete_azure_devops_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_azure_devops_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_datadog_notification_integration**
> delete_datadog_notification_integration(integration_id)

Delete a Datadog integration

Delete a Datadog integration, with its stored keys.

Answers 409 `integration_in_use` while any notification channel delivers alerts through the
integration, including a channel that belongs to no audience. The detail lists those
channels.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Delete a Datadog integration
        api_instance.delete_datadog_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_datadog_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_jira_notification_integration**
> delete_jira_notification_integration(integration_id)

Delete a Jira integration

Delete a Jira integration, with its stored token and webhook secret.

Answers 409 `integration_in_use` while any notification channel delivers alerts through the
integration, including a channel that belongs to no audience. The detail lists those
channels.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Delete a Jira integration
        api_instance.delete_jira_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_jira_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_msteams_notification_integration**
> delete_msteams_notification_integration(integration_id)

Unlink a Microsoft Teams notification integration

Unlink a Microsoft Teams team from your account.

Monte Carlo's app stays in the team until it is removed in Teams. The security code the app
showed in Teams links the team again.

Answers 409 `integration_in_use` while any notification channel delivers alerts through the
team, and the detail lists those channels.

An id that names no Microsoft Teams integration in your account returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Unlink a Microsoft Teams notification integration
        api_instance.delete_msteams_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_msteams_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_notification_integration**
> delete_notification_integration(integration_id)

Delete a notification integration

Delete a notification integration, of any kind.

Answers 409 `integration_in_use` while any notification channel delivers alerts through the
integration, including a channel that belongs to no audience. The detail lists those
channels. Delete them, or point them at another integration, first.

A Slack integration is disconnected, and Monte Carlo's app stays in the Slack workspace. A
Slack app installed across an Enterprise Grid organization answers 409
`slack_organization_install`: disconnect it in the Monte Carlo app. A Microsoft Teams
integration is unlinked, and the app stays in the team.

A failure reading a secret that a channel references answers 503.

An id that names no integration in your account returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Delete a notification integration
        api_instance.delete_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_opsgenie_notification_integration**
> delete_opsgenie_notification_integration(integration_id)

Delete an Opsgenie integration

Delete an Opsgenie integration and its stored webhook secret.

Answers 409 `integration_in_use` while any notification channel sends through the
integration, including a channel that belongs to no audience. The detail lists those
channels. Delete them, or point them at another integration, first. Answers 503 when Monte
Carlo cannot read a secret a channel refers to. Retry it later.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Delete an Opsgenie integration
        api_instance.delete_opsgenie_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_opsgenie_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_pagerduty_notification_integration**
> delete_pagerduty_notification_integration(integration_id)

Delete a PagerDuty integration

Delete a PagerDuty integration and its stored webhook secret.

Answers 409 `integration_in_use` while any notification channel sends through the
integration, including a channel that belongs to no audience. The detail lists those
channels. Delete them, or point them at another integration, first. Answers 503 when Monte
Carlo cannot read a secret a channel refers to. Retry it later.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Delete a PagerDuty integration
        api_instance.delete_pagerduty_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_pagerduty_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_servicenow_notification_integration**
> delete_servicenow_notification_integration(integration_id)

Delete a ServiceNow integration

Delete a ServiceNow integration, with its stored credentials.

Answers 409 `integration_in_use` while any notification channel delivers alerts through the
integration, including a channel that belongs to no audience. The detail lists those
channels.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Delete a ServiceNow integration
        api_instance.delete_servicenow_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_servicenow_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_slack_notification_integration**
> delete_slack_notification_integration(integration_id)

Disconnect a Slack notification integration

Disconnect Monte Carlo's alerting app from a Slack workspace.

The app stays installed in Slack until it is removed there. Monte Carlo's AI app keeps its
own connection to the workspace.

Answers 409 `integration_in_use` while any notification channel delivers alerts through the
workspace, and the detail lists those channels. An app installed across an Enterprise Grid
organization answers 409 `slack_organization_install`: disconnect it in the Monte Carlo
app.

An id that names no Slack integration in your account returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Disconnect a Slack notification integration
        api_instance.delete_slack_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_slack_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_slack_notification_settings**
> delete_slack_notification_settings(integration_id)

Reset a Slack workspace's alert settings

Restore a Slack workspace's default alert settings: no reply warning, and updates sent
to the channel.

The workspace stays connected.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Reset a Slack workspace's alert settings
        api_instance.delete_slack_notification_settings(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_slack_notification_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_webex_notification_integration**
> delete_webex_notification_integration(integration_id)

Delete a Webex integration

Delete a Webex integration and its stored bot token.

Answers 409 `integration_in_use` while any notification channel posts through the
integration, including a channel that belongs to no audience. The detail lists those
channels. Delete them, or point them at another integration, first.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Delete a Webex integration
        api_instance.delete_webex_notification_integration(integration_id)
    except Exception as e:
        print("Exception when calling NotificationsApi->delete_webex_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

void (empty response body)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**204** | No Content |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_azure_devops_notification_integration**
> AzureDevopsNotificationIntegrationOut get_azure_devops_notification_integration(integration_id)

Get an Azure DevOps integration

Get one Azure DevOps integration. Its credentials are never returned.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_notification_integration_out import AzureDevopsNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get an Azure DevOps integration
        api_response = api_instance.get_azure_devops_notification_integration(integration_id)
        print("The response of NotificationsApi->get_azure_devops_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_azure_devops_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**AzureDevopsNotificationIntegrationOut**](AzureDevopsNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_datadog_notification_integration**
> DatadogNotificationIntegrationOut get_datadog_notification_integration(integration_id)

Get a Datadog integration

Get one Datadog integration.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.datadog_notification_integration_out import DatadogNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a Datadog integration
        api_response = api_instance.get_datadog_notification_integration(integration_id)
        print("The response of NotificationsApi->get_datadog_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_datadog_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**DatadogNotificationIntegrationOut**](DatadogNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_jira_notification_integration**
> JiraNotificationIntegrationOut get_jira_notification_integration(integration_id)

Get a Jira integration

Get one Jira integration.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.jira_notification_integration_out import JiraNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a Jira integration
        api_response = api_instance.get_jira_notification_integration(integration_id)
        print("The response of NotificationsApi->get_jira_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_jira_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**JiraNotificationIntegrationOut**](JiraNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_msteams_notification_integration**
> MsTeamsNotificationIntegrationOut get_msteams_notification_integration(integration_id)

Get a Microsoft Teams notification integration

Get a Microsoft Teams team Monte Carlo's app is linked to.

An id that names no Microsoft Teams integration in your account returns 404, including the
id of another kind of integration.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.ms_teams_notification_integration_out import MsTeamsNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a Microsoft Teams notification integration
        api_response = api_instance.get_msteams_notification_integration(integration_id)
        print("The response of NotificationsApi->get_msteams_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_msteams_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**MsTeamsNotificationIntegrationOut**](MsTeamsNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_msteams_notification_integration_install_url**
> MsTeamsNotificationIntegrationInstallUrlOut get_msteams_notification_integration_install_url()

Get the Microsoft Teams app install URL

Get the address that adds Monte Carlo's app to a Microsoft Teams team.

Open it and add the app to a team. The app shows a security code in the team. Enter the code
in the Monte Carlo app to link the team to your account.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.ms_teams_notification_integration_install_url_out import MsTeamsNotificationIntegrationInstallUrlOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)

    try:
        # Get the Microsoft Teams app install URL
        api_response = api_instance.get_msteams_notification_integration_install_url()
        print("The response of NotificationsApi->get_msteams_notification_integration_install_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_msteams_notification_integration_install_url: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**MsTeamsNotificationIntegrationInstallUrlOut**](MsTeamsNotificationIntegrationInstallUrlOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_notification_integration**
> NotificationIntegrationOut get_notification_integration(integration_id)

Get a notification integration

Get one notification integration, of any kind.

An id that names no integration in your account returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.notification_integration_out import NotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a notification integration
        api_response = api_instance.get_notification_integration(integration_id)
        print("The response of NotificationsApi->get_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**NotificationIntegrationOut**](NotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_opsgenie_notification_integration**
> OpsgenieNotificationIntegrationOut get_opsgenie_notification_integration(integration_id)

Get an Opsgenie integration

Get one Opsgenie integration. The API key and webhook secret are never returned.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.opsgenie_notification_integration_out import OpsgenieNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get an Opsgenie integration
        api_response = api_instance.get_opsgenie_notification_integration(integration_id)
        print("The response of NotificationsApi->get_opsgenie_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_opsgenie_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**OpsgenieNotificationIntegrationOut**](OpsgenieNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_pagerduty_notification_integration**
> PagerDutyNotificationIntegrationOut get_pagerduty_notification_integration(integration_id)

Get a PagerDuty integration

Get one PagerDuty integration. The routing key and webhook secret are never returned.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.pager_duty_notification_integration_out import PagerDutyNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a PagerDuty integration
        api_response = api_instance.get_pagerduty_notification_integration(integration_id)
        print("The response of NotificationsApi->get_pagerduty_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_pagerduty_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**PagerDutyNotificationIntegrationOut**](PagerDutyNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_servicenow_notification_integration**
> ServiceNowNotificationIntegrationOut get_servicenow_notification_integration(integration_id)

Get a ServiceNow integration

Get one ServiceNow integration.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.service_now_notification_integration_out import ServiceNowNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a ServiceNow integration
        api_response = api_instance.get_servicenow_notification_integration(integration_id)
        print("The response of NotificationsApi->get_servicenow_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_servicenow_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**ServiceNowNotificationIntegrationOut**](ServiceNowNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_slack_notification_integration**
> SlackNotificationIntegrationOut get_slack_notification_integration(integration_id)

Get a Slack notification integration

Get a Slack workspace Monte Carlo's alerting app is installed in.

An id that names no Slack integration in your account returns 404, including the id of
another kind of integration.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.slack_notification_integration_out import SlackNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a Slack notification integration
        api_response = api_instance.get_slack_notification_integration(integration_id)
        print("The response of NotificationsApi->get_slack_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_slack_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**SlackNotificationIntegrationOut**](SlackNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_slack_notification_integration_by_workspace**
> SlackNotificationIntegrationOut get_slack_notification_integration_by_workspace(team_id=team_id, enterprise_id=enterprise_id)

Find a Slack notification integration by workspace

Find a Slack workspace Monte Carlo's alerting app is installed in, by its Slack ids.

Send exactly one of `team_id` and `enterprise_id`. A reinstall gives the workspace a new
id, and this finds it again.

Returns 404 when none of your Slack integrations matches. Returns 409
`slack_workspace_ambiguous` when more than one does, and the detail names their ids.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.slack_notification_integration_out import SlackNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    team_id = 'team_id_example' # str | The Slack workspace id, such as `T0123ABCD`. (optional)
    enterprise_id = 'enterprise_id_example' # str | The Enterprise Grid organization id, for an app installed across the whole organization. (optional)

    try:
        # Find a Slack notification integration by workspace
        api_response = api_instance.get_slack_notification_integration_by_workspace(team_id=team_id, enterprise_id=enterprise_id)
        print("The response of NotificationsApi->get_slack_notification_integration_by_workspace:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_slack_notification_integration_by_workspace: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **team_id** | **str**| The Slack workspace id, such as &#x60;T0123ABCD&#x60;. | [optional] 
 **enterprise_id** | **str**| The Enterprise Grid organization id, for an app installed across the whole organization. | [optional] 

### Return type

[**SlackNotificationIntegrationOut**](SlackNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_slack_notification_integration_install_url**
> SlackNotificationIntegrationInstallUrlOut get_slack_notification_integration_install_url()

Get the Slack app install URL

Get an address that installs Monte Carlo's alerting app in a Slack workspace.

Open it in a browser and choose the workspace. Each call returns a new address, which works
once.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.slack_notification_integration_install_url_out import SlackNotificationIntegrationInstallUrlOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)

    try:
        # Get the Slack app install URL
        api_response = api_instance.get_slack_notification_integration_install_url()
        print("The response of NotificationsApi->get_slack_notification_integration_install_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_slack_notification_integration_install_url: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**SlackNotificationIntegrationInstallUrlOut**](SlackNotificationIntegrationInstallUrlOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_slack_notification_settings**
> SlackNotificationSettingsOut get_slack_notification_settings(integration_id)

Get a Slack workspace's alert settings

Get how alerts behave in a Slack workspace.

A workspace whose settings can only be changed in the app returns 409
`slack_settings_unavailable`.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.slack_notification_settings_out import SlackNotificationSettingsOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a Slack workspace's alert settings
        api_response = api_instance.get_slack_notification_settings(integration_id)
        print("The response of NotificationsApi->get_slack_notification_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_slack_notification_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**SlackNotificationSettingsOut**](SlackNotificationSettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_webex_notification_integration**
> WebexNotificationIntegrationOut get_webex_notification_integration(integration_id)

Get a Webex integration

Get one Webex integration. The bot token is never returned.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.webex_notification_integration_out import WebexNotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.

    try:
        # Get a Webex integration
        api_response = api_instance.get_webex_notification_integration(integration_id)
        print("The response of NotificationsApi->get_webex_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->get_webex_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 

### Return type

[**WebexNotificationIntegrationOut**](WebexNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_azure_devops_notification_projects**
> AzureDevopsProjectsOut list_azure_devops_notification_projects(integration_id, search=search)

List the projects an Azure DevOps integration can see

List the projects in the integration's Azure DevOps organization.

The list stops at a fixed number of items, or early when Azure DevOps is slow or fails
partway, and then `truncated` is true. Narrow it with `search`, or try again. A slow search can
stop before it finds a match, and then the list is empty and `truncated` is true.

If Azure DevOps times out, cannot be reached or answers with a server error before any matching
project is found, this returns 503. It also returns 503 when Monte Carlo cannot reach its secret
store, or when Microsoft's sign-in service fails to renew an OAuth connection's token.
Credentials Azure DevOps rejects, and an OAuth connection that must be authorized again, return
409 `integration_credentials_invalid`. A listing Azure DevOps refuses returns 422. An id
that names an integration of another kind, or no integration in your account, returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_projects_out import AzureDevopsProjectsOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    search = 'search_example' # str | Only projects whose name contains this text, ignoring case. (optional)

    try:
        # List the projects an Azure DevOps integration can see
        api_response = api_instance.list_azure_devops_notification_projects(integration_id, search=search)
        print("The response of NotificationsApi->list_azure_devops_notification_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_azure_devops_notification_projects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **search** | **str**| Only projects whose name contains this text, ignoring case. | [optional] 

### Return type

[**AzureDevopsProjectsOut**](AzureDevopsProjectsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_azure_devops_notification_work_item_types**
> AzureDevopsWorkItemTypesOut list_azure_devops_notification_work_item_types(integration_id, project, search=search)

List the work item types in an Azure DevOps project

List the work item types in one project of the integration's Azure DevOps organization.

The list stops at a fixed number of items, and then `truncated` is true. If the request runs
short of time before Azure DevOps is asked, the list is empty and `truncated` is true. Try
again. Azure DevOps lists every type in one call, so when it cannot be reached, answers with a
server error or does not answer in time, this returns 503. It also returns 503 when Monte Carlo
cannot reach its secret store, or when Microsoft's sign-in service fails to renew an OAuth
connection's token. Credentials Azure DevOps rejects, and an OAuth connection that must be
authorized again, return 409 `integration_credentials_invalid`. A project Azure DevOps does not
show the integration returns 422. An id that names an integration of another kind, or no
integration in your account, returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_work_item_types_out import AzureDevopsWorkItemTypesOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    project = 'project_example' # str | The project's name or id, as the projects list returns it.
    search = 'search_example' # str | Only work item types whose name contains this text, ignoring case. (optional)

    try:
        # List the work item types in an Azure DevOps project
        api_response = api_instance.list_azure_devops_notification_work_item_types(integration_id, project, search=search)
        print("The response of NotificationsApi->list_azure_devops_notification_work_item_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_azure_devops_notification_work_item_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **project** | **str**| The project&#39;s name or id, as the projects list returns it. | 
 **search** | **str**| Only work item types whose name contains this text, ignoring case. | [optional] 

### Return type

[**AzureDevopsWorkItemTypesOut**](AzureDevopsWorkItemTypesOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_datadog_notification_integration_incident_types**
> DatadogIncidentTypesOut list_datadog_notification_integration_incident_types(integration_id, search=search)

List a Datadog integration's incident types

List the incident types configured in the Datadog account, by name.

Use a type's `id` as `default_incident_type_id`. The list stops at a fixed number of items,
or early when Datadog is slow, and then `truncated` is true. Narrow it with `search`. If
Datadog times out, cannot be reached or answers with a server error, this returns 503. Keys
Datadog rejects, or an application key without the `incident_settings_read` scope, return
409 `integration_credentials_invalid`. Another refusal from Datadog returns 422.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.datadog_incident_types_out import DatadogIncidentTypesOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    search = 'search_example' # str | Only incident types whose name contains this text, ignoring case. (optional)

    try:
        # List a Datadog integration's incident types
        api_response = api_instance.list_datadog_notification_integration_incident_types(integration_id, search=search)
        print("The response of NotificationsApi->list_datadog_notification_integration_incident_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_datadog_notification_integration_incident_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **search** | **str**| Only incident types whose name contains this text, ignoring case. | [optional] 

### Return type

[**DatadogIncidentTypesOut**](DatadogIncidentTypesOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_jira_notification_integration_issue_types**
> JiraIssueTypesOut list_jira_notification_integration_issue_types(integration_id, project_id, search=search)

List the issue types of a Jira project

List the issue types a ticket in one Jira project can have, by name. Subtask types are
left out.

Use a type's `id` in `default_ticket_fields`. The list stops at a fixed number of items, or
early when Jira is slow, and then `truncated` is true. A project the integration cannot see,
a server URL Jira does not answer at, or another refusal from Jira, returns 422. If Jira
times out, cannot be reached or answers with a server error, this returns 503. Credentials
Jira rejects return 409 `integration_credentials_invalid`. If the Jira site's IP allowlist
blocks Monte Carlo, this returns 422 with a message that says so.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.jira_issue_types_out import JiraIssueTypesOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    project_id = 'project_id_example' # str | The project whose issue types to list, by the `id` `list_jira_notification_integration_projects` returns.
    search = 'search_example' # str | Only issue types whose name contains this text, ignoring case. (optional)

    try:
        # List the issue types of a Jira project
        api_response = api_instance.list_jira_notification_integration_issue_types(integration_id, project_id, search=search)
        print("The response of NotificationsApi->list_jira_notification_integration_issue_types:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_jira_notification_integration_issue_types: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **project_id** | **str**| The project whose issue types to list, by the &#x60;id&#x60; &#x60;list_jira_notification_integration_projects&#x60; returns. | 
 **search** | **str**| Only issue types whose name contains this text, ignoring case. | [optional] 

### Return type

[**JiraIssueTypesOut**](JiraIssueTypesOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_jira_notification_integration_projects**
> JiraProjectsOut list_jira_notification_integration_projects(integration_id, search=search)

List the projects a Jira integration can see

List the Jira projects the integration's user can see, by name.

Use a project's `id` in `default_ticket_fields`, or to list its issue types. The list stops
at a fixed number of items, or early when Jira is slow, and then `truncated` is true. Narrow
it with `search`. If Jira times out, cannot be reached or answers with a server error, this
returns 503. Credentials Jira rejects return 409 `integration_credentials_invalid`. If the
Jira site's IP allowlist blocks Monte Carlo, this returns 422 with a message that says so. A
server URL Jira does not answer at, or another refusal from Jira, returns 422.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.jira_projects_out import JiraProjectsOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    search = 'search_example' # str | Only projects whose name contains this text, ignoring case. (optional)

    try:
        # List the projects a Jira integration can see
        api_response = api_instance.list_jira_notification_integration_projects(integration_id, search=search)
        print("The response of NotificationsApi->list_jira_notification_integration_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_jira_notification_integration_projects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **search** | **str**| Only projects whose name contains this text, ignoring case. | [optional] 

### Return type

[**JiraProjectsOut**](JiraProjectsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_msteams_notification_integration_channels**
> MsTeamsChannelsOut list_msteams_notification_integration_channels(integration_id, search=search)

List a Microsoft Teams team's channels

List the channels in a Microsoft Teams team that alerts can be sent to, by name.

The list stops at a fixed number of channels, and then `truncated` is true. Narrow it with
`search`. When the request runs out of time before Teams answers, the list is empty and
`truncated` is true; try again. If Teams times out, cannot be reached or answers with a
server error, this returns 503. When Teams refuses Monte Carlo's app access to the team or
no longer finds it, this returns 409 `integration_credentials_invalid`: add the app to the
team again.

An id that names no Microsoft Teams integration in your account returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.ms_teams_channels_out import MsTeamsChannelsOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    search = 'search_example' # str | Only channels whose name contains this text, ignoring case. (optional)

    try:
        # List a Microsoft Teams team's channels
        api_response = api_instance.list_msteams_notification_integration_channels(integration_id, search=search)
        print("The response of NotificationsApi->list_msteams_notification_integration_channels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_msteams_notification_integration_channels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **search** | **str**| Only channels whose name contains this text, ignoring case. | [optional] 

### Return type

[**MsTeamsChannelsOut**](MsTeamsChannelsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_notification_integrations**
> List[NotificationIntegrationOut] list_notification_integrations(kind=kind, search=search)

List notification integrations

List the notification integrations in your account, of every kind.

Integrations are sorted by kind, then by name.

The list is not paged. An account holds a few integrations in normal use.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.notification_integration_out import NotificationIntegrationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    kind = pycarlo2.NotificationIntegrationKind() # NotificationIntegrationKind | Only integrations with the tool of this kind. (optional)
    search = 'search_example' # str | Only integrations whose name contains this text, ignoring case. (optional)

    try:
        # List notification integrations
        api_response = api_instance.list_notification_integrations(kind=kind, search=search)
        print("The response of NotificationsApi->list_notification_integrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_notification_integrations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | [**NotificationIntegrationKind**](.md)| Only integrations with the tool of this kind. | [optional] 
 **search** | **str**| Only integrations whose name contains this text, ignoring case. | [optional] 

### Return type

[**List[NotificationIntegrationOut]**](NotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_servicenow_notification_integration_incident_fields**
> ServiceNowIncidentFieldsOut list_servicenow_notification_integration_incident_fields(integration_id, search=search)

List the incident fields a ServiceNow integration can fill in

List the incident fields Monte Carlo can fill in on the ServiceNow instance, by label.

Use a field's `id` as a key in `default_incident_fields`. Read-only fields are left out. An
integration with `supports_fetch_fields` off returns an empty list. The list stops at a
fixed number of items, or early when ServiceNow is slow, and then `truncated` is true.
Narrow it with `search`. If ServiceNow times out, cannot be reached, is offline or answers
with a server error, this returns 503. Credentials ServiceNow rejects, or a user without
access to the field tables, return 409 `integration_credentials_invalid`. A hibernating
instance, or another refusal from ServiceNow, returns 422.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.service_now_incident_fields_out import ServiceNowIncidentFieldsOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    search = 'search_example' # str | Only fields whose label contains this text, ignoring case. (optional)

    try:
        # List the incident fields a ServiceNow integration can fill in
        api_response = api_instance.list_servicenow_notification_integration_incident_fields(integration_id, search=search)
        print("The response of NotificationsApi->list_servicenow_notification_integration_incident_fields:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_servicenow_notification_integration_incident_fields: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **search** | **str**| Only fields whose label contains this text, ignoring case. | [optional] 

### Return type

[**ServiceNowIncidentFieldsOut**](ServiceNowIncidentFieldsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **list_slack_notification_integration_channels**
> SlackChannelsOut list_slack_notification_integration_channels(integration_id, search=search)

List a Slack workspace's channels

List the channels in a Slack workspace that alerts can be sent to, by name.

The list is what Monte Carlo last read from Slack, so a channel created moments ago can be
missing. It stops at a fixed number of channels, and then `truncated` is true. Narrow it
with `search`.

An id that names no Slack integration in your account returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.slack_channels_out import SlackChannelsOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    search = 'search_example' # str | Only channels whose name contains this text, ignoring case. (optional)

    try:
        # List a Slack workspace's channels
        api_response = api_instance.list_slack_notification_integration_channels(integration_id, search=search)
        print("The response of NotificationsApi->list_slack_notification_integration_channels:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->list_slack_notification_integration_channels: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **search** | **str**| Only channels whose name contains this text, ignoring case. | [optional] 

### Return type

[**SlackChannelsOut**](SlackChannelsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_azure_devops_notification_integration**
> AzureDevopsNotificationIntegrationOut update_azure_devops_notification_integration(integration_id, azure_devops_notification_integration_patch)

Update an Azure DevOps integration

Rename an Azure DevOps integration, move it to another organization, or replace its
credentials with a new personal access token.

Only the fields you send change. A field left out keeps its value. Sending an empty body
leaves the integration as it is and returns it.

A new token is checked against the organization before it is saved. A token Azure DevOps
refuses returns 422 and the integration keeps its credentials. An integration connected with
OAuth switches to the token. A new organization needs a new token sent with it, or it
returns 422: the stored credentials are never sent to another organization. An integration
connected with OAuth can't move to another organization, even with a new token. That 422
has the code `requires_reauthorization`: authorize the integration again for the new
organization in the app.

Answers 503 when Azure DevOps or Monte Carlo's secret store is unavailable. Nothing has
changed, so retry it later.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_notification_integration_out import AzureDevopsNotificationIntegrationOut
from pycarlo2.models.azure_devops_notification_integration_patch import AzureDevopsNotificationIntegrationPatch
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    azure_devops_notification_integration_patch = pycarlo2.AzureDevopsNotificationIntegrationPatch() # AzureDevopsNotificationIntegrationPatch | 

    try:
        # Update an Azure DevOps integration
        api_response = api_instance.update_azure_devops_notification_integration(integration_id, azure_devops_notification_integration_patch)
        print("The response of NotificationsApi->update_azure_devops_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_azure_devops_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **azure_devops_notification_integration_patch** | [**AzureDevopsNotificationIntegrationPatch**](AzureDevopsNotificationIntegrationPatch.md)|  | 

### Return type

[**AzureDevopsNotificationIntegrationOut**](AzureDevopsNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_datadog_notification_integration**
> DatadogNotificationIntegrationOut update_datadog_notification_integration(integration_id, datadog_notification_integration_patch)

Update a Datadog integration

Change a Datadog integration. A field you leave out keeps its value.

New keys are sent together and replace the stored ones. They are not checked against
Datadog. Changing `site` requires sending both keys again, so stored keys are never sent
to another site. Sending an empty body leaves the integration as it is and returns it.
When Monte Carlo cannot reach its secret store, the call returns 503 and nothing is saved.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.datadog_notification_integration_out import DatadogNotificationIntegrationOut
from pycarlo2.models.datadog_notification_integration_patch import DatadogNotificationIntegrationPatch
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    datadog_notification_integration_patch = pycarlo2.DatadogNotificationIntegrationPatch() # DatadogNotificationIntegrationPatch | 

    try:
        # Update a Datadog integration
        api_response = api_instance.update_datadog_notification_integration(integration_id, datadog_notification_integration_patch)
        print("The response of NotificationsApi->update_datadog_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_datadog_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **datadog_notification_integration_patch** | [**DatadogNotificationIntegrationPatch**](DatadogNotificationIntegrationPatch.md)|  | 

### Return type

[**DatadogNotificationIntegrationOut**](DatadogNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_jira_notification_integration**
> JiraNotificationIntegrationOut update_jira_notification_integration(integration_id, jira_notification_integration_patch)

Update a Jira integration

Change a Jira integration. A field you leave out keeps its value.

A new token is checked against Jira before it is saved, and one Jira refuses returns 422.
Changing `server_url` requires sending `token` again, so a stored token is never sent to
a new address. Sending an empty body leaves the integration as it is and returns it.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.jira_notification_integration_out import JiraNotificationIntegrationOut
from pycarlo2.models.jira_notification_integration_patch import JiraNotificationIntegrationPatch
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    jira_notification_integration_patch = pycarlo2.JiraNotificationIntegrationPatch() # JiraNotificationIntegrationPatch | 

    try:
        # Update a Jira integration
        api_response = api_instance.update_jira_notification_integration(integration_id, jira_notification_integration_patch)
        print("The response of NotificationsApi->update_jira_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_jira_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **jira_notification_integration_patch** | [**JiraNotificationIntegrationPatch**](JiraNotificationIntegrationPatch.md)|  | 

### Return type

[**JiraNotificationIntegrationOut**](JiraNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_opsgenie_notification_integration**
> OpsgenieNotificationIntegrationOut update_opsgenie_notification_integration(integration_id, opsgenie_notification_integration_patch)

Update an Opsgenie integration

Rename an Opsgenie integration, replace its API key or region, or change its webhook.

Only the fields you send change. A field left out keeps its value. Sending an empty body
leaves the integration as it is and returns it. A new `region` needs a new `api_key` in the
same request, or a 422 `secret_required_for_endpoint_change` answers. Nothing is sent to
Opsgenie: check a new key first with the validate operation.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.opsgenie_notification_integration_out import OpsgenieNotificationIntegrationOut
from pycarlo2.models.opsgenie_notification_integration_patch import OpsgenieNotificationIntegrationPatch
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    opsgenie_notification_integration_patch = pycarlo2.OpsgenieNotificationIntegrationPatch() # OpsgenieNotificationIntegrationPatch | 

    try:
        # Update an Opsgenie integration
        api_response = api_instance.update_opsgenie_notification_integration(integration_id, opsgenie_notification_integration_patch)
        print("The response of NotificationsApi->update_opsgenie_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_opsgenie_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **opsgenie_notification_integration_patch** | [**OpsgenieNotificationIntegrationPatch**](OpsgenieNotificationIntegrationPatch.md)|  | 

### Return type

[**OpsgenieNotificationIntegrationOut**](OpsgenieNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_pagerduty_notification_integration**
> PagerDutyNotificationIntegrationOut update_pagerduty_notification_integration(integration_id, pager_duty_notification_integration_patch)

Update a PagerDuty integration

Rename a PagerDuty integration, replace its routing key or webhook secret, or turn its
webhook on or off.

Only the fields you send change. A field left out keeps its value. Sending an empty body
leaves the integration as it is and returns it. Nothing is sent to PagerDuty: check a new key
first with the validate operation.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.pager_duty_notification_integration_out import PagerDutyNotificationIntegrationOut
from pycarlo2.models.pager_duty_notification_integration_patch import PagerDutyNotificationIntegrationPatch
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    pager_duty_notification_integration_patch = pycarlo2.PagerDutyNotificationIntegrationPatch() # PagerDutyNotificationIntegrationPatch | 

    try:
        # Update a PagerDuty integration
        api_response = api_instance.update_pagerduty_notification_integration(integration_id, pager_duty_notification_integration_patch)
        print("The response of NotificationsApi->update_pagerduty_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_pagerduty_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **pager_duty_notification_integration_patch** | [**PagerDutyNotificationIntegrationPatch**](PagerDutyNotificationIntegrationPatch.md)|  | 

### Return type

[**PagerDutyNotificationIntegrationOut**](PagerDutyNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_servicenow_notification_integration**
> ServiceNowNotificationIntegrationOut update_servicenow_notification_integration(integration_id, service_now_notification_integration_patch)

Update a ServiceNow integration

Change a ServiceNow integration. A field you leave out keeps its value.

A new password or client secret replaces the stored credentials, and is not checked
against ServiceNow. A new `auth_type`, username or client ID needs the secret sent with
it. Changing `instance_name`, `oauth_token_endpoint` or `api_base_url` requires sending
the secret again, so a stored secret is never sent to a new address. Sending an empty body
leaves the integration as it is and returns it. When Monte Carlo cannot reach its secret
store, the call returns 503 and nothing is saved.

An id that names an integration of another kind, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.service_now_notification_integration_out import ServiceNowNotificationIntegrationOut
from pycarlo2.models.service_now_notification_integration_patch import ServiceNowNotificationIntegrationPatch
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    service_now_notification_integration_patch = pycarlo2.ServiceNowNotificationIntegrationPatch() # ServiceNowNotificationIntegrationPatch | 

    try:
        # Update a ServiceNow integration
        api_response = api_instance.update_servicenow_notification_integration(integration_id, service_now_notification_integration_patch)
        print("The response of NotificationsApi->update_servicenow_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_servicenow_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **service_now_notification_integration_patch** | [**ServiceNowNotificationIntegrationPatch**](ServiceNowNotificationIntegrationPatch.md)|  | 

### Return type

[**ServiceNowNotificationIntegrationOut**](ServiceNowNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_slack_notification_settings**
> SlackNotificationSettingsOut update_slack_notification_settings(integration_id, slack_notification_settings_patch)

Update a Slack workspace's alert settings

Change how alerts behave in a Slack workspace.

Only the fields you send change. An empty body returns the settings as they are.

A workspace whose settings can only be changed in the app returns 409
`slack_settings_unavailable`.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.slack_notification_settings_out import SlackNotificationSettingsOut
from pycarlo2.models.slack_notification_settings_patch import SlackNotificationSettingsPatch
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    slack_notification_settings_patch = pycarlo2.SlackNotificationSettingsPatch() # SlackNotificationSettingsPatch | 

    try:
        # Update a Slack workspace's alert settings
        api_response = api_instance.update_slack_notification_settings(integration_id, slack_notification_settings_patch)
        print("The response of NotificationsApi->update_slack_notification_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_slack_notification_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **slack_notification_settings_patch** | [**SlackNotificationSettingsPatch**](SlackNotificationSettingsPatch.md)|  | 

### Return type

[**SlackNotificationSettingsOut**](SlackNotificationSettingsOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**409** | Conflict |  -  |
**422** | Unprocessable Entity |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_webex_notification_integration**
> WebexNotificationIntegrationOut update_webex_notification_integration(integration_id, webex_notification_integration_patch)

Update a Webex integration

Rename a Webex integration, or replace its bot token.

Only the fields you send change. A field left out keeps its value. Sending an empty body
leaves the integration as it is and returns it.

Answers 503 when a new token can't be stored because Monte Carlo's secret store is
unavailable. Nothing has changed, so retry it later.

An id that names an integration of another kind, or no integration in your account, returns
404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.webex_notification_integration_out import WebexNotificationIntegrationOut
from pycarlo2.models.webex_notification_integration_patch import WebexNotificationIntegrationPatch
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the notification integration, as returned when it is created or listed.
    webex_notification_integration_patch = pycarlo2.WebexNotificationIntegrationPatch() # WebexNotificationIntegrationPatch | 

    try:
        # Update a Webex integration
        api_response = api_instance.update_webex_notification_integration(integration_id, webex_notification_integration_patch)
        print("The response of NotificationsApi->update_webex_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->update_webex_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the notification integration, as returned when it is created or listed. | 
 **webex_notification_integration_patch** | [**WebexNotificationIntegrationPatch**](WebexNotificationIntegrationPatch.md)|  | 

### Return type

[**WebexNotificationIntegrationOut**](WebexNotificationIntegrationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**404** | Not Found |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_azure_devops_notification_integration**
> NotificationIntegrationValidationOut validate_azure_devops_notification_integration(azure_devops_notification_integration_validate_in)

Check an Azure DevOps personal access token

Check a personal access token against an Azure DevOps organization without saving
anything.

Answers 200 whether or not Azure DevOps accepts the token: `ok` says which, and `message`
says what to do next. Answers 503 when Azure DevOps times out, cannot be reached, is rate
limiting the token or fails. Retry it later.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_notification_integration_validate_in import AzureDevopsNotificationIntegrationValidateIn
from pycarlo2.models.notification_integration_validation_out import NotificationIntegrationValidationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    azure_devops_notification_integration_validate_in = pycarlo2.AzureDevopsNotificationIntegrationValidateIn() # AzureDevopsNotificationIntegrationValidateIn | 

    try:
        # Check an Azure DevOps personal access token
        api_response = api_instance.validate_azure_devops_notification_integration(azure_devops_notification_integration_validate_in)
        print("The response of NotificationsApi->validate_azure_devops_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->validate_azure_devops_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **azure_devops_notification_integration_validate_in** | [**AzureDevopsNotificationIntegrationValidateIn**](AzureDevopsNotificationIntegrationValidateIn.md)|  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_datadog_notification_integration**
> NotificationIntegrationValidationOut validate_datadog_notification_integration(datadog_notification_integration_validate_in)

Check Datadog keys

Check the keys against Datadog, and that the application key has the scopes Monte Carlo
needs, without saving them.

Answers 200 whether or not Datadog accepts them: `ok` says which, and `message` says what
went wrong. When Datadog does not answer in time, or is unavailable, the call returns 503.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.datadog_notification_integration_validate_in import DatadogNotificationIntegrationValidateIn
from pycarlo2.models.notification_integration_validation_out import NotificationIntegrationValidationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    datadog_notification_integration_validate_in = pycarlo2.DatadogNotificationIntegrationValidateIn() # DatadogNotificationIntegrationValidateIn | 

    try:
        # Check Datadog keys
        api_response = api_instance.validate_datadog_notification_integration(datadog_notification_integration_validate_in)
        print("The response of NotificationsApi->validate_datadog_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->validate_datadog_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **datadog_notification_integration_validate_in** | [**DatadogNotificationIntegrationValidateIn**](DatadogNotificationIntegrationValidateIn.md)|  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_jira_notification_integration**
> NotificationIntegrationValidationOut validate_jira_notification_integration(jira_notification_integration_validate_in)

Check Jira sign-in details

Sign in to Jira with the details, without saving them.

Answers 200 whether or not Jira accepts them: `ok` says which, and `message` says what
went wrong. When Jira does not answer in time, or is unavailable, the call returns 503.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.jira_notification_integration_validate_in import JiraNotificationIntegrationValidateIn
from pycarlo2.models.notification_integration_validation_out import NotificationIntegrationValidationOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    jira_notification_integration_validate_in = pycarlo2.JiraNotificationIntegrationValidateIn() # JiraNotificationIntegrationValidateIn | 

    try:
        # Check Jira sign-in details
        api_response = api_instance.validate_jira_notification_integration(jira_notification_integration_validate_in)
        print("The response of NotificationsApi->validate_jira_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->validate_jira_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **jira_notification_integration_validate_in** | [**JiraNotificationIntegrationValidateIn**](JiraNotificationIntegrationValidateIn.md)|  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_opsgenie_notification_integration**
> NotificationIntegrationValidationOut validate_opsgenie_notification_integration(opsgenie_notification_integration_validate_in)

Check an Opsgenie API key

Check that Opsgenie accepts an API key in a region, without saving anything.

The check only reads, so it never creates or changes an Opsgenie alert. It confirms Opsgenie
knows the key, not that the key may create alerts. Answers 200 whether or not Opsgenie
accepts the key: `ok` says which, and `message` says what to do next. Answers 503 when
Opsgenie times out, cannot be reached, is rate limiting the key or fails. Retry it later.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.notification_integration_validation_out import NotificationIntegrationValidationOut
from pycarlo2.models.opsgenie_notification_integration_validate_in import OpsgenieNotificationIntegrationValidateIn
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    opsgenie_notification_integration_validate_in = pycarlo2.OpsgenieNotificationIntegrationValidateIn() # OpsgenieNotificationIntegrationValidateIn | 

    try:
        # Check an Opsgenie API key
        api_response = api_instance.validate_opsgenie_notification_integration(opsgenie_notification_integration_validate_in)
        print("The response of NotificationsApi->validate_opsgenie_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->validate_opsgenie_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **opsgenie_notification_integration_validate_in** | [**OpsgenieNotificationIntegrationValidateIn**](OpsgenieNotificationIntegrationValidateIn.md)|  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_pagerduty_notification_integration**
> NotificationIntegrationValidationOut validate_pagerduty_notification_integration(pager_duty_notification_integration_validate_in)

Check a PagerDuty routing key

Check that a routing key has the right format, without saving anything.

Only the format is checked. PagerDuty accepts an event for any well-formed key, so it cannot
confirm the key until Monte Carlo sends an alert through it. Nothing is sent to PagerDuty.
Answers 200 with `ok` true for a well-formed key, and 422 for a malformed one.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.notification_integration_validation_out import NotificationIntegrationValidationOut
from pycarlo2.models.pager_duty_notification_integration_validate_in import PagerDutyNotificationIntegrationValidateIn
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    pager_duty_notification_integration_validate_in = pycarlo2.PagerDutyNotificationIntegrationValidateIn() # PagerDutyNotificationIntegrationValidateIn | 

    try:
        # Check a PagerDuty routing key
        api_response = api_instance.validate_pagerduty_notification_integration(pager_duty_notification_integration_validate_in)
        print("The response of NotificationsApi->validate_pagerduty_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->validate_pagerduty_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pager_duty_notification_integration_validate_in** | [**PagerDutyNotificationIntegrationValidateIn**](PagerDutyNotificationIntegrationValidateIn.md)|  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_servicenow_notification_integration**
> NotificationIntegrationValidationOut validate_servicenow_notification_integration(service_now_notification_integration_validate_in)

Check ServiceNow sign-in details

Sign in to ServiceNow with the details, without saving them.

Answers 200 whether or not ServiceNow accepts them: `ok` says which, and `message` says
what went wrong. When ServiceNow does not answer in time, is unavailable or offline, the
call returns 503.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.notification_integration_validation_out import NotificationIntegrationValidationOut
from pycarlo2.models.service_now_notification_integration_validate_in import ServiceNowNotificationIntegrationValidateIn
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    service_now_notification_integration_validate_in = pycarlo2.ServiceNowNotificationIntegrationValidateIn() # ServiceNowNotificationIntegrationValidateIn | 

    try:
        # Check ServiceNow sign-in details
        api_response = api_instance.validate_servicenow_notification_integration(service_now_notification_integration_validate_in)
        print("The response of NotificationsApi->validate_servicenow_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->validate_servicenow_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **service_now_notification_integration_validate_in** | [**ServiceNowNotificationIntegrationValidateIn**](ServiceNowNotificationIntegrationValidateIn.md)|  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **validate_webex_notification_integration**
> NotificationIntegrationValidationOut validate_webex_notification_integration(webex_notification_integration_validate_in)

Check a Webex bot token

Check a bot token against Webex without saving anything.

Answers 200 whether or not Webex accepts the token: `ok` says which, and `message` says what
to do next. Answers 503 when Webex times out, cannot be reached, is rate limiting the token
or fails. Retry it later.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.notification_integration_validation_out import NotificationIntegrationValidationOut
from pycarlo2.models.webex_notification_integration_validate_in import WebexNotificationIntegrationValidateIn
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.NotificationsApi(api_client)
    webex_notification_integration_validate_in = pycarlo2.WebexNotificationIntegrationValidateIn() # WebexNotificationIntegrationValidateIn | 

    try:
        # Check a Webex bot token
        api_response = api_instance.validate_webex_notification_integration(webex_notification_integration_validate_in)
        print("The response of NotificationsApi->validate_webex_notification_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling NotificationsApi->validate_webex_notification_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **webex_notification_integration_validate_in** | [**WebexNotificationIntegrationValidateIn**](WebexNotificationIntegrationValidateIn.md)|  | 

### Return type

[**NotificationIntegrationValidationOut**](NotificationIntegrationValidationOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

