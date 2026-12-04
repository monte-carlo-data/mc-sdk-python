# pycarlo2.CodeRepositoriesApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**create_azure_devops_code_repository_integration**](CodeRepositoriesApi.md#create_azure_devops_code_repository_integration) | **POST** /api/v2/code-repositories/integrations/azure-devops | Create an Azure DevOps integration
[**delete_azure_devops_code_repository_integration**](CodeRepositoriesApi.md#delete_azure_devops_code_repository_integration) | **DELETE** /api/v2/code-repositories/integrations/azure-devops/{integration_id} | Delete an Azure DevOps integration
[**delete_azure_devops_code_repository_settings**](CodeRepositoriesApi.md#delete_azure_devops_code_repository_settings) | **DELETE** /api/v2/code-repositories/integrations/azure-devops/{integration_id}/settings | Reset an Azure DevOps integration&#39;s settings
[**delete_bitbucket_code_repository_integration**](CodeRepositoriesApi.md#delete_bitbucket_code_repository_integration) | **DELETE** /api/v2/code-repositories/integrations/bitbucket/{integration_id} | Delete a Bitbucket integration
[**delete_bitbucket_code_repository_settings**](CodeRepositoriesApi.md#delete_bitbucket_code_repository_settings) | **DELETE** /api/v2/code-repositories/integrations/bitbucket/{integration_id}/settings | Reset a Bitbucket integration&#39;s settings
[**delete_code_repository_integration**](CodeRepositoriesApi.md#delete_code_repository_integration) | **DELETE** /api/v2/code-repositories/integrations/{integration_id} | Delete a code repository integration
[**delete_github_code_repository_integration**](CodeRepositoriesApi.md#delete_github_code_repository_integration) | **DELETE** /api/v2/code-repositories/integrations/github/{integration_id} | Delete a GitHub integration
[**delete_github_code_repository_settings**](CodeRepositoriesApi.md#delete_github_code_repository_settings) | **DELETE** /api/v2/code-repositories/integrations/github/{integration_id}/settings | Reset a GitHub integration&#39;s settings
[**delete_gitlab_code_repository_integration**](CodeRepositoriesApi.md#delete_gitlab_code_repository_integration) | **DELETE** /api/v2/code-repositories/integrations/gitlab/{integration_id} | Delete a GitLab integration
[**delete_gitlab_code_repository_settings**](CodeRepositoriesApi.md#delete_gitlab_code_repository_settings) | **DELETE** /api/v2/code-repositories/integrations/gitlab/{integration_id}/settings | Reset a GitLab integration&#39;s settings
[**get_azure_devops_code_repository_integration**](CodeRepositoriesApi.md#get_azure_devops_code_repository_integration) | **GET** /api/v2/code-repositories/integrations/azure-devops/{integration_id} | Get an Azure DevOps integration
[**get_azure_devops_code_repository_settings**](CodeRepositoriesApi.md#get_azure_devops_code_repository_settings) | **GET** /api/v2/code-repositories/integrations/azure-devops/{integration_id}/settings | Get an Azure DevOps integration&#39;s settings
[**get_bitbucket_code_repository_integration**](CodeRepositoriesApi.md#get_bitbucket_code_repository_integration) | **GET** /api/v2/code-repositories/integrations/bitbucket/{integration_id} | Get a Bitbucket integration
[**get_bitbucket_code_repository_settings**](CodeRepositoriesApi.md#get_bitbucket_code_repository_settings) | **GET** /api/v2/code-repositories/integrations/bitbucket/{integration_id}/settings | Get a Bitbucket integration&#39;s settings
[**get_code_repository_integration**](CodeRepositoriesApi.md#get_code_repository_integration) | **GET** /api/v2/code-repositories/integrations/{integration_id} | Get a code repository integration
[**get_github_code_repository_install_url**](CodeRepositoriesApi.md#get_github_code_repository_install_url) | **GET** /api/v2/code-repositories/integrations/github/install-url | Get the GitHub app install URL
[**get_github_code_repository_integration**](CodeRepositoriesApi.md#get_github_code_repository_integration) | **GET** /api/v2/code-repositories/integrations/github/{integration_id} | Get a GitHub integration
[**get_github_code_repository_settings**](CodeRepositoriesApi.md#get_github_code_repository_settings) | **GET** /api/v2/code-repositories/integrations/github/{integration_id}/settings | Get a GitHub integration&#39;s settings
[**get_gitlab_code_repository_integration**](CodeRepositoriesApi.md#get_gitlab_code_repository_integration) | **GET** /api/v2/code-repositories/integrations/gitlab/{integration_id} | Get a GitLab integration
[**get_gitlab_code_repository_settings**](CodeRepositoriesApi.md#get_gitlab_code_repository_settings) | **GET** /api/v2/code-repositories/integrations/gitlab/{integration_id}/settings | Get a GitLab integration&#39;s settings
[**list_azure_devops_code_repository_projects**](CodeRepositoriesApi.md#list_azure_devops_code_repository_projects) | **GET** /api/v2/code-repositories/integrations/azure-devops/{integration_id}/available-repositories | List the Azure DevOps repositories an integration can see
[**list_bitbucket_code_repository_repos**](CodeRepositoriesApi.md#list_bitbucket_code_repository_repos) | **GET** /api/v2/code-repositories/integrations/bitbucket/{integration_id}/available-repositories | List the repositories in a Bitbucket workspace
[**list_code_repository_integrations**](CodeRepositoriesApi.md#list_code_repository_integrations) | **GET** /api/v2/code-repositories/integrations | List code repository integrations
[**list_gitlab_code_repository_projects**](CodeRepositoriesApi.md#list_gitlab_code_repository_projects) | **GET** /api/v2/code-repositories/integrations/gitlab/{integration_id}/available-repositories | List the GitLab projects an integration can see
[**update_azure_devops_code_repository_integration**](CodeRepositoriesApi.md#update_azure_devops_code_repository_integration) | **PATCH** /api/v2/code-repositories/integrations/azure-devops/{integration_id} | Update an Azure DevOps integration
[**update_azure_devops_code_repository_settings**](CodeRepositoriesApi.md#update_azure_devops_code_repository_settings) | **PATCH** /api/v2/code-repositories/integrations/azure-devops/{integration_id}/settings | Update an Azure DevOps integration&#39;s settings
[**update_bitbucket_code_repository_settings**](CodeRepositoriesApi.md#update_bitbucket_code_repository_settings) | **PATCH** /api/v2/code-repositories/integrations/bitbucket/{integration_id}/settings | Update a Bitbucket integration&#39;s settings
[**update_github_code_repository_integration**](CodeRepositoriesApi.md#update_github_code_repository_integration) | **PATCH** /api/v2/code-repositories/integrations/github/{integration_id} | Update a GitHub integration
[**update_github_code_repository_settings**](CodeRepositoriesApi.md#update_github_code_repository_settings) | **PATCH** /api/v2/code-repositories/integrations/github/{integration_id}/settings | Update a GitHub integration&#39;s settings
[**update_gitlab_code_repository_integration**](CodeRepositoriesApi.md#update_gitlab_code_repository_integration) | **PATCH** /api/v2/code-repositories/integrations/gitlab/{integration_id} | Update a GitLab integration
[**update_gitlab_code_repository_settings**](CodeRepositoriesApi.md#update_gitlab_code_repository_settings) | **PATCH** /api/v2/code-repositories/integrations/gitlab/{integration_id}/settings | Update a GitLab integration&#39;s settings


# **create_azure_devops_code_repository_integration**
> CodeRepositoryIntegrationOut create_azure_devops_code_repository_integration(azure_devops_code_repository_integration_in)

Create an Azure DevOps integration

Connect an Azure DevOps organization with a personal access token.

Monte Carlo checks the token against the organization before saving it. A token Azure
DevOps refuses, or an organization it does not know, returns 422 and nothing is saved.
The token is never returned. To connect with OAuth, use the app.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_code_repository_integration_in import AzureDevopsCodeRepositoryIntegrationIn
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    azure_devops_code_repository_integration_in = pycarlo2.AzureDevopsCodeRepositoryIntegrationIn() # AzureDevopsCodeRepositoryIntegrationIn | 

    try:
        # Create an Azure DevOps integration
        api_response = api_instance.create_azure_devops_code_repository_integration(azure_devops_code_repository_integration_in)
        print("The response of CodeRepositoriesApi->create_azure_devops_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->create_azure_devops_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **azure_devops_code_repository_integration_in** | [**AzureDevopsCodeRepositoryIntegrationIn**](AzureDevopsCodeRepositoryIntegrationIn.md)|  | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **delete_azure_devops_code_repository_integration**
> delete_azure_devops_code_repository_integration(integration_id)

Delete an Azure DevOps integration

Disconnect an Azure DevOps integration.

Deletes the integration with its pull request history, its PR agent settings and the
Reinforcement Loop code repositories that read through it. Monte Carlo also removes its
service hooks on Azure DevOps. That cleanup is best effort: when Azure DevOps cannot be
reached, or rejects the integration's credentials, the integration is still deleted.

An id that names an integration on another code host, or no integration in your account,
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Delete an Azure DevOps integration
        api_instance.delete_azure_devops_code_repository_integration(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_azure_devops_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_azure_devops_code_repository_settings**
> delete_azure_devops_code_repository_settings(integration_id)

Reset an Azure DevOps integration's settings

Select no projects or repositories on an Azure DevOps integration.

Monte Carlo removes its service hooks on Azure DevOps. The integration stays connected.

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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Reset an Azure DevOps integration's settings
        api_instance.delete_azure_devops_code_repository_settings(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_azure_devops_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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

# **delete_bitbucket_code_repository_integration**
> delete_bitbucket_code_repository_integration(integration_id)

Delete a Bitbucket integration

Disconnect a Bitbucket integration.

Deletes the integration with its pull request history, its PR agent settings and the
Reinforcement Loop code repositories that read through it. Monte Carlo also removes its
webhooks on Bitbucket. That cleanup is best effort: when Bitbucket cannot be reached, or
rejects the integration's credentials, the integration is still deleted.

An id that names an integration on another code host, or no integration in your account,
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Delete a Bitbucket integration
        api_instance.delete_bitbucket_code_repository_integration(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_bitbucket_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_bitbucket_code_repository_settings**
> delete_bitbucket_code_repository_settings(integration_id)

Reset a Bitbucket integration's settings

Select no repositories on a Bitbucket integration.

Monte Carlo removes its webhooks from the repositories. The integration stays connected.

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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Reset a Bitbucket integration's settings
        api_instance.delete_bitbucket_code_repository_settings(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_bitbucket_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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

# **delete_code_repository_integration**
> delete_code_repository_integration(integration_id)

Delete a code repository integration

Disconnect a code repository integration, on any code host.

Deletes the integration with its pull request history, its PR agent settings and the
Reinforcement Loop code repositories that read through it. Monte Carlo also removes its
webhooks or app installation on the code host. That cleanup is best effort: when the code
host cannot be reached, or rejects the integration's credentials, the integration is still
deleted.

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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Delete a code repository integration
        api_instance.delete_code_repository_integration(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_github_code_repository_integration**
> delete_github_code_repository_integration(integration_id)

Delete a GitHub integration

Disconnect a GitHub integration.

Deletes the integration with its pull request history, its PR agent settings and the
Reinforcement Loop code repositories that read through it. Monte Carlo also removes its
GitHub app installation. That cleanup is best effort: when GitHub cannot be reached, or
rejects the integration's credentials, the integration is still deleted.

An id that names an integration on another code host, or no integration in your account,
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Delete a GitHub integration
        api_instance.delete_github_code_repository_integration(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_github_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_github_code_repository_settings**
> delete_github_code_repository_settings(integration_id)

Reset a GitHub integration's settings

Restore a GitHub integration's default settings: impact analysis on.

The integration stays connected.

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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Reset a GitHub integration's settings
        api_instance.delete_github_code_repository_settings(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_github_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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

# **delete_gitlab_code_repository_integration**
> delete_gitlab_code_repository_integration(integration_id)

Delete a GitLab integration

Disconnect a GitLab integration.

Deletes the integration with its pull request history, its PR agent settings and the
Reinforcement Loop code repositories that read through it. Monte Carlo also removes its
webhooks on GitLab. That cleanup is best effort: when GitLab cannot be reached, or rejects
the integration's credentials, the integration is still deleted.

An id that names an integration on another code host, or no integration in your account,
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Delete a GitLab integration
        api_instance.delete_gitlab_code_repository_integration(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_gitlab_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **delete_gitlab_code_repository_settings**
> delete_gitlab_code_repository_settings(integration_id)

Reset a GitLab integration's settings

Restore a GitLab integration's defaults: impact analysis on and nothing selected.

Monte Carlo removes its webhooks from the groups. The integration stays connected. It needs
both the `settings/edit` and the `settings/integrations/edit` permissions.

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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Reset a GitLab integration's settings
        api_instance.delete_gitlab_code_repository_settings(integration_id)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->delete_gitlab_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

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

# **get_azure_devops_code_repository_integration**
> CodeRepositoryIntegrationOut get_azure_devops_code_repository_integration(integration_id)

Get an Azure DevOps integration

Get one Azure DevOps integration.

An id that names an integration on another code host, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get an Azure DevOps integration
        api_response = api_instance.get_azure_devops_code_repository_integration(integration_id)
        print("The response of CodeRepositoriesApi->get_azure_devops_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_azure_devops_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **get_azure_devops_code_repository_settings**
> AzureDevopsCodeRepositorySettingsOut get_azure_devops_code_repository_settings(integration_id)

Get an Azure DevOps integration's settings

Get the projects and repositories an Azure DevOps integration covers.

Monte Carlo reads them from the integration's service hooks on Azure DevOps. Credentials
Azure DevOps rejects return 409 `integration_credentials_invalid`.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_code_repository_settings_out import AzureDevopsCodeRepositorySettingsOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get an Azure DevOps integration's settings
        api_response = api_instance.get_azure_devops_code_repository_settings(integration_id)
        print("The response of CodeRepositoriesApi->get_azure_devops_code_repository_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_azure_devops_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**AzureDevopsCodeRepositorySettingsOut**](AzureDevopsCodeRepositorySettingsOut.md)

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
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **get_bitbucket_code_repository_integration**
> CodeRepositoryIntegrationOut get_bitbucket_code_repository_integration(integration_id)

Get a Bitbucket integration

Get one Bitbucket integration.

An id that names an integration on another code host, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get a Bitbucket integration
        api_response = api_instance.get_bitbucket_code_repository_integration(integration_id)
        print("The response of CodeRepositoriesApi->get_bitbucket_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_bitbucket_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **get_bitbucket_code_repository_settings**
> BitbucketCodeRepositorySettingsOut get_bitbucket_code_repository_settings(integration_id)

Get a Bitbucket integration's settings

Get the repositories a Bitbucket integration covers.

An integration that has not finished connecting returns 409.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.bitbucket_code_repository_settings_out import BitbucketCodeRepositorySettingsOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get a Bitbucket integration's settings
        api_response = api_instance.get_bitbucket_code_repository_settings(integration_id)
        print("The response of CodeRepositoriesApi->get_bitbucket_code_repository_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_bitbucket_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**BitbucketCodeRepositorySettingsOut**](BitbucketCodeRepositorySettingsOut.md)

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

# **get_code_repository_integration**
> CodeRepositoryIntegrationOut get_code_repository_integration(integration_id)

Get a code repository integration

Get one code repository integration, on any code host.

An id that names no integration in your account returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get a code repository integration
        api_response = api_instance.get_code_repository_integration(integration_id)
        print("The response of CodeRepositoriesApi->get_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **get_github_code_repository_install_url**
> GithubCodeRepositoryInstallUrlOut get_github_code_repository_install_url()

Get the GitHub app install URL

Get the address that installs Monte Carlo's GitHub app.

Open it in a browser and choose the GitHub organization to install the app on. The
installation then appears as a GitHub integration.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.github_code_repository_install_url_out import GithubCodeRepositoryInstallUrlOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)

    try:
        # Get the GitHub app install URL
        api_response = api_instance.get_github_code_repository_install_url()
        print("The response of CodeRepositoriesApi->get_github_code_repository_install_url:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_github_code_repository_install_url: %s\n" % e)
```



### Parameters

This endpoint does not need any parameter.

### Return type

[**GithubCodeRepositoryInstallUrlOut**](GithubCodeRepositoryInstallUrlOut.md)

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

# **get_github_code_repository_integration**
> CodeRepositoryIntegrationOut get_github_code_repository_integration(integration_id)

Get a GitHub integration

Get one GitHub integration.

An id that names an integration on another code host, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get a GitHub integration
        api_response = api_instance.get_github_code_repository_integration(integration_id)
        print("The response of CodeRepositoriesApi->get_github_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_github_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **get_github_code_repository_settings**
> GithubCodeRepositorySettingsOut get_github_code_repository_settings(integration_id)

Get a GitHub integration's settings

Get a GitHub integration's settings.

An integration that has not finished connecting returns 409.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.github_code_repository_settings_out import GithubCodeRepositorySettingsOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get a GitHub integration's settings
        api_response = api_instance.get_github_code_repository_settings(integration_id)
        print("The response of CodeRepositoriesApi->get_github_code_repository_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_github_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**GithubCodeRepositorySettingsOut**](GithubCodeRepositorySettingsOut.md)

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

# **get_gitlab_code_repository_integration**
> CodeRepositoryIntegrationOut get_gitlab_code_repository_integration(integration_id)

Get a GitLab integration

Get one GitLab integration.

An id that names an integration on another code host, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get a GitLab integration
        api_response = api_instance.get_gitlab_code_repository_integration(integration_id)
        print("The response of CodeRepositoriesApi->get_gitlab_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_gitlab_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **get_gitlab_code_repository_settings**
> GitlabCodeRepositorySettingsOut get_gitlab_code_repository_settings(integration_id)

Get a GitLab integration's settings

Get a GitLab integration's settings, and the groups and projects it covers.

An integration that has not finished connecting returns 409.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.gitlab_code_repository_settings_out import GitlabCodeRepositorySettingsOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.

    try:
        # Get a GitLab integration's settings
        api_response = api_instance.get_gitlab_code_repository_settings(integration_id)
        print("The response of CodeRepositoriesApi->get_gitlab_code_repository_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->get_gitlab_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 

### Return type

[**GitlabCodeRepositorySettingsOut**](GitlabCodeRepositorySettingsOut.md)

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

# **list_azure_devops_code_repository_projects**
> AzureDevopsAvailableRepositoriesOut list_azure_devops_code_repository_projects(integration_id, search=search)

List the Azure DevOps repositories an integration can see

List the repositories in each Azure DevOps project the integration can see.

Use an item's `repository` or `project_id` in the settings.

The list stops at a fixed number of items, or early when Azure DevOps is slow, and then
`truncated` is true. Narrow it with `search`. Azure DevOps lists every repository in one
call, so when it cannot be reached, rate-limits (429), answers with a server error or does
not answer in
time, this returns 503. Credentials Azure DevOps rejects return 409
`integration_credentials_invalid`. An integration that has not finished connecting returns
409.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_available_repositories_out import AzureDevopsAvailableRepositoriesOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    search = 'search_example' # str | Only repositories whose name, or whose project's name, contains this text, ignoring case. (optional)

    try:
        # List the Azure DevOps repositories an integration can see
        api_response = api_instance.list_azure_devops_code_repository_projects(integration_id, search=search)
        print("The response of CodeRepositoriesApi->list_azure_devops_code_repository_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->list_azure_devops_code_repository_projects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **search** | **str**| Only repositories whose name, or whose project&#39;s name, contains this text, ignoring case. | [optional] 

### Return type

[**AzureDevopsAvailableRepositoriesOut**](AzureDevopsAvailableRepositoriesOut.md)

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

# **list_bitbucket_code_repository_repos**
> BitbucketAvailableRepositoriesOut list_bitbucket_code_repository_repos(integration_id, workspace, search=search)

List the repositories in a Bitbucket workspace

List the repositories in one Bitbucket workspace.

Use an item's `repository` in the settings. A workspace Bitbucket does not show the
integration returns 422.

The list stops at a fixed number of items, or early when Bitbucket is slow or fails
partway, and then `truncated` is true. Narrow it with `search`, or try again. If Bitbucket
times out, cannot be reached, rate-limits (429) or answers with a server error before any
repository is read,
this returns 503. Credentials Bitbucket rejects return 409 `integration_credentials_invalid`.
An integration that has not finished connecting returns 409.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.bitbucket_available_repositories_out import BitbucketAvailableRepositoriesOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    workspace = 'workspace_example' # str | The workspace's slug, as in its Bitbucket address, such as `acme`.
    search = 'search_example' # str | Only repositories whose name contains this text, ignoring case. (optional)

    try:
        # List the repositories in a Bitbucket workspace
        api_response = api_instance.list_bitbucket_code_repository_repos(integration_id, workspace, search=search)
        print("The response of CodeRepositoriesApi->list_bitbucket_code_repository_repos:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->list_bitbucket_code_repository_repos: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **workspace** | **str**| The workspace&#39;s slug, as in its Bitbucket address, such as &#x60;acme&#x60;. | 
 **search** | **str**| Only repositories whose name contains this text, ignoring case. | [optional] 

### Return type

[**BitbucketAvailableRepositoriesOut**](BitbucketAvailableRepositoriesOut.md)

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

# **list_code_repository_integrations**
> List[CodeRepositoryIntegrationOut] list_code_repository_integrations(type=type)

List code repository integrations

List the code repository integrations in your account, on every code host.

Integrations are sorted oldest first. A `pending` integration was started in the app but
never finished connecting, and is listed too.

The list is not paged. An account holds a few integrations in normal use.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    type = pycarlo2.CodeRepositoryProvider() # CodeRepositoryProvider | Only integrations on this code host. (optional)

    try:
        # List code repository integrations
        api_response = api_instance.list_code_repository_integrations(type=type)
        print("The response of CodeRepositoriesApi->list_code_repository_integrations:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->list_code_repository_integrations: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **type** | [**CodeRepositoryProvider**](.md)| Only integrations on this code host. | [optional] 

### Return type

[**List[CodeRepositoryIntegrationOut]**](CodeRepositoryIntegrationOut.md)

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

# **list_gitlab_code_repository_projects**
> GitlabAvailableProjectsOut list_gitlab_code_repository_projects(integration_id, search=search)

List the GitLab projects an integration can see

List the projects in each GitLab group the integration can see.

Use an item's `project` or `group_id` in the settings. Groups and projects come by name.

The list stops at a fixed number of items, or early when GitLab is slow or fails partway,
and then `truncated` is true. Narrow it with `search`, or try again. A slow search can stop
before it finds a match, and then the list is empty and `truncated` is true. If GitLab times
out, cannot be reached, rate-limits (429) or answers with a server error before any project
is read, this returns 503. Credentials GitLab rejects return 409
`integration_credentials_invalid`. An integration that has not finished connecting returns
409.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.gitlab_available_projects_out import GitlabAvailableProjectsOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    search = 'search_example' # str | Only projects whose name or path contains this text. (optional)

    try:
        # List the GitLab projects an integration can see
        api_response = api_instance.list_gitlab_code_repository_projects(integration_id, search=search)
        print("The response of CodeRepositoriesApi->list_gitlab_code_repository_projects:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->list_gitlab_code_repository_projects: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **search** | **str**| Only projects whose name or path contains this text. | [optional] 

### Return type

[**GitlabAvailableProjectsOut**](GitlabAvailableProjectsOut.md)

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

# **update_azure_devops_code_repository_integration**
> CodeRepositoryIntegrationOut update_azure_devops_code_repository_integration(integration_id, azure_devops_code_repository_integration_patch)

Update an Azure DevOps integration

Rename an Azure DevOps integration, or replace its credentials with a new token.

A new personal access token is checked against the organization before it is saved. A
token Azure DevOps refuses returns 422 and the integration keeps its credentials. An
integration connected with OAuth switches to the token. Sending the token the integration
already uses changes nothing. Sending an empty body leaves the integration as it is and
returns it.

An id that names an integration on another code host, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_code_repository_integration_patch import AzureDevopsCodeRepositoryIntegrationPatch
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    azure_devops_code_repository_integration_patch = pycarlo2.AzureDevopsCodeRepositoryIntegrationPatch() # AzureDevopsCodeRepositoryIntegrationPatch | 

    try:
        # Update an Azure DevOps integration
        api_response = api_instance.update_azure_devops_code_repository_integration(integration_id, azure_devops_code_repository_integration_patch)
        print("The response of CodeRepositoriesApi->update_azure_devops_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->update_azure_devops_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **azure_devops_code_repository_integration_patch** | [**AzureDevopsCodeRepositoryIntegrationPatch**](AzureDevopsCodeRepositoryIntegrationPatch.md)|  | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **update_azure_devops_code_repository_settings**
> AzureDevopsCodeRepositorySettingsOut update_azure_devops_code_repository_settings(integration_id, azure_devops_code_repository_settings_patch)

Update an Azure DevOps integration's settings

Change the projects and repositories an Azure DevOps integration covers.

Only the fields you send change, and a list you send replaces the current one. Monte Carlo
adds and removes service hooks on Azure DevOps to match. A project or repository Azure
DevOps does not have returns 422, and nothing changes. So does a project in `project_ids`
whose repositories are also in `repositories`, counting the fields you leave out.
Credentials Azure DevOps rejects return 409 `integration_credentials_invalid`.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.azure_devops_code_repository_settings_out import AzureDevopsCodeRepositorySettingsOut
from pycarlo2.models.azure_devops_code_repository_settings_patch import AzureDevopsCodeRepositorySettingsPatch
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    azure_devops_code_repository_settings_patch = pycarlo2.AzureDevopsCodeRepositorySettingsPatch() # AzureDevopsCodeRepositorySettingsPatch | 

    try:
        # Update an Azure DevOps integration's settings
        api_response = api_instance.update_azure_devops_code_repository_settings(integration_id, azure_devops_code_repository_settings_patch)
        print("The response of CodeRepositoriesApi->update_azure_devops_code_repository_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->update_azure_devops_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **azure_devops_code_repository_settings_patch** | [**AzureDevopsCodeRepositorySettingsPatch**](AzureDevopsCodeRepositorySettingsPatch.md)|  | 

### Return type

[**AzureDevopsCodeRepositorySettingsOut**](AzureDevopsCodeRepositorySettingsOut.md)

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
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_bitbucket_code_repository_settings**
> BitbucketCodeRepositorySettingsOut update_bitbucket_code_repository_settings(integration_id, bitbucket_code_repository_settings_patch)

Update a Bitbucket integration's settings

Replace the repositories a Bitbucket integration covers.

Bitbucket must show the integration each repository and its workspace, or this returns
422 and nothing changes. Monte Carlo adds a webhook to each newly selected repository and
removes those of repositories no longer selected. A webhook Bitbucket refuses is not
reported here, and this still returns 200. Sending the settings again tries it again. An
empty body returns the settings as they are. Credentials Bitbucket rejects return 409
`integration_credentials_invalid`.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.bitbucket_code_repository_settings_out import BitbucketCodeRepositorySettingsOut
from pycarlo2.models.bitbucket_code_repository_settings_patch import BitbucketCodeRepositorySettingsPatch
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    bitbucket_code_repository_settings_patch = pycarlo2.BitbucketCodeRepositorySettingsPatch() # BitbucketCodeRepositorySettingsPatch | 

    try:
        # Update a Bitbucket integration's settings
        api_response = api_instance.update_bitbucket_code_repository_settings(integration_id, bitbucket_code_repository_settings_patch)
        print("The response of CodeRepositoriesApi->update_bitbucket_code_repository_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->update_bitbucket_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **bitbucket_code_repository_settings_patch** | [**BitbucketCodeRepositorySettingsPatch**](BitbucketCodeRepositorySettingsPatch.md)|  | 

### Return type

[**BitbucketCodeRepositorySettingsOut**](BitbucketCodeRepositorySettingsOut.md)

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
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **update_github_code_repository_integration**
> CodeRepositoryIntegrationOut update_github_code_repository_integration(integration_id, code_repository_integration_patch)

Update a GitHub integration

Rename a GitHub integration.

The name is the only thing you can change here. Sending an empty body leaves the
integration as it is and returns it.

An id that names an integration on another code host, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
from pycarlo2.models.code_repository_integration_patch import CodeRepositoryIntegrationPatch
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    code_repository_integration_patch = pycarlo2.CodeRepositoryIntegrationPatch() # CodeRepositoryIntegrationPatch | 

    try:
        # Update a GitHub integration
        api_response = api_instance.update_github_code_repository_integration(integration_id, code_repository_integration_patch)
        print("The response of CodeRepositoriesApi->update_github_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->update_github_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **code_repository_integration_patch** | [**CodeRepositoryIntegrationPatch**](CodeRepositoryIntegrationPatch.md)|  | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **update_github_code_repository_settings**
> GithubCodeRepositorySettingsOut update_github_code_repository_settings(integration_id, github_code_repository_settings_patch)

Update a GitHub integration's settings

Change a GitHub integration's settings.

Only the fields you send change. An empty body returns the settings as they are.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.github_code_repository_settings_out import GithubCodeRepositorySettingsOut
from pycarlo2.models.github_code_repository_settings_patch import GithubCodeRepositorySettingsPatch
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    github_code_repository_settings_patch = pycarlo2.GithubCodeRepositorySettingsPatch() # GithubCodeRepositorySettingsPatch | 

    try:
        # Update a GitHub integration's settings
        api_response = api_instance.update_github_code_repository_settings(integration_id, github_code_repository_settings_patch)
        print("The response of CodeRepositoriesApi->update_github_code_repository_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->update_github_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **github_code_repository_settings_patch** | [**GithubCodeRepositorySettingsPatch**](GithubCodeRepositorySettingsPatch.md)|  | 

### Return type

[**GithubCodeRepositorySettingsOut**](GithubCodeRepositorySettingsOut.md)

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

# **update_gitlab_code_repository_integration**
> CodeRepositoryIntegrationOut update_gitlab_code_repository_integration(integration_id, code_repository_integration_patch)

Update a GitLab integration

Rename a GitLab integration.

The name is the only thing you can change here. Sending an empty body leaves the
integration as it is and returns it.

An id that names an integration on another code host, or no integration in your account,
returns 404.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut
from pycarlo2.models.code_repository_integration_patch import CodeRepositoryIntegrationPatch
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    code_repository_integration_patch = pycarlo2.CodeRepositoryIntegrationPatch() # CodeRepositoryIntegrationPatch | 

    try:
        # Update a GitLab integration
        api_response = api_instance.update_gitlab_code_repository_integration(integration_id, code_repository_integration_patch)
        print("The response of CodeRepositoriesApi->update_gitlab_code_repository_integration:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->update_gitlab_code_repository_integration: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **code_repository_integration_patch** | [**CodeRepositoryIntegrationPatch**](CodeRepositoryIntegrationPatch.md)|  | 

### Return type

[**CodeRepositoryIntegrationOut**](CodeRepositoryIntegrationOut.md)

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

# **update_gitlab_code_repository_settings**
> GitlabCodeRepositorySettingsOut update_gitlab_code_repository_settings(integration_id, gitlab_code_repository_settings_patch)

Update a GitLab integration's settings

Change a GitLab integration's settings, or the groups and projects it covers.

Only the fields you send change, and a list you send replaces the current one. A newly
selected group or project that GitLab does not show the integration returns 422, and
nothing changes. A project must be in the group its entry names. Monte Carlo adds a webhook
to each newly selected group and removes those of groups no longer selected. If GitLab
refuses a webhook, this returns 422 `webhook_refused`. The selection
is kept, and sending it again tries the missing webhooks again. Credentials GitLab rejects
return 409 `integration_credentials_invalid`.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.gitlab_code_repository_settings_out import GitlabCodeRepositorySettingsOut
from pycarlo2.models.gitlab_code_repository_settings_patch import GitlabCodeRepositorySettingsPatch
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
    api_instance = pycarlo2.CodeRepositoriesApi(api_client)
    integration_id = UUID('38400000-8cf0-11bd-b23e-10b96e4ef00d') # UUID | Id of the code repository integration, as returned when it is created or listed.
    gitlab_code_repository_settings_patch = pycarlo2.GitlabCodeRepositorySettingsPatch() # GitlabCodeRepositorySettingsPatch | 

    try:
        # Update a GitLab integration's settings
        api_response = api_instance.update_gitlab_code_repository_settings(integration_id, gitlab_code_repository_settings_patch)
        print("The response of CodeRepositoriesApi->update_gitlab_code_repository_settings:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling CodeRepositoriesApi->update_gitlab_code_repository_settings: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **integration_id** | **UUID**| Id of the code repository integration, as returned when it is created or listed. | 
 **gitlab_code_repository_settings_patch** | [**GitlabCodeRepositorySettingsPatch**](GitlabCodeRepositorySettingsPatch.md)|  | 

### Return type

[**GitlabCodeRepositorySettingsOut**](GitlabCodeRepositorySettingsOut.md)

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
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

