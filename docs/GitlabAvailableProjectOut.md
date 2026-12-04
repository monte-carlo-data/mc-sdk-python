# GitlabAvailableProjectOut

A GitLab project the integration can see.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**project** | **str** | The project as &#x60;&lt;group id&gt;/&lt;project id&gt;&#x60;, the form the settings&#39; &#x60;projects&#x60; take. | 
**group_id** | **str** | The project&#39;s group, in the form the settings&#39; &#x60;group_ids&#x60; take. | 
**group_path** | **str** | The group&#39;s full path, such as &#x60;acme/analytics&#x60;. | 
**name** | **str** | The project&#39;s name. | 
**selected** | **bool** | Whether the project is in the settings&#39; &#x60;projects&#x60;. | 
**group_selected** | **bool** | Whether the project&#39;s group is in the settings&#39; &#x60;group_ids&#x60;. | 

## Example

```python
from pycarlo2.models.gitlab_available_project_out import GitlabAvailableProjectOut

# TODO update the JSON string below
json = "{}"
# create an instance of GitlabAvailableProjectOut from a JSON string
gitlab_available_project_out_instance = GitlabAvailableProjectOut.from_json(json)
# print the JSON string representation of the object
print(GitlabAvailableProjectOut.to_json())

# convert the object into a dict
gitlab_available_project_out_dict = gitlab_available_project_out_instance.to_dict()
# create an instance of GitlabAvailableProjectOut from a dict
gitlab_available_project_out_from_dict = GitlabAvailableProjectOut.from_dict(gitlab_available_project_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


