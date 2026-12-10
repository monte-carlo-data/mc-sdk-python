# MsTeamsChannelsOut

A list of `MsTeamsChannelOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[MsTeamsChannelOut]**](MsTeamsChannelOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.ms_teams_channels_out import MsTeamsChannelsOut

# TODO update the JSON string below
json = "{}"
# create an instance of MsTeamsChannelsOut from a JSON string
ms_teams_channels_out_instance = MsTeamsChannelsOut.from_json(json)
# print the JSON string representation of the object
print(MsTeamsChannelsOut.to_json())

# convert the object into a dict
ms_teams_channels_out_dict = ms_teams_channels_out_instance.to_dict()
# create an instance of MsTeamsChannelsOut from a dict
ms_teams_channels_out_from_dict = MsTeamsChannelsOut.from_dict(ms_teams_channels_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


