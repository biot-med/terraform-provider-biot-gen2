## 1.3.3

**Release date**: Dec 21, 2026
- [SOFT-10063] Upgraded `golang.org/x/net` to v0.60.0, which fixes its known high-severity vulnerabilities in `http2`

## 1.3.2

**Release date**: Dec 14, 2026
- [SOFT-10044] Fixed creating or updating a template whose string attribute has a digits-only default value (for example `"999999"` on a LABEL or PARAGRAPH attribute). The provider sent it as a number, and BioT rejected it with `ATTRIBUTE_VALUE_TYPE_MISMATCH`. Defaults of LABEL, PARAGRAPH, PHONE, EMAIL, TIMEZONE, LOCALE, LINK and SINGLE_SELECT attributes are now always sent as strings

## 1.3.1

**Release date**: Nov 26, 2026
- [SOFT-9953] Upgraded `google.golang.org/grpc` to v1.83.2, which fixes its known high-severity vulnerabilities

## 1.3.0

**Release date**: Nov 24, 2026
- [SOFT-9998] Added `biot_portal_view`, to manage portal builder view layouts in Terraform and copy them between environments
    - BioT creates views itself, so the resource finds the existing view by `portal_type`, `view_type` and `template_name` (or `entity_type_name`) and applies `config_json` to it. Destroying the resource leaves the view and its layout in BioT
    - `config_json` holds the layout in BioT's update view format (`attributes`, `measurements`, `tabs`) and replaces the whole layout on apply. Nulls, empty lists and formatting are ignored when comparing
    - Templates are referred to by name and code snippets by their code, so the same configuration works in every environment: the provider swaps in each environment's template ids and creates the snippets on apply, reusing the view's existing snippets when the code is unchanged
    - The view's template must exist first: add the `biot_template` to `depends_on`. A missing template fails the apply with an error naming it
    - Importable by `<portal_type>/<view_id>` or by identity, and listable with `terraform query` (filters: `portal_type`, `view_type`, `template_name`), so layouts designed in the BioT UI can be generated as configuration
    - The service user needs `SETTINGS_PORTAL_BUILDER_GET_PORTAL_VIEWS`, `SETTINGS_PORTAL_BUILDER_GET_VIEW`, `SETTINGS_PORTAL_BUILDER_UPDATE_VIEW`, `SETTINGS_GET_CODE_SNIPPET` and `SETTINGS_CREATE_CODE_SNIPPET`

## 1.2.0

**Release date**: Oct 26, 2026
- [SOFT-9901] Added `file_configuration.archive_after` to built-in and custom attributes, to move FILE and IMAGE attribute files to archive storage a set time after upload (for example `DAYS_30`; the server validates the value). No block means files stay in regular storage
    - Earlier provider versions clear this setting on apply
- [SOFT-9940] Added `validation.allowed_extensions` to template attributes: the ordered list of file extensions a FILE or IMAGE attribute accepts (for example `["pdf", "png"]`, `["<none>"]` for files without an extension, or `["*"]` alone for all types)
    - A new custom FILE or IMAGE attribute must set it (BioT rejects it otherwise). An existing attribute without it in the configuration keeps the list BioT holds; attributes that existed before read back `["*"]`
    - Read-only on built-in attributes; their list is set by BioT
- [SOFT-9940] Removed `validation.supported_mime_types`, which BioT no longer supports

## 1.1.0

**Release date**: Oct 07, 2026
- [SOFT-9880] Added ABAC (access-control) resources, so conditions, actions and rules can be managed in Terraform and promoted between environments
    - `biot_abac_condition`, `biot_abac_action` and `biot_abac_rule`, importable by id or, with an `import` block, by `identity = { id = "..." }`
    - The `<<BuiltIn>>` tag is managed by BioT and exposed as a read-only `built_in` attribute instead of appearing in `tags`
    - Changing the `value` (implementation) of an existing condition or action is refused at plan time; give it a new `id` to switch implementation
    - Rules that BioT stores with no API execution points can be imported and managed with `api_execution_points = []`. Creating a rule still requires at least one, which is checked at plan time
- [SOFT-9880] Added `terraform query` support (Terraform 1.14+) for all three ABAC resources, to list existing objects and generate the configuration to import them with `-generate-config-out`
    - Filters: `built_in` and `value` for conditions and actions; `built_in`, `api_id`, `action_id` and `condition_id` for rules
    - Static (`CLASS`) conditions and actions are not listed, since they cannot be created and take no params
    - Generated configuration refers to the provider as `biot-gen2`, so declare it under that name in `required_providers`
- Upgraded `terraform-plugin-framework` to v1.19.0

## 1.0.11

**Release date**: Sep 14, 2026
- [SOFT-9875] Fixed `validation.unique` being planned as `false` even when set to `true` in the configuration, caused by the schema default overwriting configured values inside the attribute sets

## 1.0.10

**Release date**: Jun 21, 2026
- [SOFT-9713] Added `ui_configuration` to template attributes for configuring date/date-time display style

## 1.0.9

**Release date**: Jun 04, 2026
- [SOFT-9662] added branding category to organization template
    - Support supported mime types in validation
    - Support `public_access` - a read-only field on built-in attributes only.

## 1.0.8

**Release date**: Jul 22, 2026
- [SOFT-9778] Fixed Provider produced inconsistent result after apply error caused by the `validation.unique` attribute not being marked as `Computed`

## 1.0.7

**Release date**: Jun 03, 2026
- [SOFT-9695] Vulnerability fixes

## 1.0.4

**Release date**: JAN 27, 2026
- Testing jenkins

## 1.0.3

**Release date**: JAN 27, 2026

- fixed lowerange, uperrange, min, max bug - change them from int to number so we ca
n accept both int and float

## 1.0.2

**Release date**: NOV 26, 2025

## Changes

- Fixed default_value validation to support object and not just strings

## 1.0.1

**Release date**: Nov 23, 2025

## Changes

- Added token caching to reduce API calls by reusing access tokens across multiple terraform operations

## 1.0.0

**Release date**: Sep 30, 2025 

## Changes

- First Version