# BitbucketAvailableRepositoryOut

A repository in a Bitbucket workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**repository** | **str** | The repository as &#x60;&lt;workspace&gt;/&lt;repository uuid&gt;&#x60;, the form the settings&#39; &#x60;repositories&#x60; take. | 
**slug** | **str** | The repository&#39;s slug, as in its Bitbucket address. | 
**name** | **str** | The repository&#39;s name. | 
**selected** | **bool** | Whether the repository is in the settings&#39; &#x60;repositories&#x60;. | 

## Example

```python
from pycarlo2.models.bitbucket_available_repository_out import BitbucketAvailableRepositoryOut

# TODO update the JSON string below
json = "{}"
# create an instance of BitbucketAvailableRepositoryOut from a JSON string
bitbucket_available_repository_out_instance = BitbucketAvailableRepositoryOut.from_json(json)
# print the JSON string representation of the object
print(BitbucketAvailableRepositoryOut.to_json())

# convert the object into a dict
bitbucket_available_repository_out_dict = bitbucket_available_repository_out_instance.to_dict()
# create an instance of BitbucketAvailableRepositoryOut from a dict
bitbucket_available_repository_out_from_dict = BitbucketAvailableRepositoryOut.from_dict(bitbucket_available_repository_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


