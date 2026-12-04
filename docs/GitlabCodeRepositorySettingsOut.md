# GitlabCodeRepositorySettingsOut

Settings of a GitLab integration, and the groups and projects it covers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**show_impact_analysis** | **bool** | Whether Monte Carlo comments on pull requests with the tables and reports they affect. | 
**group_ids** | **List[str]** | GitLab groups whose every project is selected, by group id, such as &#x60;4821&#x60;. Sorted. | 
**projects** | **List[str]** | GitLab projects selected one by one, as &#x60;&lt;group id&gt;/&lt;project id&gt;&#x60;, such as &#x60;4821/77103&#x60;. A group is in &#x60;group_ids&#x60; or has projects here, not both. Sorted. | 

## Example

```python
from pycarlo2.models.gitlab_code_repository_settings_out import GitlabCodeRepositorySettingsOut

# TODO update the JSON string below
json = "{}"
# create an instance of GitlabCodeRepositorySettingsOut from a JSON string
gitlab_code_repository_settings_out_instance = GitlabCodeRepositorySettingsOut.from_json(json)
# print the JSON string representation of the object
print(GitlabCodeRepositorySettingsOut.to_json())

# convert the object into a dict
gitlab_code_repository_settings_out_dict = gitlab_code_repository_settings_out_instance.to_dict()
# create an instance of GitlabCodeRepositorySettingsOut from a dict
gitlab_code_repository_settings_out_from_dict = GitlabCodeRepositorySettingsOut.from_dict(gitlab_code_repository_settings_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


