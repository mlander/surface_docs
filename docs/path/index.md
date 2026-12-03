# The path into core

The proof of concept has an example of each kind of data below. They show that the approach works; they are not the code core would take, and core does not take everything as one piece. It moves as a small foundation, and then one kind of data at a time. Each piece is reviewed by the maintainers of the subsystem it touches and pays off on its own.

| Piece | What it needs first |
|---|---|
| [The foundation](#foundation): Portable Schema, structures, resources and operations | Nothing |
| [Simple config](#simple-config) | The foundation |
| [Config entities](#config-entities) | The foundation |
| [Plugin settings](#plugin-settings) | Portable Schema |
| [Config that holds plugins](#config-with-plugins) | Config entities and plugin settings |
| [Content entities](#content-entities) | The foundation |
| [Generated forms](#generated-forms) | The kind of data the form edits |

<figure class="diagram">
<svg viewBox="0 0 560 266" role="img" aria-label="The foundation leads to simple config, config entities and content entities. Plugin settings need only Portable Schema. Config that holds plugins needs config entities and plugin settings.">
<defs><marker id="dia-path" viewBox="0 0 8 8" refX="8" refY="4" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 8 4 0 8z" class="head"/></marker></defs>
<rect x="1" y="2" width="178" height="262" rx="4" class="accent fill"/>
<text x="14" y="24" class="b" text-anchor="start">The foundation</text>
<rect x="12" y="48" width="156" height="136" rx="4" class=""/>
<text x="24" y="98" class="b" text-anchor="start">Structures,</text>
<text x="24" y="120" class="b" text-anchor="start">resources and</text>
<text x="24" y="142" class="b" text-anchor="start">operations</text>
<rect x="12" y="200" width="156" height="52" rx="4" class=""/>
<text x="24" y="231" class="b" text-anchor="start">Portable Schema</text>
<rect x="232" y="2" width="146" height="52" rx="4" class=""/>
<text x="245" y="24" class="b" text-anchor="start">Simple config</text>
<text x="245" y="42" class="s" text-anchor="start">site information</text>
<rect x="232" y="68" width="146" height="52" rx="4" class=""/>
<text x="245" y="90" class="b" text-anchor="start">Content entities</text>
<text x="245" y="108" class="s" text-anchor="start">nodes</text>
<rect x="232" y="134" width="146" height="52" rx="4" class=""/>
<text x="245" y="156" class="b" text-anchor="start">Config entities</text>
<text x="245" y="174" class="s" text-anchor="start">content types</text>
<rect x="232" y="200" width="146" height="52" rx="4" class=""/>
<text x="245" y="222" class="b" text-anchor="start">Plugin settings</text>
<text x="245" y="240" class="s" text-anchor="start">a block's settings</text>
<rect x="428" y="157" width="131" height="72" rx="4" class=""/>
<text x="441" y="180" class="b" text-anchor="start">Config that</text>
<text x="441" y="198" class="b" text-anchor="start">holds plugins</text>
<text x="441" y="217" class="s" text-anchor="start">placed blocks</text>
<path d="M179 28 H228" class="line" marker-end="url(#dia-path)"/>
<path d="M179 94 H228" class="line" marker-end="url(#dia-path)"/>
<path d="M179 160 H228" class="line" marker-end="url(#dia-path)"/>
<path d="M168 226 H228" class="line" marker-end="url(#dia-path)"/>
<path d="M378 160 C408 160 396 184 424 184" class="line" marker-end="url(#dia-path)"/>
<path d="M378 226 C408 226 396 202 424 202" class="line" marker-end="url(#dia-path)"/>
</svg>
<figcaption>What each piece needs first. A generated form is the last part of each kind, when wanted.</figcaption>
</figure>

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
| **Not solved** | Another module's keys have [no place to be stored](#at-the-same-time). A form that already maps its elements to config with `#config_target`, and the resource beside it, do not yet describe the same thing |

**Examples:** [Site information](../adopting/site-information.md), with its keys declared as core would declare them, and [the performance settings](https://git.drupalcode.org/project/surface/-/tree/ffb1b077/modules/surface_examples_performance), with two of their keys read from config schema.

### Config entities {#config-entities}

A content type or a user role. Most of a site's structure is stored this way.

| | |
|---|---|
| **Core has** | Storage, an access handler, forms and routes. An entity form sets its values on the entity, and saving casts them to the schema and checks no constraint |
| **Core gains** | A resource beside the entity type's form and access handlers, with create, update and delete as operations. What would be saved is checked against its config schema first |
| **Not solved** | Config schema does not say which keys a person sets and which code sets, so a resource cannot be derived from it and is [written by hand](../open/index.md#config-entities) |

**Example:** [Content types](https://git.drupalcode.org/project/surface/-/tree/ffb1b077/modules/surface_examples_node_type), with a form beside core's for adding and editing one.

### Plugin settings {#plugin-settings}

The settings of a block, a formatter or a condition. They are a structure, with no operations of their own: whatever uses the plugin stores them.

| | |
|---|---|
| **Core has** | Config schema for each plugin, its default settings, and a form with build, validate and submit methods |
| **Core gains** | A plugin names its structure, on its own class or a separate one. The settings form, its checks and the defaults come from it, and so does what any operation that uses the plugin accepts |
| **Not solved** | A field type's storage settings have no form drawn from a structure yet. Image effects, CKEditor 5 plugins and media sources are not tried |

**Examples:** [A block and a formatter](https://git.drupalcode.org/project/surface/-/tree/ffb1b077/modules/surface_examples_plugins) whose settings forms come from a structure, and [the address field's settings](../adopting/fields-and-tools.md) from the contributed Address module.

### Config that holds plugins {#config-with-plugins}

A placed block, a field, an image style or a text format: a config entity whose settings depend on which plugin was chosen, or on a list of them.

| | |
|---|---|
| **Core has** | What config entities have, and plugin collections |
| **Core gains** | A settings key that depends on the plugin chosen. It is read from the structure the plugin declares, or from the plugin's config schema where it declares none |
| **Not solved** | Image styles and text formats, whose plugins are lists a person orders, are the next ones to try. A block plugin that needs a context is not offered |

**Examples:** [Placed blocks](../adopting/place-block.md), with their list of visibility conditions, and [fields](../adopting/fields-and-tools.md) with their storage.

### Content entities {#content-entities}

A node, a media item or a user. Core already has most of what an operation needs here, so nobody writes a class: each bundle's resource is derived from its field definitions.

| | |
|---|---|
| **Core has** | Field definitions, storage, access per field, and validation that content forms and JSON:API run. JSON:API already reads and writes them |
| **Core gains** | Named operations with one description of their input, the same for a form, a Tool API tool, HTTP and Drush |
| **Not solved** | Changing one value of a multi-value field without sending the others, translations, and what other modules add to the form, such as a path alias, a menu link or the moderation state. Keys another module adds have nowhere to be stored. How this relates to JSON:API is [open](../open/later.md) |

**Example:** [A basic page](https://git.drupalcode.org/project/surface/-/tree/ffb1b077/modules/surface_examples_entity) created, edited and deleted through operations derived from its field definitions. A field with several values is a list, and a write sends the whole list.

Nothing here waits for the config work, and the config work does not wait for it.

## Generated forms, when wanted {#generated-forms}

A [form drawn from the same description](../concepts/resources-operations.md#forms) is the last part of each kind, not a last step for everything. An owner can switch its simple config form while nobody has touched content entities, or never switch. Nothing asks Form API to change before the first of them.

## Not on the path yet {#not-yet}

- **Views.** Its plugins define their options in a language of their own. Reading it is worth trying, but it is not a small adapter.
- **Menu links.** Their forms write to the menu tree, which is neither config nor a content entity.

## At the same time

**Groundwork in core** ([Groundwork](groundwork.md)). Core's data definitions learn to state a default, examples, labels for choices, and rules that depend on another key, such as a price that is required only when pricing is "paid". These changes can land now. A module that changes nothing is still read from its config schema and field definitions, so the more those can state, the more it offers without any work of its own. A declared key states all of these already, so the two do not wait for each other.

**A place in simple config for another module's keys.** A key an alter adds to a config entity is stored in the third-party settings core already gives it. Simple config has no such place, so a module that extends it keeps a config object of its own. A small change to core would give it one, and nothing waits for it.

## How a piece moves

Each is prototyped in the proof of concept, extracted as a change to one core subsystem, tried on real core and contributed modules, filed as a core issue that stands on its own, and reviewed by that subsystem's maintainers. What review changes goes back into the proof of concept.

None of these pieces is drafted as a core issue yet. Three groundwork issues are open in core's queue, and the rest of the groundwork is drafted in the proof of concept's [core gaps](https://git.drupalcode.org/project/surface/-/blob/ffb1b077/docs/core-gaps.md#the-order), which still uses an earlier order of five steps.

## What stays out

Staged edits, a React client and a code generator stay in the proof of concept and are not proposed now ([Stays in the proof of concept](stays-in-poc.md)).

!!! question "TBD"
    HTTP endpoints and their OpenAPI document are assumed throughout; where they live is [open](../open/later.md).

The proof of concept shows that a thing's rules can be stated once and that every way in can be held to them. It does not show that this order is the only one, or that its PHP API is the one core should adopt. Whether each piece fits a minor release is checked on [Release fit](release-fit.md).

!!! question "TBD"
    Where the pieces land in core, and under which names, is an [open question](../open/index.md#where-the-parts-land). The foundation also depends on which schema language core adopts, and on its license ([open question](../open/index.md#schema-language)).
