[ouroboros-monorepo](../README.md) / [Modules](../modules.md) / [apps/contact/src/contact.service/commands](../modules/apps_contact_src_contact_service_commands.md) / AddGlobalTagCommand

# Class: AddGlobalTagCommand

[apps/contact/src/contact.service/commands](../modules/apps_contact_src_contact_service_commands.md).AddGlobalTagCommand

## Hierarchy

- `AbstractCommand`

  ↳ **`AddGlobalTagCommand`**

## Table of contents

### Constructors

- [constructor](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#constructor)

### Properties

- [executionStatus](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#executionstatus)
- [options](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#options)
- [skipPostExecute](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#skippostexecute)

### Accessors

- [commandName](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#commandname)
- [context](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#context)
- [service](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#service)

### Methods

- [addAdditionalCommands](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#addadditionalcommands)
- [execute](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#execute)
- [getAdditionalCommands](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#getadditionalcommands)
- [getRequiredAbilities](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#getrequiredabilities)
- [ignoreErrors](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#ignoreerrors)
- [postExecute](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#postexecute)
- [setCommandName](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#setcommandname)
- [setContext](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#setcontext)
- [setService](apps_contact_src_contact_service_commands.AddGlobalTagCommand.md#setservice)

## Constructors

### constructor

• **new AddGlobalTagCommand**(`params`)

#### Parameters

| Name | Type |
| :------ | :------ |
| `params` | [`AddGlobalTagCommandParams`](libs_http_clients_src_contact_service_client_command_params.AddGlobalTagCommandParams.md) |

#### Overrides

AbstractCommand.constructor

#### Defined in

[apps/contact/src/contact.service/commands/add-global-tag-command.ts:7](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/commands/add-global-tag-command.ts#L7)

## Properties

### executionStatus

• **executionStatus**: `ExecutionStatus` = `ExecutionStatus.NOT_STARTED`

#### Inherited from

AbstractCommand.executionStatus

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:25](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L25)

___

### options

• **options**: `GenericCommandOptions`

#### Inherited from

AbstractCommand.options

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:23](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L23)

___

### skipPostExecute

• **skipPostExecute**: `boolean` = `false`

#### Inherited from

AbstractCommand.skipPostExecute

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:27](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L27)

## Accessors

### commandName

• `get` **commandName**(): `string`

#### Returns

`string`

#### Inherited from

AbstractCommand.commandName

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:78](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L78)

___

### context

• `get` **context**(): `InternalContext`

#### Returns

`InternalContext`

#### Inherited from

AbstractCommand.context

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:86](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L86)

___

### service

• `get` **service**(): `ContactService`

#### Returns

`ContactService`

#### Inherited from

AbstractCommand.service

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:93](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L93)

## Methods

### addAdditionalCommands

▸ **addAdditionalCommands**(`additionalCommandsSchema`, `options?`): `void`

**`description`** Adds an array of commands to the ones that will be processed after the current one.
Optionally supports "ignoreErrors" to swallow errors and not run "postExecute" for failed commands

#### Parameters

| Name | Type |
| :------ | :------ |
| `additionalCommandsSchema` | `CommandSchema`[] |
| `options?` | `GenericCommandOptions` |

#### Returns

`void`

#### Inherited from

AbstractCommand.addAdditionalCommands

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:45](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L45)

___

### execute

▸ **execute**(`contact`): `Promise`<`ContactInterface`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contact` | `ContactInterface` |

#### Returns

`Promise`<`ContactInterface`\>

#### Overrides

AbstractCommand.execute

#### Defined in

[apps/contact/src/contact.service/commands/add-global-tag-command.ts:11](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/commands/add-global-tag-command.ts#L11)

___

### getAdditionalCommands

▸ **getAdditionalCommands**(): `CommandInterface`[]

#### Returns

`CommandInterface`[]

#### Inherited from

AbstractCommand.getAdditionalCommands

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:74](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L74)

___

### getRequiredAbilities

▸ **getRequiredAbilities**(): `any`[]

#### Returns

`any`[]

#### Inherited from

AbstractCommand.getRequiredAbilities

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:108](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L108)

___

### ignoreErrors

▸ **ignoreErrors**(): `void`

#### Returns

`void`

#### Inherited from

AbstractCommand.ignoreErrors

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:37](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L37)

___

### postExecute

▸ **postExecute**(`contact`): `Promise`<`void`\>

#### Parameters

| Name | Type |
| :------ | :------ |
| `contact` | `Readonly`<`ContactInterface`\> |

#### Returns

`Promise`<`void`\>

#### Inherited from

AbstractCommand.postExecute

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:103](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L103)

___

### setCommandName

▸ `Protected` **setCommandName**(`name`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `name` | `string` |

#### Returns

`void`

#### Inherited from

AbstractCommand.setCommandName

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:82](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L82)

___

### setContext

▸ **setContext**(`context`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `context` | `InternalContext` |

#### Returns

`void`

#### Inherited from

AbstractCommand.setContext

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:33](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L33)

___

### setService

▸ **setService**(`service`): `void`

#### Parameters

| Name | Type |
| :------ | :------ |
| `service` | `ContactService` |

#### Returns

`void`

#### Inherited from

AbstractCommand.setService

#### Defined in

[apps/contact/src/contact.service/helpers/abstract-command.ts:29](https://github.com/BeameryHQ/ouroboros-monorepo/blob/883588d3/apps/contact/src/contact.service/helpers/abstract-command.ts#L29)
