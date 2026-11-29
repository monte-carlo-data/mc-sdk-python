# AuditLogAgentActivityOut

Details of a tool call an agent made. Tool arguments and results are never recorded.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**agent_id** | **str** | The name of the agent: &#x60;operations&#x60;, &#x60;troubleshooting&#x60;, &#x60;monitoring&#x60;, &#x60;triage&#x60;, &#x60;monitor_tuning&#x60;, &#x60;cost&#x60;, &#x60;performance&#x60;, &#x60;pr&#x60;, &#x60;remediation&#x60; or &#x60;health&#x60;. Other values may appear. | 
**thread_id** | **str** | The ID of the agent run&#39;s conversation thread. | 
**surface** | **str** | Where the request entered: &#x60;web_ui&#x60;, &#x60;slack&#x60;, &#x60;msteams&#x60;, &#x60;mcp&#x60;, &#x60;api&#x60; or &#x60;in_product&#x60;. | 
**is_automated** | **bool** | True for an automated agent run, false for a run a user started. Null when unknown. | 
**tool_name** | **str** | The name of the tool the agent called. | 
**tool_source** | **str** | Where the tool lives: &#x60;customer_mcp&#x60; for a tool on an MCP server your account defined. | 
**access** | **str** | &#x60;read&#x60; or &#x60;write&#x60;, from the tool&#39;s read-only hint. Null when the server gives no hint. | 
**outcome** | **str** | The result of the call: &#x60;success&#x60;, &#x60;error&#x60; or &#x60;cancelled&#x60;. | 
**server_id** | **str** | The ID of the MCP server. Set only for a tool on an MCP server your account defined. | 

## Example

```python
from pycarlo2.models.audit_log_agent_activity_out import AuditLogAgentActivityOut

# TODO update the JSON string below
json = "{}"
# create an instance of AuditLogAgentActivityOut from a JSON string
audit_log_agent_activity_out_instance = AuditLogAgentActivityOut.from_json(json)
# print the JSON string representation of the object
print(AuditLogAgentActivityOut.to_json())

# convert the object into a dict
audit_log_agent_activity_out_dict = audit_log_agent_activity_out_instance.to_dict()
# create an instance of AuditLogAgentActivityOut from a dict
audit_log_agent_activity_out_from_dict = AuditLogAgentActivityOut.from_dict(audit_log_agent_activity_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


