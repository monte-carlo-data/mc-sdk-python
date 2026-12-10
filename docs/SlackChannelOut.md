# SlackChannelOut

A channel in a Slack workspace.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **str** | The channel&#39;s id in Slack, such as &#x60;C0123ABCD&#x60;. | 
**name** | **str** | The channel&#39;s name, without the &#x60;#&#x60;. | 

## Example

```python
from pycarlo2.models.slack_channel_out import SlackChannelOut

# TODO update the JSON string below
json = "{}"
# create an instance of SlackChannelOut from a JSON string
slack_channel_out_instance = SlackChannelOut.from_json(json)
# print the JSON string representation of the object
print(SlackChannelOut.to_json())

# convert the object into a dict
slack_channel_out_dict = slack_channel_out_instance.to_dict()
# create an instance of SlackChannelOut from a dict
slack_channel_out_from_dict = SlackChannelOut.from_dict(slack_channel_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


