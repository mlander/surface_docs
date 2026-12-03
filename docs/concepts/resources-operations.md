---
topic: resource
human_reviewed: 2026-11-30
---

# Resources and operations

A resource is a thing with identity and storage: a config object, a placed block, a content type, a node. An operation is a named action on it, with its input, a permission and its checks. A form, a Tool API tool, an HTTP call and Drush are each one way to run an operation, and all of them run the same checks.

Entity types already have most of this: storage, access per field and, for content entities, validation that JSON:API and REST run on a write. A simple config object has none of it. Its form class holds the checks and its route holds the permission, so a Drush command, a config action or an agent that writes the same settings asks no permission and runs no validation unless its author wrote them. Operations give a config object named actions, each with a permission, and validates a write through one against its config schema before it saves.

<figure class="diagram">
<svg viewBox="0 0 560 384" role="img" aria-label="An operation asks the permission and access, takes the input, checks the rules, has storage prepare the write, and then saves. A refusal can come from any step before the save. A dry run stops after storage has prepared.">
<defs><marker id="dia-run" viewBox="0 0 8 8" refX="8" refY="4" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 8 4 0 8z" class="head"/></marker></defs>
<text x="280" y="14" class="s" text-anchor="middle">generated form, Tool API tool, HTTP or Drush</text>
<path d="M280 20 V40" class="line" marker-end="url(#dia-run)"/>
<rect x="150" y="42" width="260" height="52" rx="4" class=""/>
<text x="163" y="64" class="b" text-anchor="start">Permission and access</text>
<text x="163" y="82" class="s" text-anchor="start">may this account do this?</text>
<path d="M280 94 V112" class="line" marker-end="url(#dia-run)"/>
<path d="M410 68 H450" class="line read"/>
<rect x="150" y="114" width="260" height="52" rx="4" class=""/>
<text x="163" y="136" class="b" text-anchor="start">Input</text>
<text x="163" y="154" class="s" text-anchor="start">unknown keys refused, values cast</text>
<path d="M280 166 V184" class="line" marker-end="url(#dia-run)"/>
<path d="M410 140 H450" class="line read"/>
<rect x="150" y="186" width="260" height="52" rx="4" class=""/>
<text x="163" y="208" class="b" text-anchor="start">Rules</text>
<text x="163" y="226" class="s" text-anchor="start">each key, and between keys</text>
<path d="M280 238 V256" class="line" marker-end="url(#dia-run)"/>
<path d="M410 212 H450" class="line read"/>
<rect x="150" y="258" width="260" height="52" rx="4" class=""/>
<text x="163" y="280" class="b" text-anchor="start">Storage prepares</text>
<text x="163" y="298" class="s" text-anchor="start">its checks on what would be saved</text>
<path d="M280 310 V328" class="line" marker-end="url(#dia-run)"/>
<path d="M410 284 H450" class="line read"/>
<rect x="150" y="330" width="260" height="52" rx="4" class="accent fill"/>
<text x="163" y="352" class="b" text-anchor="start">Storage saves</text>
<text x="163" y="370" class="s" text-anchor="start">the only step that writes</text>
<path d="M450 68 V284" class="line read"/>
<text x="462" y="172" class="s" text-anchor="start">refused,</text>
<text x="462" y="190" class="s" text-anchor="start">nothing written</text>
<path d="M150 284 H112" class="line" marker-end="url(#dia-run)"/>
<text x="104" y="280" class="s" text-anchor="end">a dry run</text>
<text x="104" y="298" class="s" text-anchor="end">stops here</text>
</svg>
<figcaption>Whichever way an operation is called, the same steps run in the same order.</figcaption>
</figure>

## Operations

A resource sits beside the forms a module already has. Each form is one operation, and the forms keep working at their own routes. Two shapes cover most of core.

**A collection** holds many things, each with an id, such as placed blocks. Its operations are the standard ones: create, update and delete, and a read of the current values.

| Core's form today | Operation | Tool API tool | HTTP ([TBD](#http)) |
|---|---|---|---|
| `/admin/structure/block/add/{plugin_id}/{theme}` | create | `surface:block.placement:create` | `POST /surface-api/block.placement` |
| `/admin/structure/block/manage/{block}` | update | `surface:block.placement:update` | `PATCH /surface-api/block.placement/{id}` |
| `/admin/structure/block/manage/{block}/delete` | delete | `surface:block.placement:delete` | `DELETE /surface-api/block.placement/{id}` |
| | read | `surface:block.placement:read` | `GET /surface-api/block.placement/{id}` |

**A singleton** is one thing with no id, such as a config object. It has a read and one update, named `configure`.

| Core's form today | Operation | Tool API tool | HTTP ([TBD](#http)) |
|---|---|---|---|
| `/admin/config/system/site-information` | configure | `surface:system.site:configure` | `PATCH /surface-api/system.site` |
| | read | `surface:system.site:read` | `GET /surface-api/system.site` |

