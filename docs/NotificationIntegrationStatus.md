# NotificationIntegrationStatus

Whether an integration can deliver alerts.  `NEEDS_REAUTH`: the tool no longer accepts Monte Carlo's access; connect it again in the app. `WEBHOOK_SECRET_MISMATCH`: events the tool sends back are signed with a different secret than the one Monte Carlo holds. `ERROR`: the last delivery failed for another reason.

## Enum

* `OK` (value: `'OK'`)

* `NEEDS_REAUTH` (value: `'NEEDS_REAUTH'`)

* `WEBHOOK_SECRET_MISMATCH` (value: `'WEBHOOK_SECRET_MISMATCH'`)

* `ERROR` (value: `'ERROR'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


