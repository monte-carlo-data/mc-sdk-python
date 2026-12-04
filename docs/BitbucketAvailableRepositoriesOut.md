# BitbucketAvailableRepositoriesOut

A list of `BitbucketAvailableRepositoryOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[BitbucketAvailableRepositoryOut]**](BitbucketAvailableRepositoryOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.bitbucket_available_repositories_out import BitbucketAvailableRepositoriesOut

# TODO update the JSON string below
json = "{}"
# create an instance of BitbucketAvailableRepositoriesOut from a JSON string
bitbucket_available_repositories_out_instance = BitbucketAvailableRepositoriesOut.from_json(json)
# print the JSON string representation of the object
print(BitbucketAvailableRepositoriesOut.to_json())

# convert the object into a dict
bitbucket_available_repositories_out_dict = bitbucket_available_repositories_out_instance.to_dict()
# create an instance of BitbucketAvailableRepositoriesOut from a dict
bitbucket_available_repositories_out_from_dict = BitbucketAvailableRepositoriesOut.from_dict(bitbucket_available_repositories_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


