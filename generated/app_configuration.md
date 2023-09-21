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
module "app_configuration" {
  source = "git::https://github.com/krukowskid/terraform-modules-monorepo.git?ref=app_configuration/v1.0.1"
  # also any inputs for the module (see below)
}
```
# Module Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | ~> 1.3.4 |
| <a name="requirement_azurecaf"></a> [azurecaf](#requirement\_azurecaf) | ~> 1.2.23 |
| <a name="requirement_azurerm"></a> [azurerm](#requirement\_azurerm) | ~> 3.58.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_azurecaf"></a> [azurecaf](#provider\_azurecaf) | ~> 1.2.23 |
| <a name="provider_azurerm"></a> [azurerm](#provider\_azurerm) | ~> 3.58.0 |

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_azure_region"></a> [azure\_region](#module\_azure\_region) | claranet/regions/azurerm | 6.1.0 |

## Resources

| Name | Type |
|------|------|
| [azurecaf_name.this](https://registry.terraform.io/providers/aztfmod/azurecaf/latest/docs/resources/name) | resource |
| [azurerm_app_configuration.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/app_configuration) | resource |
| [azurerm_app_configuration_key.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/app_configuration_key) | resource |
| [azurerm_role_assignment.app_configuration_data_owners](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_role_assignment.app_configuration_data_readers](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/role_assignment) | resource |
| [azurerm_resource_group.this](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/data-sources/resource_group) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_caf_resources_suffix"></a> [caf\_resources\_suffix](#input\_caf\_resources\_suffix) | Defines CAF resources suffix. | `string` | n/a | yes |
| <a name="input_configurations_key_prefix"></a> [configurations\_key\_prefix](#input\_configurations\_key\_prefix) | Prefix value that will be applied to all passed keys: 'app\_configuration\_key\_prefix:each\_passed\_key'. | `string` | n/a | yes |
| <a name="input_environment"></a> [environment](#input\_environment) | Environment name and number. | <pre>object({<br>    name   = string<br>    number = number<br>  })</pre> | n/a | yes |
| <a name="input_project_name"></a> [project\_name](#input\_project\_name) | Project name. | `string` | n/a | yes |
| <a name="input_resource_group_name"></a> [resource\_group\_name](#input\_resource\_group\_name) | Resource group name where App Configuration will be created. | `string` | n/a | yes |
| <a name="input_app_configuration_id"></a> [app\_configuration\_id](#input\_app\_configuration\_id) | App Configuration ID created outside of the module. | `string` | `null` | no |
| <a name="input_caf_name"></a> [caf\_name](#input\_caf\_name) | CAF custom basename of the resource to create. | `string` | `""` | no |
| <a name="input_common_tags"></a> [common\_tags](#input\_common\_tags) | A mapping of additional tags to assign to the resources. | `map(string)` | `{}` | no |
| <a name="input_configurations"></a> [configurations](#input\_configurations) | List of user provided config to upload into app configuration service. | <pre>list(object({<br>    values = map(any)<br>    type   = string<br>    label  = string<br>  }))</pre> | `[]` | no |
| <a name="input_data_owners"></a> [data\_owners](#input\_data\_owners) | Defines list of AD Objects ID to be assigned to app configuration Data Owner role. | `map(string)` | `{}` | no |
| <a name="input_data_readers"></a> [data\_readers](#input\_data\_readers) | Defines list of AD Objects ID to be assigned to app configuration Data Readers role. | `map(string)` | `{}` | no |
| <a name="input_encryption"></a> [encryption](#input\_encryption) | Defines App Configuration encryption block | <pre>list(object({<br>    key_vault_key_identifier = optional(string)<br>    identity_client_id       = optional(string)<br>  }))</pre> | `[]` | no |
| <a name="input_key_vault_uri"></a> [key\_vault\_uri](#input\_key\_vault\_uri) | Keyvault URI which will be appended to reference values to build full seecret reference. | `string` | `""` | no |
| <a name="input_local_auth_enabled"></a> [local\_auth\_enabled](#input\_local\_auth\_enabled) | Whether local authentication methods is enabled. | `bool` | `false` | no |
| <a name="input_public_network_access"></a> [public\_network\_access](#input\_public\_network\_access) | The Public Network Access setting of the App Configuration. | `string` | `"Disabled"` | no |
| <a name="input_purge_protection"></a> [purge\_protection](#input\_purge\_protection) | Whether Purge Protection is enabled. | `bool` | `true` | no |
| <a name="input_sku_tier"></a> [sku\_tier](#input\_sku\_tier) | The SKU name of the App Configuration. | `string` | `"standard"` | no |
| <a name="input_soft_delete_retention_days"></a> [soft\_delete\_retention\_days](#input\_soft\_delete\_retention\_days) | The number of days that items should be retained for once soft-deleted. | `number` | `7` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_endpoint"></a> [endpoint](#output\_endpoint) | App Configuration resource endpoint. |
| <a name="output_id"></a> [id](#output\_id) | App Configuration resource ID. |
| <a name="output_name"></a> [name](#output\_name) | App Configuration resource name. |
<!-- END_TF_DOCS -->
<!-- END DOCS -->


# Changelog
<!-- CHANGELOG MARKER -->
## v1.0.1 (2023-09-21)
* PR [#8](https://github.com/krukowskid/terraform-modules-monorepo/pull/8) - refactor: 💄 change reference name of azurecaf_name resource
```
changed reference name of azurecaf_name resource
```

## v1.0.0 (2023-09-21)
* PR [#7](https://github.com/krukowskid/terraform-modules-monorepo/pull/7) - feat: ✨ first release of app config and MI modules
```
added first working version of module
```