# CodeRepositoryIntegrationOut

A connection between Monte Carlo and a code host, such as a GitHub organization or a GitLab group.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the integration. | 
**type** | [**CodeRepositoryProvider**](CodeRepositoryProvider.md) | The code host the integration connects to. | 
**name** | **str** | The integration&#39;s name. Null when none was set. | 
**organization** | **str** | Set for GitHub and Azure DevOps. Null for GitLab, Bitbucket and a pending GitHub Enterprise Server integration. | 
**host** | **str** | The code host&#39;s address, such as &#x60;github.com&#x60;. | 
**status** | [**CodeRepositoryIntegrationStatus**](CodeRepositoryIntegrationStatus.md) | Whether the integration finished connecting to the code host. | 
**created_by** | **str** | Email of the person who added the integration. Null when that user no longer exists. | 
**created_time** | **datetime** | When the integration was added. | 
**updated_time** | **datetime** | When Monte Carlo last updated the integration&#39;s record. | 

## Example

```python
from pycarlo2.models.code_repository_integration_out import CodeRepositoryIntegrationOut

# TODO update the JSON string below
json = "{}"
# create an instance of CodeRepositoryIntegrationOut from a JSON string
code_repository_integration_out_instance = CodeRepositoryIntegrationOut.from_json(json)
# print the JSON string representation of the object
print(CodeRepositoryIntegrationOut.to_json())

# convert the object into a dict
code_repository_integration_out_dict = code_repository_integration_out_instance.to_dict()
# create an instance of CodeRepositoryIntegrationOut from a dict
code_repository_integration_out_from_dict = CodeRepositoryIntegrationOut.from_dict(code_repository_integration_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


