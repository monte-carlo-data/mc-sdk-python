# pycarlo2.AuditLogApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**list_audit_log_entries**](AuditLogApi.md#list_audit_log_entries) | **GET** /api/v2/audit-log/entries | List your account&#39;s audit log entries


# **list_audit_log_entries**
> PagedAuditLogEntryOut list_audit_log_entries(start_time, end_time=end_time, actor_emails=actor_emails, actor_types=actor_types, event_types=event_types, outcomes=outcomes, object_refs=object_refs, include_read_only_calls=include_read_only_calls, cursor=cursor, limit=limit, with_count=with_count)

List your account's audit log entries

List your account's audit log, newest first.

Every filter is optional except `start_time`, and an omitted filter matches everything. A
list filter takes comma-separated values and matches any of them. Read-only API calls are
left out unless `include_read_only_calls` is `true`.

Page with `cursor` and `limit`, sending the same filters on every page. A cursor from a
request with other filters is refused with a 422 on `cursor`. Entries older than the last
15 days are listed once your account's history is available.

A read that takes too long, or whose store fails, answers 503 `audit_log_unavailable`:
retry, or narrow the time range. Requires the audit logging feature of your plan.

With `with_count=true`, `count` holds the number of entries the filters match across the
whole range. It is counted on each request, so it can change between pages as entries
arrive. Counting stops at a limit. Once that many entries match, `count` is null and
`count_at_least` holds the limit. `count` is also null when counting took too long; the
entries are still returned.

### Example

* Bearer Authentication (GatewayAuth):

```python
import pycarlo2
from pycarlo2.models.paged_audit_log_entry_out import PagedAuditLogEntryOut
from pycarlo2.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to http://localhost
# See configuration.py for a list of all supported configuration parameters.
configuration = pycarlo2.Configuration(
    host = "http://localhost"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

# Configure Bearer authorization: GatewayAuth
configuration = pycarlo2.Configuration(
    access_token = os.environ["BEARER_TOKEN"]
)

# Enter a context with an instance of the API client
with pycarlo2.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = pycarlo2.AuditLogApi(api_client)
    start_time = '2013-10-20T19:20:30+01:00' # datetime | The start of the time range, inclusive, as ISO 8601.
    end_time = '2013-10-20T19:20:30+01:00' # datetime | The end of the time range, as ISO 8601. Defaults to now. (optional)
    actor_emails = 'actor_emails_example' # str | Comma-separated emails. Only entries by these identities. Every Monte Carlo AI agent is listed under one shared address, which matches them all; `actor_types=agent` does too. At most 100 emails. (optional)
    actor_types = 'actor_types_example' # str | Comma-separated kinds of identity. Only entries by these kinds. Takes `person`, `service_api_key`, `mc_staff`, `agent`. (optional)
    event_types = 'event_types_example' # str | Comma-separated event types. Only entries of these types. Takes `API Called`, `UserLogin`, `UserLogout`, `PII Inventory Viewed`, `PII Sample Rows Viewed`, `PII Inventory Exported`, `Agent MCP Tool Called`. (optional)
    outcomes = 'outcomes_example' # str | Comma-separated outcomes. Only entries with these outcomes. Takes `succeeded`, `failed`, `denied`, `unknown`. (optional)
    object_refs = 'object_refs_example' # str | Comma-separated IDs the call received, each as `name:value`, such as `warehouse_id:<uuid>`. A bare `name` matches any value of that argument. Several values for one name match any of them. Every name must match. A value that contains a comma can't be filtered on. At most 100 names with 1000 values each. (optional)
    include_read_only_calls = False # bool | `true` to include read-only API calls. `false`, the default, leaves them out. (optional) (default to False)
    cursor = 'cursor_example' # str | Position to continue from, as returned in `next_cursor` by the previous page. Omit it to start from the first page. The value is opaque; do not build or modify one. (optional)
    limit = 50 # int | Maximum number of items to return, between 1 and 100. (optional) (default to 50)
    with_count = False # bool | Whether to also return the total number of items across every page, in `count`. Off by default: counting costs an extra query. (optional) (default to False)

    try:
        # List your account's audit log entries
        api_response = api_instance.list_audit_log_entries(start_time, end_time=end_time, actor_emails=actor_emails, actor_types=actor_types, event_types=event_types, outcomes=outcomes, object_refs=object_refs, include_read_only_calls=include_read_only_calls, cursor=cursor, limit=limit, with_count=with_count)
        print("The response of AuditLogApi->list_audit_log_entries:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling AuditLogApi->list_audit_log_entries: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **start_time** | **datetime**| The start of the time range, inclusive, as ISO 8601. | 
 **end_time** | **datetime**| The end of the time range, as ISO 8601. Defaults to now. | [optional] 
 **actor_emails** | **str**| Comma-separated emails. Only entries by these identities. Every Monte Carlo AI agent is listed under one shared address, which matches them all; &#x60;actor_types&#x3D;agent&#x60; does too. At most 100 emails. | [optional] 
 **actor_types** | **str**| Comma-separated kinds of identity. Only entries by these kinds. Takes &#x60;person&#x60;, &#x60;service_api_key&#x60;, &#x60;mc_staff&#x60;, &#x60;agent&#x60;. | [optional] 
 **event_types** | **str**| Comma-separated event types. Only entries of these types. Takes &#x60;API Called&#x60;, &#x60;UserLogin&#x60;, &#x60;UserLogout&#x60;, &#x60;PII Inventory Viewed&#x60;, &#x60;PII Sample Rows Viewed&#x60;, &#x60;PII Inventory Exported&#x60;, &#x60;Agent MCP Tool Called&#x60;. | [optional] 
 **outcomes** | **str**| Comma-separated outcomes. Only entries with these outcomes. Takes &#x60;succeeded&#x60;, &#x60;failed&#x60;, &#x60;denied&#x60;, &#x60;unknown&#x60;. | [optional] 
 **object_refs** | **str**| Comma-separated IDs the call received, each as &#x60;name:value&#x60;, such as &#x60;warehouse_id:&lt;uuid&gt;&#x60;. A bare &#x60;name&#x60; matches any value of that argument. Several values for one name match any of them. Every name must match. A value that contains a comma can&#39;t be filtered on. At most 100 names with 1000 values each. | [optional] 
 **include_read_only_calls** | **bool**| &#x60;true&#x60; to include read-only API calls. &#x60;false&#x60;, the default, leaves them out. | [optional] [default to False]
 **cursor** | **str**| Position to continue from, as returned in &#x60;next_cursor&#x60; by the previous page. Omit it to start from the first page. The value is opaque; do not build or modify one. | [optional] 
 **limit** | **int**| Maximum number of items to return, between 1 and 100. | [optional] [default to 50]
 **with_count** | **bool**| Whether to also return the total number of items across every page, in &#x60;count&#x60;. Off by default: counting costs an extra query. | [optional] [default to False]

### Return type

[**PagedAuditLogEntryOut**](PagedAuditLogEntryOut.md)

### Authorization

[GatewayAuth](../README.md#GatewayAuth)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json, application/problem+json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | OK |  -  |
**422** | Unprocessable Entity |  -  |
**503** | Service Unavailable |  -  |
**401** | Authentication credentials are missing or invalid. |  -  |
**403** | The request was authenticated, but the caller is not allowed to perform this operation. Read &#x60;code&#x60; to tell the reasons apart: &#x60;account_frozen&#x60; means the account is paused, rather than that the caller lacks permission. |  -  |
**500** | An unexpected error prevented the request from being processed. |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

