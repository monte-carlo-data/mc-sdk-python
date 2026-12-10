# SlackChannelsOut

A list of `SlackChannelOut`, capped in size and time.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[SlackChannelOut]**](SlackChannelOut.md) | The items returned, in the list&#39;s sort order. | 
**truncated** | **bool** | True when the list may be incomplete: it hit its limit, ran short of time, or the service failed partway. Narrow it with search, or try again. | 

## Example

```python
from pycarlo2.models.slack_channels_out import SlackChannelsOut

# TODO update the JSON string below
json = "{}"
# create an instance of SlackChannelsOut from a JSON string
slack_channels_out_instance = SlackChannelsOut.from_json(json)
# print the JSON string representation of the object
print(SlackChannelsOut.to_json())

# convert the object into a dict
slack_channels_out_dict = slack_channels_out_instance.to_dict()
# create an instance of SlackChannelsOut from a dict
slack_channels_out_from_dict = SlackChannelsOut.from_dict(slack_channels_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


