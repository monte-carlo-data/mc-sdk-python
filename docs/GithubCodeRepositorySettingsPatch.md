# GithubCodeRepositorySettingsPatch

Settings to change on a GitHub integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**show_impact_analysis** | **bool** | Whether Monte Carlo comments on pull requests with the tables and reports they affect. Left out, it is kept. Null turns it on. | [optional] 

## Example

```python
from pycarlo2.models.github_code_repository_settings_patch import GithubCodeRepositorySettingsPatch

# TODO update the JSON string below
json = "{}"
# create an instance of GithubCodeRepositorySettingsPatch from a JSON string
github_code_repository_settings_patch_instance = GithubCodeRepositorySettingsPatch.from_json(json)
# print the JSON string representation of the object
print(GithubCodeRepositorySettingsPatch.to_json())

# convert the object into a dict
github_code_repository_settings_patch_dict = github_code_repository_settings_patch_instance.to_dict()
# create an instance of GithubCodeRepositorySettingsPatch from a dict
github_code_repository_settings_patch_from_dict = GithubCodeRepositorySettingsPatch.from_dict(github_code_repository_settings_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


