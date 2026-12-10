# MsTeamsChannelOut

A channel in a Microsoft Teams team.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The channel&#39;s id in Microsoft Teams. | 
**name** | **str** | The channel&#39;s name. A team&#39;s General channel is named &#x60;General&#x60;. A name another listed channel shares ends with &#x60; (from &lt;team name&gt;)&#x60;. | 

## Example

```python
from pycarlo2.models.ms_teams_channel_out import MsTeamsChannelOut

# TODO update the JSON string below
json = "{}"
# create an instance of MsTeamsChannelOut from a JSON string
ms_teams_channel_out_instance = MsTeamsChannelOut.from_json(json)
# print the JSON string representation of the object
print(MsTeamsChannelOut.to_json())

# convert the object into a dict
ms_teams_channel_out_dict = ms_teams_channel_out_instance.to_dict()
# create an instance of MsTeamsChannelOut from a dict
ms_teams_channel_out_from_dict = MsTeamsChannelOut.from_dict(ms_teams_channel_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


