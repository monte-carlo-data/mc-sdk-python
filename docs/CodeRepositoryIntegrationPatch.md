# CodeRepositoryIntegrationPatch

Details to change on a code repository integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **str** | The integration&#39;s name in Monte Carlo. Left out, the name is kept. Null clears it. | [optional] 

## Example

```python
from pycarlo2.models.code_repository_integration_patch import CodeRepositoryIntegrationPatch

# TODO update the JSON string below
json = "{}"
# create an instance of CodeRepositoryIntegrationPatch from a JSON string
code_repository_integration_patch_instance = CodeRepositoryIntegrationPatch.from_json(json)
# print the JSON string representation of the object
print(CodeRepositoryIntegrationPatch.to_json())

# convert the object into a dict
code_repository_integration_patch_dict = code_repository_integration_patch_instance.to_dict()
# create an instance of CodeRepositoryIntegrationPatch from a dict
code_repository_integration_patch_from_dict = CodeRepositoryIntegrationPatch.from_dict(code_repository_integration_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


