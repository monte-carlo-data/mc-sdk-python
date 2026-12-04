# GitlabCodeRepositorySettingsPatch

Settings to change on a GitLab integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**show_impact_analysis** | **bool** | Whether Monte Carlo comments on pull requests with the tables and reports they affect. Left out, it is kept. Null turns it on. | [optional] 
**group_ids** | **List[str]** | GitLab groups whose every project is selected, by group id, such as &#x60;4821&#x60;. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. | [optional] 
**projects** | **List[str]** | GitLab projects selected one by one, as &#x60;&lt;group id&gt;/&lt;project id&gt;&#x60;, such as &#x60;4821/77103&#x60;. A group is in &#x60;group_ids&#x60; or has projects here, not both. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. | [optional] 

## Example

```python
from pycarlo2.models.gitlab_code_repository_settings_patch import GitlabCodeRepositorySettingsPatch

# TODO update the JSON string below
json = "{}"
# create an instance of GitlabCodeRepositorySettingsPatch from a JSON string
gitlab_code_repository_settings_patch_instance = GitlabCodeRepositorySettingsPatch.from_json(json)
# print the JSON string representation of the object
print(GitlabCodeRepositorySettingsPatch.to_json())

# convert the object into a dict
gitlab_code_repository_settings_patch_dict = gitlab_code_repository_settings_patch_instance.to_dict()
# create an instance of GitlabCodeRepositorySettingsPatch from a dict
gitlab_code_repository_settings_patch_from_dict = GitlabCodeRepositorySettingsPatch.from_dict(gitlab_code_repository_settings_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


