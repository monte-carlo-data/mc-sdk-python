# BitbucketCodeRepositorySettingsOut

The repositories a Bitbucket integration covers.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**repositories** | **List[str]** | Bitbucket repositories, as &#x60;&lt;workspace&gt;/&lt;repository uuid&gt;&#x60; with the uuid in braces, such as &#x60;acme/{3f1c0d9e-2b74-4856-9a1f-0c2d4e6f8a10}&#x60;. Sorted. | 

## Example

```python
from pycarlo2.models.bitbucket_code_repository_settings_out import BitbucketCodeRepositorySettingsOut

# TODO update the JSON string below
json = "{}"
# create an instance of BitbucketCodeRepositorySettingsOut from a JSON string
bitbucket_code_repository_settings_out_instance = BitbucketCodeRepositorySettingsOut.from_json(json)
# print the JSON string representation of the object
print(BitbucketCodeRepositorySettingsOut.to_json())

# convert the object into a dict
bitbucket_code_repository_settings_out_dict = bitbucket_code_repository_settings_out_instance.to_dict()
# create an instance of BitbucketCodeRepositorySettingsOut from a dict
bitbucket_code_repository_settings_out_from_dict = BitbucketCodeRepositorySettingsOut.from_dict(bitbucket_code_repository_settings_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


