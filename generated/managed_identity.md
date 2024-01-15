<!--
Replace this comment with an introduction about the module!
Text and markdown up here will be preserved over time,
while the rest of the wiki page is generated from the release process.
-->
<!-- WARNING: Sections below this comment will be replaced and/or added to automatically. -->

<!-- BEGIN DOCS -->
# Module Location
To use this module in your Terraform, use the below source value.
```hcl
module "managed_identity" {
  source = "git::https://github.com/krukowskid/terraform-modules-monorepo-on-github.git?ref=managed_identity/v1.0.1"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 0.14.9 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | ~> 3.58.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | ~> 3.58.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [azurerm_federated_identity_credential.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/federated_identity_credential) | resource |
| [azurerm_role_assignment.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_user_assigned_identity.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/user_assigned_identity) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_environment"></a> [environment](#input\_environment) | The name of environment. | `string` | n/a | yes |
| <a name="input_location"></a> [location](#input\_location) | The location/region where the managed identity is created. | `string` | n/a | yes |
| <a name="input_name"></a> [name](#input\_name) | Managed identity name. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | The name of the resource group in which to create the managed identity | `string` | n/a | yes |
| <a name="input_common_tags"></a> [common\_tags](#input\_common\_tags) | Defines additional, custom values used during tagging resources. | `map(string)` | `{}` | no |
| <a name="input_oidc"></a> [oidc](#input\_oidc) | Configure OIDC federation settings to establish a trusted token mechanism between the Kubernetes cluster and external systems. | <pre>object({<br>    enabled                        = bool<br>    audience                       = optional(list(string), ["api://AzureADTokenExchange"])<br>    issuer_url                     = string<br>    kubernetes_namespace           = string<br>    kubernetes_serviceaccount_name = string<br>    kubernetes_cluster_name        = string<br>  })</pre> | <pre>{<br>  "enabled": false,<br>  "issuer_url": "",<br>  "kubernetes_cluster_name": "",<br>  "kubernetes_namespace": "",<br>  "kubernetes_serviceaccount_name": ""<br>}</pre> | no |
| <a name="input_permissions"></a> [permissions](#input\_permissions) | Defines a list of role names and scopes to assign to the managed identity. | <pre>list(object({<br>    scope                            = string<br>    role_name                        = string<br>    skip_service_principal_aad_check = optional(bool, false)<br>  }))</pre> | `[]` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_client_id"></a> [client\_id](#output\_client\_id) | The client ID of created managed identity |
| <a name="output_id"></a> [id](#output\_id) | The ID of created managed identity |
| <a name="output_principal_id"></a> [principal\_id](#output\_principal\_id) | The principal ID of created managed identity |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.1 (2024-01-15)
* PR [#17](https://github.com/krukowskid/terraform-modules-monorepo-on-github/pull/17) - fix: variable description
```
fix "resource_group_name" variable description
```

## v1.0.0 (2023-09-21)
* PR [#7](https://github.com/krukowskid/terraform-modules-monorepo/pull/7) - feat: ✨ first release of app config and MI modules
```
added first working version of module
```