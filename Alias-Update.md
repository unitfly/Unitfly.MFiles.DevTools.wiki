Alias Update enables batch set or update of vault structure items' aliases. Aliases are generated from structure item names that are optionally transformed (eq. changed casing, remove non-alphanumeric characters etc). For example, if using PascalCase name transformation, and name template `Class.{ObjectType}.{Class}`, class `Other document` will be assigned alias `Class.Document.OtherDOcument`.

M-Files structure elements that can be updated:
- object types
- value lists
- classes
- property definitions
- workflows
- workflow states
- workflow state transitions
- user groups
- named access control lists

## Configuration

Configuration file defines which aliases will be updated and how. It consists of four main elements:
- **Vault** defines M-Files connection parameters
- **AliasUpdateBehaviour** defines how aliases will be updated for each item: whether any existing alias will be overwritten, or if the new alias will be appended to existing ones, or no alias will be added if any already exist for that item
- **AliasTemplates** defines templates for alias name of each structure item type. These templates support placeholders that are dynamically resolved (optionally transformed) into structure item name.
- **ItemNameTransform** defines how item name will be transformed in generated alias.

### Vault

Defines connection to M-Files vault. Note that the login account used to connect to the vault should have administrative rights in order to be able to change aliases. Following properties are available.

| Property | Type | Required |
|----------|------|----------|
| VaultName | string | Yes |
| LoginType | one of:<br/>`MFiles` <br/>`Windows` | Yes |
| Domain | string | No |
| Username | string | No |
| Password | string | No |
| ProtocolSequence | string | No |
| NetworkAddress | string | No |
| Endpoint | string | No |
| LocalComputerName | string | No |
| EncryptedConnection | bool | No |

### ItemNameTransform

| Property | Type | Required |
|----------|------|----------|
| RemoveNonAlphaNumericChars | bool | Yes |
| RemoveWhiteSpace | bool | Yes |
| RemoveAccents | bool | Yes |
| Casing | one of: <br/>`Original` <br/>`UpperCase` <br/>`LowerCase` <br/>`PascalCase` <br/>`CamelCase` <br/>`HypenCase` <br/>`SnakeCase` | Yes |

### AliasUpdateBehaviour

One of `Overwrite`, `Append`, `SetIfEmpty`.

### AliasTemplates

Name templates for each structure item alias.

| Property | Type | Required | Available placeholders |
|----------|------|----------|------------------------|
| Class | string | No | `{Class}`, `{ObjectType}` |
| UserGroup | string | No | `{UserGroup}` |
| ObjectType | string | No | `{ObjectType}` |
| ValueList | string | No | `{ValueList}` |
| PropertyDef | string | No | `{PropertyDef}` |
| Workflow | string | No | `{Workflow}` |
| State | string | No | `{Workflow}`, `{State}` |
| StateTransition | string | No | `{Workflow}`, `{StateTransition}` |
| NamedACL | string | No | `{NamedACL}` |