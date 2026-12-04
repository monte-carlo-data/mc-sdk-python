# GithubCodeRepositoryInstallUrlOut

Where to install Monte Carlo's GitHub app.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**url** | **str** | Open this address to install Monte Carlo&#39;s GitHub app on a GitHub organization. The installation then appears as a GitHub integration. | 

## Example

```python
from pycarlo2.models.github_code_repository_install_url_out import GithubCodeRepositoryInstallUrlOut

# TODO update the JSON string below
json = "{}"
# create an instance of GithubCodeRepositoryInstallUrlOut from a JSON string
github_code_repository_install_url_out_instance = GithubCodeRepositoryInstallUrlOut.from_json(json)
# print the JSON string representation of the object
print(GithubCodeRepositoryInstallUrlOut.to_json())

# convert the object into a dict
github_code_repository_install_url_out_dict = github_code_repository_install_url_out_instance.to_dict()
# create an instance of GithubCodeRepositoryInstallUrlOut from a dict
github_code_repository_install_url_out_from_dict = GithubCodeRepositoryInstallUrlOut.from_dict(github_code_repository_install_url_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


