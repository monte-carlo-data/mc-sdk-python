# RedshiftIamCredentialsChangeValidateIn

A change to Redshift credentials, on an IAM mode, to validate.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**deployment_id** | **UUID** | Deployment that runs the validations. It has to be one &#x60;GET /deployments&#x60; lists, and it has to be able to reach the system the credentials are for. | 
**ssl_ca_data** | **str** | PEM text of the CA certificate the server&#39;s certificate is checked against. | [optional] 
**ssl_disabled** | **bool** | Connect without TLS. | [optional] 
**ssl_verify_cert** | **bool** | Check the server&#39;s certificate against the CA. | [optional] 
**ssl_verify_identity** | **bool** | Check the certificate and that it names the host. | [optional] 
**ssl_skip_cert_verification** | **bool** | Encrypt the connection without checking the server&#39;s certificate. | [optional] 
**host** | **str** | Hostname of the database endpoint. | [optional] 
**port** | **int** | Port the database listens on. | [optional] 
**db_name** | **str** | Redshift database to connect to. | [optional] 
**user** | **str** | Database user Monte Carlo signs in as. Credentials on &#x60;password&#x60; need one, sent or already stored. With &#x60;iam&#x60; or &#x60;iam_assume_role&#x60;, null clears it, and Monte Carlo then signs in as the IAM identity. | [optional] 
**auth_type** | [**RedshiftIamAuthType**](RedshiftIamAuthType.md) | How Monte Carlo signs in. &#x60;iam&#x60; uses the collection agent&#39;s own AWS role, and needs a deployment with an AWS collection agent. &#x60;iam_assume_role&#x60; assumes &#x60;assumable_role&#x60; first. Send the current mode to keep it. | 
**assumable_role** | **str** | ARN of the IAM role in your AWS account to assume. Required with &#x60;iam_assume_role&#x60;, and refused with &#x60;password&#x60; and &#x60;iam&#x60;. | [optional] 
**external_id** | **str** | External id your role&#39;s trust policy requires, if it requires one. Only with &#x60;iam_assume_role&#x60;, and refused with &#x60;password&#x60; and &#x60;iam&#x60;. | [optional] 
**aws_region** | **str** | AWS region of the cluster or workgroup, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift endpoint or a Redshift-managed VPC endpoint. Set it for any other host, such as a PrivateLink or DNS alias host. Refused with &#x60;password&#x60;. | [optional] 
**cluster_identifier** | **str** | Provisioned cluster identifier, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift endpoint. Set it, or &#x60;workgroup_name&#x60;, for a VPC endpoint, PrivateLink or DNS alias host. Cannot be combined with &#x60;workgroup_name&#x60;. Refused with &#x60;password&#x60;. | [optional] 
**workgroup_name** | **str** | Redshift Serverless workgroup name, for an IAM mode. When unset, it is derived from &#x60;host&#x60; if that is a standard Redshift Serverless endpoint. Set it, or &#x60;cluster_identifier&#x60;, for a VPC endpoint, PrivateLink or DNS alias host. Cannot be combined with &#x60;cluster_identifier&#x60;. Refused with &#x60;password&#x60;. | [optional] 

## Example

```python
from pycarlo2.models.redshift_iam_credentials_change_validate_in import RedshiftIamCredentialsChangeValidateIn

# TODO update the JSON string below
json = "{}"
# create an instance of RedshiftIamCredentialsChangeValidateIn from a JSON string
redshift_iam_credentials_change_validate_in_instance = RedshiftIamCredentialsChangeValidateIn.from_json(json)
# print the JSON string representation of the object
print(RedshiftIamCredentialsChangeValidateIn.to_json())

# convert the object into a dict
redshift_iam_credentials_change_validate_in_dict = redshift_iam_credentials_change_validate_in_instance.to_dict()
# create an instance of RedshiftIamCredentialsChangeValidateIn from a dict
redshift_iam_credentials_change_validate_in_from_dict = RedshiftIamCredentialsChangeValidateIn.from_dict(redshift_iam_credentials_change_validate_in_dict)
```
[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


