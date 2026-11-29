# AuditLogEntryOut

One entry of your account's audit log.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **UUID** | The ID of the event. | 
**event_time** | **datetime** | When the call started. | 
**event_type** | [**AuditLogEventType**](AuditLogEventType.md) | The kind of event. | 
**actor_type** | [**AuditLogActorType**](AuditLogActorType.md) | The kind of identity that acted. | 
**actor_email** | **str** | The email of the identity that acted. Every Monte Carlo AI agent is reported under one shared address. | 
**actor_first_name** | **str** | The first name of the identity that acted, at the time of the event. | 
**actor_last_name** | **str** | The last name of the identity that acted, at the time of the event. | 
**outcome** | [**AuditLogOutcome**](AuditLogOutcome.md) | The result of the call. | 
**status_code** | **int** | The HTTP status code of the response. Null when none was recorded. | 
**client_ip** | **str** | The IP address the call came from. | 
**request_id** | **str** | The ID of the request. | 
**request_source** | **str** | Where the call came from, such as &#x60;Web&#x60;, &#x60;MCP&#x60; or &#x60;Programmatic&#x60;. | 
**api_protocol** | [**AuditLogApiProtocol**](AuditLogApiProtocol.md) | The protocol of the call. Null for sign-ins and sign-outs. | 
**api_name** | **str** | The GraphQL field, REST operation ID or MCP tool name that was called. | 
**api_is_query** | **bool** | True for a read-only call. | 
**url** | **str** | The REST path, or the page a GraphQL call was made from. | 
**object_refs** | [**List[AuditLogObjectRefOut]**](AuditLogObjectRefOut.md) | The IDs the call received. Empty when it received none. | 
**agent_activity** | [**AuditLogAgentActivityOut**](AuditLogAgentActivityOut.md) | Details of an agent&#39;s tool call. Null for other events. | 
**is_legacy** | **bool** | True for an entry recorded before server-side audit logging, copied from the earlier audit log. | 

## Example

```python
from pycarlo2.models.audit_log_entry_out import AuditLogEntryOut

# TODO update the JSON string below
json = "{}"
# create an instance of AuditLogEntryOut from a JSON string
audit_log_entry_out_instance = AuditLogEntryOut.from_json(json)
# print the JSON string representation of the object
print(AuditLogEntryOut.to_json())

# convert the object into a dict
audit_log_entry_out_dict = audit_log_entry_out_instance.to_dict()
# create an instance of AuditLogEntryOut from a dict
audit_log_entry_out_from_dict = AuditLogEntryOut.from_dict(audit_log_entry_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