### The schema of an operation {#schema}

Every operation says what it accepts before it is called, as a [Portable Schema](portable-schema.md) document. For a placed block:

| To find out | Tool API | HTTP ([TBD](#http)) |
|---|---|---|
| What create accepts | The input schema of `surface:block.placement:create` | `GET /surface-api/block.placement/schema` |
| What update accepts for one block | The input schema of `surface:block.placement:update` | `GET /surface-api/block.placement/{id}/schema` |
| What create accepts given some answers, such as the settings once a plugin is chosen | `surface:block.placement:create:schema` | `POST /surface-api/block.placement/schema`, with the answers so far |
| What is stored now | `surface:block.placement:read` | `GET /surface-api/block.placement/{id}`, with the schema beside the values |

Asking with answers writes nothing. The OpenAPI document holds the schema of every operation at once. A form and the Drush command read the same structure, so what they ask and accept does not differ.

### From the command line

Any operation also runs from the command line. The proof of concept adds one Drush command that runs an operation as an account, through the same checks. Without `--values` it only says whether the account may run the operation and which keys it takes:

```bash
drush surface:run system.site configure --uid=1 --values='{"slogan":"Built with Drupal"}' --dry-run
```

Operations are declared on the resource's class with attributes, as plugins and hooks are. As an example, this is the start of the proof of concept's resource for placed blocks, which core does not have: the resource and its create operation ([Example 2](../adopting/place-block.md) shows the rest):

```php
--8<-- "modules/surface_examples_block/src/Resource/BlockPlacementResource.php:35:48"
```

And a singleton's, core's site information settings, as [`surface_examples_site`](https://git.drupalcode.org/project/surface/-/tree/ffb1b077/modules/surface_examples_site) declares them ([its keys](structures.md#declared-in-code)):

```php
--8<-- "modules/surface_examples_site/src/Resource/SiteInformationResource.php:47:56"
```

The read is derived from the update.

### Where an operation's keys come from {#keys}

- **Declared by the module that owns the config.** Each key is declared in Portable Schema with its title, description, default and checks ([Structures](structures.md#declared-in-code)). Core's common settings forms would be converted ahead of time. A declared key is checked against the config schema at its path, so it can only narrow what config schema allows.
- **Read where the owner has not converted.** A resource over another module's config names the keys it takes, and each key's type, label and constraints are read from that module's config schema. Declaring them would copy rules the resource does not own. This is the bridge until the owner converts, and config schema is not changed.

## HTTP and OpenAPI {#http}

Every operation is also an HTTP endpoint: the path names the resource and the method names the operation. One OpenAPI 3.1 document, at `/surface-api/openapi.json` in the proof of concept, describes every endpoint with the schema of what each operation accepts.

!!! question "TBD"
    HTTP and OpenAPI are assumed throughout this site. Where they live, in core or in a module, and how they relate to JSON:API and REST, is [open](../open/later.md).

## Access

An operation names a permission that already exists, usually the one the form's route asks today. None are created. Beyond the permission, an access class may answer per key: open, locked (shown but fixed), or left out, as field access does per field. A resource over another module's things asks that module's access each time, so node grants and workflow modules still apply.

## Validation

A write through an operation validates the whole config object, the new values over the stored ones, against its config schema before anything is saved. Only the new way in is strict: `Config::save()`, a config action and a hand-written form behave as they do today.

## Dry runs {#dry-run}

Any operation that writes can be run without writing. A dry run asks the permission, checks the input, and prepares the write as storage would, with storage's own checks, then stops. It answers whether the call would be accepted, which stored values would change, and what would be refused and why. An agent can check a call before making it, and a person can see what one would do.

| Way in | How |
|---|---|
| Tool API tool | `dry_run` as an input |
| HTTP ([TBD](#http)) | `?dryRun=true` on the same request |
| Drush | `--dry-run` |

Checking is not previewing. A dry run says what would be stored, not how a page would look, which belongs to what renders it. Keeping several writes together to look at before they are applied is staging, which [stays in the proof of concept](../path/stays-in-poc.md#staging) for now.

## Storage

Storage stays where it is: a config object, a config entity saved through its own `save()`, a plugin's configuration, a content entity. Adopting needs no update path and leaves a config export as it was.

## Forms

Generated forms are optional. A hand-written form can keep running the operation, and a module replaces it with a generated one at its own pace, or never. Automatic form generation will scale from small simple forms to complex, dynamic use cases, and form alters stay available for cosmetic changes. Because a form is drawn from the [Portable Schema](portable-schema.md) document, a headless client or a React app can draw the same form.

## Widgets

Field widgets are not changed. A generated form chooses its own elements from each key's schema. Whether the two grow toward one shared contract is a [question for another day](../open/later.md).

---

Operations are part of the [foundation](../path/index.md#foundation) of the path into core, and [generated forms](../path/index.md#generated-forms) come last for each kind of data.
