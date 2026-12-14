# AzureCollectionAgentOut

A collection agent running on Azure.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | Unique identifier of the collection agent. | 
**name** | **str** | Display name of the collection agent. Null when it has no name. | [optional] 
**deployment_id** | **UUID** | Identifier of the deployment this collection agent runs on. | 
**authentication_type** | [**AuthenticationType**](AuthenticationType.md) | How Monte Carlo authenticates when it calls the collection agent. Null for an agent that connects out instead, such as a generic one. | 
**enabled** | **bool** | Whether Monte Carlo is using this collection agent. An agent Monte Carlo has not validated is not enabled, either because it has not been registered yet or because validation failed. | 
**created_time** | **datetime** | When the collection agent was created. That is when its deployment was provisioned, which is before you register the agent. | [optional] 
**last_updated_time** | **datetime** | When the collection agent was last changed. Registering it, renaming it, changing how Monte Carlo reaches it, and Monte Carlo picking up a new image version all update this. Null until any of those has happened. | [optional] 
**image_build** | **str** | Build of the image the collection agent is running. Null until Monte Carlo has contacted the agent. | [optional] 
**image_version** | **str** | Version of the image the collection agent is running. Null until Monte Carlo has contacted the agent. | [optional] 
**is_remote_upgradeable** | **bool** | Whether Monte Carlo can update the collection agent&#39;s image for you. | 
**custom_build** | **bool** | Whether the collection agent runs a custom image, built with only some integrations. Monte Carlo cannot update a custom image for you: build a new one and redeploy it. | 
**custom_build_integrations** | **List[str]** | Integrations the collection agent&#39;s custom image was built with, as the agent reports them. Empty for a full image. | 
**function_app_url** | **str** | URL of the function app Monte Carlo calls. Empty until the agent has been registered. | 

## Example

```python
from pycarlo2.models.azure_collection_agent_out import AzureCollectionAgentOut

# TODO update the JSON string below
json = "{}"
# create an instance of AzureCollectionAgentOut from a JSON string
azure_collection_agent_out_instance = AzureCollectionAgentOut.from_json(json)
# print the JSON string representation of the object
print(AzureCollectionAgentOut.to_json())

# convert the object into a dict
azure_collection_agent_out_dict = azure_collection_agent_out_instance.to_dict()
# create an instance of AzureCollectionAgentOut from a dict
azure_collection_agent_out_from_dict = AzureCollectionAgentOut.from_dict(azure_collection_agent_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


