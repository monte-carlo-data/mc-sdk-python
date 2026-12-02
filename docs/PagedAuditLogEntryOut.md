# PagedAuditLogEntryOut


## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**items** | [**List[AuditLogEntryOut]**](AuditLogEntryOut.md) | The items on this page, in the list&#39;s sort order. | 
**next_cursor** | **str** | Pass this as &#x60;cursor&#x60; to fetch the next page. Null when this is the last page. | 
**has_more** | **bool** | Whether there are more items after this page. | 
**count** | **int** | Total number of items across every page, counted when this page was read. Only returned when the request set &#x60;with_count&#x3D;true&#x60;; null otherwise, when counting took too long, or when &#x60;count_at_least&#x60; is set. Items added between pages can make it differ from what paging returns. | 
**count_at_least** | **int** | Set instead of &#x60;count&#x60; when at least this many items match, so counting stopped. Null otherwise. | 

## Example

```python
from pycarlo2.models.paged_audit_log_entry_out import PagedAuditLogEntryOut

# TODO update the JSON string below
json = "{}"
# create an instance of PagedAuditLogEntryOut from a JSON string
paged_audit_log_entry_out_instance = PagedAuditLogEntryOut.from_json(json)
# print the JSON string representation of the object
print(PagedAuditLogEntryOut.to_json())

# convert the object into a dict
paged_audit_log_entry_out_dict = paged_audit_log_entry_out_instance.to_dict()
# create an instance of PagedAuditLogEntryOut from a dict
paged_audit_log_entry_out_from_dict = PagedAuditLogEntryOut.from_dict(paged_audit_log_entry_out_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


