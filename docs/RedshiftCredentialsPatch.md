# RedshiftCredentialsPatch

A change to existing Redshift credentials.  A field left out is unchanged. An `ssl_*` field, or an IAM field other than `assumable_role`, set to null is cleared. `password` set to null is unchanged. `user` can be cleared only with an IAM mode, and `assumable_role` only when the mode does not need it. `host`, `port` and `db_name` cannot be cleared. Changing `auth_type` removes the fields of the old mode that the change does not send: the password when moving to an IAM mode, and the role and IAM fields when moving back to `password`. Sending an empty body returns the credentials as they are.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**host** | **str** | Hostname of the database endpoint. Changing it requires sending the credentials&#39; secrets again. | [optional] 
**port** | **int** | Port the database listens on. | [optional] 
**db_name** | **str** | Database to connect to. | [optional] 
**user** | **str** | Database user Monte Carlo signs in as. Credentials on &#x60;password&#x60; need one, sent or already stored. With &#x60;iam&#x60; or &#x60;iam_assume_role&#x60;, null clears it, and Monte Carlo then signs in as the IAM identity. | [optional] 
**password** | **str** | New password of the database user. Only with &#x60;password&#x60;. | [optional] 
**ssl_ca_data** | **str** | PEM text of the CA certificate the server&#39;s certificate is checked against. | [optional] 
**ssl_disabled** | **bool** | Connect without TLS. | [optional] 
**ssl_verify_cert** | **bool** | Check the server&#39;s certificate against the CA. | [optional] 
**ssl_verify_identity** | **bool** | Check the certificate and that it names the host. | [optional] 
**ssl_skip_cert_verification** | **bool** | Encrypt the connection without checking the server&#39;s certificate. | [optional] 
**auth_type** | [**RedshiftAuthType**](RedshiftAuthType.md) | How Monte Carlo signs in. &#x60;password&#x60; uses &#x60;user&#x60; and &#x60;password&#x60;. &#x60;iam&#x60; uses the collection agent&#39;s own AWS role, and needs a deployment with an AWS collection agent. &#x60;iam_assume_role&#x60; assumes &#x60;assumable_role&#x60; first. Omit it, or send null, to keep the current one. To move IAM credentials back to &#x60;password&#x60;, set &#x60;auth_type&#x60; to &#x60;password&#x60; and send &#x60;password&#x60;, and &#x60;user&#x60; if none is stored. | [optional] 
**assumable_role** | **str** | ARN of the IAM role in your AWS account to assume. Required with &#x60;iam_assume_role&#x60;, and refused with &#x60;password&#x60; and &#x60;iam&#x60;. | [optional] 
**external_id** | **str** | External id your role&#39;s trust policy requires, if it requires one. Only with &#x60;iam_assume_role&#x60;, and refused with &#x60;password&#x60; and &#x60;iam&#x60;. | [optional] 
**aws_region** | **str** | AWS region of the cluster or workgroup, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift endpoint or a Redshift-managed VPC endpoint. Set it for any other host, such as a PrivateLink or DNS alias host. Refused with &#x60;password&#x60;. | [optional] 
**cluster_identifier** | **str** | Provisioned cluster identifier, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift endpoint. Set it, or &#x60;workgroup_name&#x60;, for a VPC endpoint, PrivateLink or DNS alias host. Cannot be combined with &#x60;workgroup_name&#x60;. Refused with &#x60;password&#x60;. | [optional] 
**workgroup_name** | **str** | Redshift Serverless workgroup name, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift Serverless endpoint. Set it, or &#x60;cluster_identifier&#x60;, for a VPC endpoint, PrivateLink or DNS alias host. Cannot be combined with &#x60;cluster_identifier&#x60;. Refused with &#x60;password&#x60;. | [optional] 

## Example

```python
from pycarlo2.models.redshift_credentials_patch import RedshiftCredentialsPatch

# TODO update the JSON string below
json = "{}"
# create an instance of RedshiftCredentialsPatch from a JSON string
redshift_credentials_patch_instance = RedshiftCredentialsPatch.from_json(json)
# print the JSON string representation of the object
print(RedshiftCredentialsPatch.to_json())

# convert the object into a dict
redshift_credentials_patch_dict = redshift_credentials_patch_instance.to_dict()
# create an instance of RedshiftCredentialsPatch from a dict
redshift_credentials_patch_from_dict = RedshiftCredentialsPatch.from_dict(redshift_credentials_patch_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


