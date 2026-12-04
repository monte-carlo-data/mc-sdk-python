# GithubCodeRepositorySettingsOut

Settings of a GitHub integration. Repositories are chosen in GitHub.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**show_impact_analysis** | **bool** | Whether Monte Carlo comments on pull requests with the tables and reports they affect. | 

## Example

```python
from pycarlo2.models.github_code_repository_settings_out import GithubCodeRepositorySettingsOut

# TODO update the JSON string below
json = "{}"
# create an instance of GithubCodeRepositorySettingsOut from a JSON string
github_code_repository_settings_out_instance = GithubCodeRepositorySettingsOut.from_json(json)
# print the JSON string representation of the object
print(GithubCodeRepositorySettingsOut.to_json())

# convert the object into a dict
github_code_repository_settings_out_dict = github_code_repository_settings_out_instance.to_dict()
# create an instance of GithubCodeRepositorySettingsOut from a dict
github_code_repository_settings_out_from_dict = GithubCodeRepositorySettingsOut.from_dict(github_code_repository_settings_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


