---
human_reviewed: 2026-11-30
---

# Example 2: Placing a block

A placed block becomes one resource, `block.placement`, with create, update and delete operations. Its `settings` key holds whatever the chosen block plugin takes. A plugin that declares its structure is placed through that structure (rung 2). A plugin with only config schema has its structure read from that schema and is placed the same way, with no change to the plugin (rung 0).

## Today

A placed block is the config entity `block.block.<id>`, and each plugin describes its own settings. Core's branding block describes its three settings, whether to show the logo, the site name and the slogan, in three places: the `block.settings.system_branding_block` config schema gives types and labels, `defaultConfiguration()` gives defaults, and `blockForm()` gives other labels and descriptions. Only the block form uses them. Core has no Tool API tool that places a block and checks its settings.

## The resource, added once

The module that owns block placement adds the resource; in core that is the block module. It names the block config entity as its storage, the machine name as its identity, and its operations: create, update and delete, with a read added beside them. Update and delete take only the machine name. The storage loads the block by it, refuses a name that names no block, and holds the theme to the one the block is in. Each asks "administer blocks", the permission core's block layout asks today:

```php
--8<-- "modules/surface_examples_block/src/Resource/BlockPlacementResource.php:35:83"
```

Its input is every key a placed block has: label, machine name, whether the label shows, the plugin, the plugin's settings, theme, region, weight, status and visibility conditions. The `settings` key depends on the chosen plugin:

```php
--8<-- "modules/surface_examples_block/src/Resource/BlockPlacementResource.php:92:156"
```

`plugin` gets its choices from the `settings` variants: the block plugins the layout offers, each under its admin label.

The regions offered depend on the theme chosen:

```php
--8<-- "modules/surface_examples_block/src/Resource/BlockPlacementResource.php:161:164"
```

`x-surface-variants` names the class that gives each plugin's structure. A plugin that declares a structure gets it. Any other plugin gets the structure read from its config schema, `block.settings.<plugin id>`, with the plugin's defaults laid over it:

```php
--8<-- "modules/surface_examples_block/src/Variants/BlockPluginStructures.php:115:126"
```

No block plugin changes for this.

## A block with only config schema

Core's branding block is not touched. The resource's served schema shows what is read:

```json
--8<-- "tests/fixtures/block-placement/block.placement.create.full.json:2262:2288"
```

The types and labels come from config schema, the defaults from `defaultConfiguration()`. The labels and descriptions in `blockForm()` are not read, because they live in PHP that nothing else can read. That is enough to place the block and check its settings.

An example of what the list of block plugins might look like. `surface_component`, explained [below](#component-block), declares its structure; each of the others is read from config schema, and names the schema it came from:

```json
--8<-- "tests/fixtures/block-placement/block.placement.create.full.json:185:207"
```

## A block that declares its structure {#component-block}

As an example, take a block that lets a site builder place a component. They choose one of the site's [single-directory components](https://www.drupal.org/docs/develop/theming-drupal/using-single-directory-components), such as a card or a banner, and fill in its props and slots. The proof of concept has such a block, `surface_component`, in its example module [`surface_examples_component_block`](https://git.drupalcode.org/project/surface/-/tree/ffb1b077/modules/surface_examples_component_block).

Each component has its own props and slots, and which components exist depends on the site. Config schema written with the block cannot list them, so it leaves both unchecked:

```yaml
--8<-- "modules/surface_examples_component_block/config/schema/surface_examples_component_block.schema.yml"
```

So the plugin declares a structure in which the props and slots depend on the component chosen:

```php
--8<-- "modules/surface_examples_component_block/src/Structure/ComponentBlockStructure.php:34:51"
```

and names it on the plugin class:

```php
--8<-- "modules/surface_examples_component_block/src/Plugin/Block/ComponentBlock.php:26:31"
```

A plugin class can also be its own structure: `#[UsesStructure]` with no argument, and `defineInputs()` on the plugin class itself. The proof of concept's example field formatter is written that way. A separate structure class, as here, is for a structure used in more than one place, where another plugin or a resource names the same class.

The placement resource places it with no code added for it.

## Swapping in the generated form {#generated-form}

Core's add-block route can point at the create operation's form. The plugin and theme in its path fix those keys, and the region and weight in its query start them, as core's form does today. `_surface_form` names the resource and the operation, the way `_entity_form` names an entity type and a form:

```diff
 block.admin_add:
   path: '/admin/structure/block/add/{plugin_id}/{theme}'
   defaults:
-    _controller: '\Drupal\block\Controller\BlockAddController::blockAddConfigureForm'
+    _surface_form: 'block.placement:create'
+    _surface_fixed: { plugin: '{plugin_id}', theme: '{theme}' }
+    _surface_query: { region: region, weight: weight }
     theme: null
     _title: 'Configure block'
   requirements:
     _permission: 'administer blocks'
+    plugin_id: '[^/]+'
+    theme: '[^/]+'
```

The two requirements bound the path values a route may put into the form. The proof of concept tests this swap on core's own route.

!!! question "TBD"
    Core's edit and delete routes name the block `{block}`, and the operations take `$id`. A route cannot yet map a path variable onto an operation parameter of another name, so those two routes are not swapped. The edit route's `_entity_access` check would also need the route to load the block itself. The key names are the proof of concept's; core's are open.

## What it gets

Every way in runs the same operation and the same checks. A region of another theme sent for a block in Stark is refused at `/region`: "The stark theme has no region named pre_content." Before it writes, the storage checks the whole block against core's `block.block.*` config schema, so what is stored is what core's block form would store.

Core's block form, its routes, every block plugin and their config schema stay as they are.
