# RedshiftCredentialsIn

What to create Redshift credentials with.  With `password`, the default, send `user` and `password`. With `iam` or `iam_assume_role`, send no password: Redshift issues temporary credentials.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** | Hostname of the database endpoint. | 
**port** | **int** | Port the database listens on. | 
**user** | **str** | Database user Monte Carlo signs in as. Required with &#x60;password&#x60;. Optional with &#x60;iam&#x60; and &#x60;iam_assume_role&#x60;: without one, Monte Carlo signs in as the IAM identity. | [optional] 
**password** | **str** | Password of the database user. Required with &#x60;password&#x60;, and refused otherwise. Stored by Monte Carlo and never returned. | [optional] 
**ssl_ca_data** | **str** | PEM text of the CA certificate the server&#39;s certificate is checked against. | [optional] 
**ssl_disabled** | **bool** | Connect without TLS. | [optional] 
**ssl_verify_cert** | **bool** | Check the server&#39;s certificate against the CA. | [optional] 
**ssl_verify_identity** | **bool** | Check the certificate and that it names the host. | [optional] 
**ssl_skip_cert_verification** | **bool** | Encrypt the connection without checking the server&#39;s certificate. | [optional] 
**db_name** | **str** | Redshift database to connect to. | 
**auth_type** | [**RedshiftAuthType**](RedshiftAuthType.md) | How Monte Carlo signs in. &#x60;password&#x60; uses &#x60;user&#x60; and &#x60;password&#x60;. &#x60;iam&#x60; uses the collection agent&#39;s own AWS role, and needs a deployment with an AWS collection agent. &#x60;iam_assume_role&#x60; assumes &#x60;assumable_role&#x60; first. Omit it for &#x60;password&#x60; when creating. On an update, leaving it out keeps the current mode. To move IAM credentials back to &#x60;password&#x60;, set &#x60;auth_type&#x60; to &#x60;password&#x60; and send &#x60;password&#x60;, and &#x60;user&#x60; if none is stored. | [optional] 
**assumable_role** | **str** | ARN of the IAM role in your AWS account to assume. Required with &#x60;iam_assume_role&#x60;, and refused with &#x60;password&#x60; and &#x60;iam&#x60;. | [optional] 
**external_id** | **str** | External id your role&#39;s trust policy requires, if it requires one. Only with &#x60;iam_assume_role&#x60;, and refused with &#x60;password&#x60; and &#x60;iam&#x60;. | [optional] 
**aws_region** | **str** | AWS region of the cluster or workgroup, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift endpoint or a Redshift-managed VPC endpoint. Set it for any other host, such as a PrivateLink or DNS alias host. Refused with &#x60;password&#x60;. | [optional] 
**cluster_identifier** | **str** | Provisioned cluster identifier, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift endpoint. Set it, or &#x60;workgroup_name&#x60;, for a VPC endpoint, PrivateLink or DNS alias host. Cannot be combined with &#x60;workgroup_name&#x60;. Refused with &#x60;password&#x60;. | [optional] 
**workgroup_name** | **str** | Redshift Serverless workgroup name, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift Serverless endpoint. Set it, or &#x60;cluster_identifier&#x60;, for a VPC endpoint, PrivateLink or DNS alias host. Cannot be combined with &#x60;cluster_identifier&#x60;. Refused with &#x60;password&#x60;. | [optional] 

## Example

```python
from pycarlo2.models.redshift_credentials_in import RedshiftCredentialsIn

# TODO update the JSON string below
json = "{}"
# create an instance of RedshiftCredentialsIn from a JSON string
redshift_credentials_in_instance = RedshiftCredentialsIn.from_json(json)
# print the JSON string representation of the object
print(RedshiftCredentialsIn.to_json())

# convert the object into a dict
redshift_credentials_in_dict = redshift_credentials_in_instance.to_dict()
# create an instance of RedshiftCredentialsIn from a dict
redshift_credentials_in_from_dict = RedshiftCredentialsIn.from_dict(redshift_credentials_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


