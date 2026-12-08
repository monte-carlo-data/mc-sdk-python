# RedshiftIamAuthType

How Monte Carlo signs in to Redshift without a password.  `iam` has the collection agent's own AWS role fetch temporary database credentials, and needs a deployment with an AWS collection agent. `iam_assume_role` assumes a role in your AWS account first, then does the same.

## Enum

* `IAM` (value: `'iam'`)

* `IAM_ASSUME_ROLE` (value: `'iam_assume_role'`)

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


