# BitbucketCodeRepositorySettingsPatch

Settings to change on a Bitbucket integration. Only what you send is changed.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**repositories** | **List[str]** | Bitbucket repositories, as &#x60;&lt;workspace&gt;/&lt;repository uuid&gt;&#x60; with the uuid in braces, such as &#x60;acme/{3f1c0d9e-2b74-4856-9a1f-0c2d4e6f8a10}&#x60;. Replaces the whole list, and reads return it sorted. Left out, the list is kept. Null or &#x60;[]&#x60; empties it. Bitbucket must show the integration each repository and its workspace. | [optional] 

## Example

```python
from pycarlo2.models.bitbucket_code_repository_settings_patch import BitbucketCodeRepositorySettingsPatch

# TODO update the JSON string below
json = "{}"
# create an instance of BitbucketCodeRepositorySettingsPatch from a JSON string
bitbucket_code_repository_settings_patch_instance = BitbucketCodeRepositorySettingsPatch.from_json(json)
# print the JSON string representation of the object
print(BitbucketCodeRepositorySettingsPatch.to_json())

# convert the object into a dict
bitbucket_code_repository_settings_patch_dict = bitbucket_code_repository_settings_patch_instance.to_dict()
# create an instance of BitbucketCodeRepositorySettingsPatch from a dict
bitbucket_code_repository_settings_patch_from_dict = BitbucketCodeRepositorySettingsPatch.from_dict(bitbucket_code_repository_settings_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


