# The path into core

The proof of concept works from end to end, but core does not take it as one piece. It moves as a small foundation, and then one kind of data at a time. Each piece is reviewed by the maintainers of the subsystem it touches and pays off on its own.

| Piece | What it needs first | In the proof of concept |
|---|---|---|
| [The foundation](#foundation): Portable Schema, structures, resources and operations | Nothing | Built |
| [Simple config](#simple-config) | The foundation | Built |
| [Config entities](#config-entities) | The foundation | Built for content types |
| [Plugin settings](#plugin-settings) | Portable Schema | Built for five kinds of plugin |
| [Config that holds plugins](#config-with-plugins) | Config entities and plugin settings | Built for placed blocks and fields |
| [Content entities](#content-entities) | The foundation | Built for fields with a single value |
| [Generated forms](#generated-forms) | The kind of data the form edits | Built for each kind above |

Simple config comes first because it is the simplest, and config entities before plugin settings because most settings people edit are config entities. Content entities go beside all of these, because what they still need is different.

## The foundation {#foundation}

**[Portable Schema](../concepts/portable-schema.md).** The builder a module declares its keys with, and the validators that check values against them. Where a module has no Portable Schema definitions of its own, they are filled in by reading what it has: config schema, field definitions or a JSON Schema document. A module describes the data it owns once, and PHP and JavaScript check it by the same rules.

**[Structures](../concepts/structures.md), [resources and operations](../concepts/resources-operations.md).** A structure describes a thing's data. A resource is a structure with a place to store it, and its operations are the actions on it, each with a permission and an input that is checked the same way wherever it comes from. From each operation come a Tool API tool, an HTTP endpoint with its OpenAPI description, and a Drush command.

## One kind of data at a time

### Simple config {#simple-config}

A settings object such as site information.

| | |
|---|---|
| **Core has** | Config schema, and a form whose route asks a permission. `Config::save()` casts values to the schema and checks no constraint |
| **Core gains** | Operations on a config object beside its form(s), each with a permission. A write through one checks the whole object against its schema before anything is saved |
| **Built** | [Site information](../adopting/site-information.md), declared as core would convert it, and the performance settings, read from their config schema |
| **Not solved** | Another module's keys have [no place to be stored](#at-the-same-time). A form that already maps its elements to config with `#config_target`, and the resource beside it, do not yet describe the same thing |

### Config entities {#config-entities}

A content type or a user role. Most of a site's structure is stored this way.

| | |
|---|---|
| **Core has** | Storage, an access handler, forms and routes. An entity form sets its values on the entity, and saving casts them to the schema and checks no constraint |
| **Core gains** | A resource beside the entity type's form and access handlers, with create, update and delete as operations. What would be saved is checked against its config schema first |
| **Built** | Content types, with the machine name computed from the label |
| **Not solved** | Config schema does not say which keys a person sets and which code sets, so a resource cannot be derived from it and is [written by hand](../open/index.md#config-entities) |

### Plugin settings {#plugin-settings}

The settings of a block, a formatter or a condition. They are a structure, with no operations of their own: whatever uses the plugin stores them.

| | |
|---|---|
| **Core has** | Config schema for each plugin, its default settings, and a form with build, validate and submit methods |
| **Core gains** | A plugin names its structure, on its own class or a separate one. The settings form, its checks and the defaults come from it, and so does what any operation that uses the plugin accepts |
| **Built** | Blocks, formatters, conditions, actions and a field type's field settings |
| **Not solved** | A field type's storage settings have no form drawn from a structure yet. Image effects, CKEditor 5 plugins and media sources are not tried |

### Config that holds plugins {#config-with-plugins}

A placed block, a field, an image style or a text format: a config entity whose settings depend on which plugin was chosen, or on a list of them.

| | |
|---|---|
| **Core has** | What config entities have, and plugin collections |
| **Core gains** | A settings key that depends on the plugin chosen. It is read from the structure the plugin declares, or from the plugin's config schema where it declares none |
| **Built** | [Placed blocks](../adopting/place-block.md), with their list of visibility conditions, and [fields](../adopting/fields-and-tools.md) with their storage |
| **Not solved** | Image styles and text formats, whose plugins are lists a person orders, are the next ones to try. A block plugin that needs a context is not offered |

### Content entities {#content-entities}

A node, a media item or a user. Core already has most of what an operation needs here, so nobody writes a class: each bundle's resource is derived from its field definitions.

| | |
|---|---|
| **Core has** | Field definitions, storage, access per field, and validation that content forms and JSON:API run. JSON:API already reads and writes them |
| **Core gains** | Named operations with one description of their input, the same for a form, a Tool API tool, HTTP and Drush |
| **Built** | Create, read, update and delete for a bundle, for single-value fields of the common field types: text, numbers, dates, lists, links and references |
| **Not solved** | Fields with more than one value, translations, and what other modules add to the form, such as a path alias, a menu link or the moderation state. Keys another module adds have nowhere to be stored. How this relates to JSON:API is [open](../open/later.md) |

Nothing here waits for the config work, and the config work does not wait for it.

## Generated forms, when wanted {#generated-forms}

A [form drawn from the same description](../concepts/resources-operations.md#forms) is the last part of each kind, not a last step for everything. An owner can switch its simple config form while nobody has touched content entities, or never switch. Nothing asks Form API to change before the first of them.

## Not on the path yet {#not-yet}

- **Views.** Its plugins define their options in a language of their own. Reading it is worth trying, but it is not a small adapter.
- **Layout Builder.** A section holds block plugins, which plugin settings cover, but an inline block stores a whole content entity inside config.
- **Menu links.** Their forms write to the menu tree, which is neither config nor a content entity.

## At the same time

**Groundwork in core** ([Groundwork](groundwork.md)). Core's data definitions learn to state a default, examples, labels for choices, and rules that depend on another key, such as a price that is required only when pricing is "paid". These changes can land now. A module that changes nothing is still read from its config schema and field definitions, so the more those can state, the more it offers without any work of its own. A declared key states all of these already, so the two do not wait for each other.

**A place in simple config for another module's keys.** A key an alter adds to a config entity is stored in the third-party settings core already gives it. Simple config has no such place, so a module that extends it keeps a config object of its own. A small change to core would give it one, and nothing waits for it.

## How a piece moves

Each is prototyped in the proof of concept, extracted as a change to one core subsystem, tried on real core and contributed modules, filed as a core issue that stands on its own, and reviewed by that subsystem's maintainers. What review changes goes back into the proof of concept.

None of these pieces is drafted as a core issue yet. Three groundwork issues are open in core's queue, and the rest of the groundwork is drafted in the proof of concept's [core gaps](https://git.drupalcode.org/project/surface/-/blob/b6564983/docs/core-gaps.md#the-order), which still uses an earlier order of five steps.

## What stays out

Staged edits, a React client and a code generator stay in the proof of concept and are not proposed now ([Stays in the proof of concept](stays-in-poc.md)).

!!! question "TBD"
    HTTP endpoints and their OpenAPI document are assumed throughout; where they live is [open](../open/later.md).

The proof of concept shows that a thing's rules can be stated once and that every way in can be held to them. It does not show that this order is the only one, or that its PHP API is the one core should adopt. Whether each piece fits a minor release is checked on [Release fit](release-fit.md).

!!! question "TBD"
    Where the pieces land in core, and under which names, is an [open question](../open/index.md#where-the-parts-land). The foundation also depends on which schema language core adopts, and on its license ([open question](../open/index.md#schema-language)).
