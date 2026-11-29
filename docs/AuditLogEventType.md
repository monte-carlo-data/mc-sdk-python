# AuditLogEventType

The kind of event an audit log entry records.  `API Called` is an API call, and `api_protocol` says whether it was GraphQL, REST or MCP. `UserLogin` and `UserLogout` are sign-ins and sign-outs. The `PII` values are views and exports of PII scan results. `Agent MCP Tool Called` is a call an agent made to a tool on one of your account's MCP servers.

## Enum

* `API_CALLED` (value: `'API Called'`)

* `USERLOGIN` (value: `'UserLogin'`)

* `USERLOGOUT` (value: `'UserLogout'`)

* `PII_INVENTORY_VIEWED` (value: `'PII Inventory Viewed'`)

* `PII_SAMPLE_ROWS_VIEWED` (value: `'PII Sample Rows Viewed'`)

* `PII_INVENTORY_EXPORTED` (value: `'PII Inventory Exported'`)

* `AGENT_MCP_TOOL_CALLED` (value: `'Agent MCP Tool Called'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


