# Extension paths

<div class="notice exploratory" role="note" markdown="span">
**Not decided**
Every path on this page is exploratory. Most of them run in the proof of concept, and none is settled: the names, the attributes and the places a module writes them are expected to change.
</div>

A module extends data in two directions. It describes what it adds itself, such as a new plugin's settings. And it adds to what another module owns, such as a setting on a content type. Drupal has a way to do each today: plugins, alter hooks, third-party settings and config schema's dynamic types. The proof of concept has a path for each as well.

## Two readers

Each path has to work for two people:

- **A Drupal developer**, who knows hooks, plugins, attributes such as `#[Hook]` and `#[Block]`, third-party settings and config schema. They should be able to guess where the code goes and what it is called.
- **A developer who does not know Drupal**, who reads the served schema or the OpenAPI document. They know JSON Schema and typed API descriptions. They should be able to read what a path produced without learning how Drupal produced it.

Where the two pull apart, the path should change until neither has to learn the other's vocabulary. Each section below says what a Drupal developer already recognizes, what the other reader sees, and what is open.

## The paths

| A module wants to | Path | Real case shown |
|---|---|---|
| Let one key choose a plugin, with that plugin's settings | [Variants from the site](#plugin-settings) | Core: the formatter on a view display, and a placed block |
| Describe its own plugin's settings | [Config schema alone, or a structure on the plugin](#own-plugin) | Core: the trimmed text formatter. Contrib: the address field type |
| Add settings to something it does not own | [An alter that adds keys](#add-keys) | Core: Menu UI's settings on a content type |
| Tighten a rule, add a choice or answer access on something it does not own | [An alter that narrows](#narrow) | Core: Menu UI's check on a node, Content Moderation's access |
| Add an action to something it does not own | [A trigger beside the resource](#work) | Core: flushing an image style |
| Describe what a field holds | [Item values on the field type](#field-values) | Contrib: the address field type |
| Cover every thing of a kind the site has | [A deriver](#derive) | Core: every config entity type |
| Change how one form looks | [A form alter](#form-alter) | Core's own hook |

## A key chooses a plugin, and its settings come with it {#plugin-settings}

One key holds a plugin id. A second key holds that plugin's settings, and which keys it takes depends on the first.

**The real case.** On a content type's "Manage display" page, each field has a format, and the format chosen decides the settings beside it. Block layout does the same: the block chosen decides the settings form.

**In core today.** Config schema states it with a dynamic type. This is the formatter on a view display, from [`core.entity.schema.yml`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/config/schema/core.entity.schema.yml):

```yaml
field_formatter:
  type: mapping
  label: 'Field formatter'
  mapping:
    type:
      type: string
      label: 'Format type machine name'
      constraints:
        PluginExists:
          manager: plugin.manager.field.formatter
          interface: 'Drupal\Core\Field\FormatterInterface'
    label:
      type: string
      label: 'Label setting machine name'
    settings:
      type: field.formatter.settings.[%parent.type]
      label: 'Settings'
```

`[%parent.type]` is filled in from a stored value. The schema does not list the formatters or tie each one to its settings, so a reader that describes the choice before a value exists has to resolve the type once for each plugin.

**Read from that schema, with no code for formatters.** An example module in the proof of concept derives a resource for each config entity type from its config schema ([below](#derive)). A view display's is read only. For a basic page's default view display, it serves `type` as the list of formatters the site has, each with its label. Three of 34 are shown, and the proof of concept's form hints are left out:

```json
"type": {
  "title": "Format type machine name",
  "type": ["string", "null"],
  "oneOf": [
    {"const": "text_default", "title": "Default"},
    {"const": "text_trimmed", "title": "Trimmed"},
    {"const": "image", "title": "Image"}
  ],
  "portable-check": {
    "drupal:PluginExists": {}
  }
}
```

The list comes from the `PluginExists` constraint. The settings of all 34 are not in that document. It carries a link, and a caller that has chosen a formatter asks for that one. Asked for `text_trimmed`, the document gains one condition and one definition:

```json
"allOf": [
  {
    "if": {
      "properties": {"type": {"const": "text_trimmed"}},
      "required": ["type"]
    },
    "then": {
      "properties": {
        "settings": {
          "title": "Settings",
          "$ref": "#/$defs/config_schema:field.formatter.settings.text_trimmed"
        }
      }
    }
  }
]
```

```json
"config_schema:field.formatter.settings.text_trimmed": {
  "title": "config_schema:field.formatter.settings.text_trimmed",
  "type": "object",
  "properties": {
    "trim_length": {
      "title": "Trim length",
      "type": ["integer", "null"]
    }
  },
  "additionalProperties": false
}
```

**Declared in code.** A module that owns the config can declare the two keys itself. The placed block resource, an example module's stand-in for core's block module ([Example 2](../adopting/place-block.md)), does. The second key names the first, and a class that lists the plugins the site has:

```php
--8<-- "modules/surface_examples_block/src/Resource/BlockPlacementResource.php:119:127"
```

`BlockPluginStructures` lists every block plugin the block layout offers, each with its settings. A plugin that declares a structure supplies it. Any other plugin's settings are read from its config schema, `block.settings.<plugin id>`, so no block plugin has to change. The served document has one condition for each plugin. This is the one for core's branding block:

```json
--8<-- "tests/fixtures/block-placement/block.placement.create.full.json:420:440"
```

| | |
|---|---|
| **A Drupal developer recognizes** | A plugin id beside its settings, and config schema's `[%parent.type]` |
| **The other reader sees** | `if` and `then` on `plugin`: plain JSON Schema, with every choice written out |

!!! question "TBD"
    - The view display is read only. Its config schema is not marked fully validatable, so the example derives no create or update for it.
    - The formatter list is not narrowed to the formatters that fit each field's type.
    - The view display's fields are served as a list, without the field names config stores them under.
    - `x-surface-variants` with `by` and `from` is the proof of concept's own spelling. Whether the key could name a plugin manager directly, as the `PluginExists` constraint already does, is open.
    - OpenAPI readers know this shape as `oneOf` with a `discriminator`. Whether to serve that as well as `if` and `then` is open.

## A plugin describes its own settings {#own-plugin}

A module that adds a plugin describes that plugin's settings once. A key that lists plugins of that type, such as the two above, then offers it with those settings.

### With config schema alone

**The real case.** Core's trimmed text formatter has one setting, the trim length. The text module describes it in [`text.schema.yml`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/modules/text/config/schema/text.schema.yml), the way a module describes a formatter's settings today:

```yaml
field.formatter.settings.text_trimmed:
  type: mapping
  label: 'Trimmed text display format settings'
  mapping:
    trim_length:
      type: integer
      label: 'Trim length'
```

That is all the view display above reads. The module writes nothing new, and its formatter is one of the 34. No core plugin in the proof of concept declares more than this.

What config schema does not hold is not served for this formatter: the default, which is in `defaultSettings()`, and the description and the minimum, which are in its settings form.

### With a structure on the plugin

**The real case.** The contributed Address module's field type has three settings for each field: the available countries, a language override and the field overrides. Its config schema cannot say which countries or which override values are allowed ([Example 3](../adopting/fields-and-tools.md#compared) compares the two).

**In the proof of concept.** The plugin class names itself as its own structure. The proof of concept cannot change the Address module, so an example module's subclass of its field type carries the declaration ([Example 3](../adopting/fields-and-tools.md#the-address-settings) has the whole of it):

```php
--8<-- "modules/surface_examples_address/src/Plugin/Field/FieldType/SurfaceAddressItem.php:67:69"
```

The keys are declared in a static `defineInputs()` on the same class. A plugin can name a separate structure class instead, as the proof of concept's example block does with `#[UsesStructure(ExampleBlockStructure::class)]`.

| | |
|---|---|
| **A Drupal developer recognizes** | A config schema file. Then an attribute on a plugin class, and a static method beside `defaultSettings()` |
| **The other reader sees** | One named definition for each plugin, under `$defs`, whichever way it was written |

!!! question "TBD"
    - Whether the declaration belongs on the plugin class, in a class of its own, or both, as now.
    - A field type has two sets of settings, one for the field and one for its storage. `#[UsesStructure]` names one set. How a plugin names a second is not built.
    - Whether keys could be declared as attributes on properties instead of calls in a method.
    - How much of what config schema lacks could be added to config schema itself, so that fewer plugins need a structure ([groundwork](../path/groundwork.md)).

## Another module adds settings to something it does not own {#add-keys}

A module stores its own settings on another module's config, and wants them offered and checked wherever that config is edited.

**The real case.** Core's Menu UI module keeps two settings on every content type: the menus its content may be placed in, and the default parent link. Contributed modules whose source keeps settings on another module's config entity the same way include Field Group, Scheduler, Maxlength, Field Permissions and Conditional Fields.

**In core today.** Menu UI alters the content type form, copies the submitted values onto the content type in an entity builder, and describes them in its own config schema. From [`MenuUiHooks.php`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/modules/menu_ui/src/Hook/MenuUiHooks.php) and [`menu_ui.schema.yml`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/modules/menu_ui/config/schema/menu_ui.schema.yml):

```php
  #[Hook('form_node_type_form_alter')]
  public function formNodeTypeFormAlter(&$form, FormStateInterface $form_state) : void {
    // The two form elements are left out.
    $form['#validate'][] = static::class . ':formNodeTypeFormValidate';
    $form['#entity_builders'][] = static::class . ':formNodeTypeFormBuilder';
  }

  public function formNodeTypeFormBuilder(string $entity_type, NodeTypeInterface $type, array &$form, FormStateInterface $form_state): void {
    $type->setThirdPartySetting('menu_ui', 'available_menus', array_values(array_filter($form_state->getValue('menu_options'))));
    $type->setThirdPartySetting('menu_ui', 'parent', $form_state->getValue('menu_parent'));
  }
```

```yaml
node.type.*.third_party.menu_ui:
  type: mapping
  label: 'Per-content type menu settings'
  mapping:
    available_menus:
      type: sequence
      label: 'Available menus'
      sequence:
        type: string
        label: 'Menu machine name'
    parent:
      type: string
      label: 'Parent'
```

The labels, the defaults and the check are in the form alter. Only that form offers the settings and runs the check.

**In the proof of concept.** An example module, [`surface_examples_menu_ui`](https://git.drupalcode.org/project/surface/-/tree/ad59b6d2/modules/surface_examples_menu_ui), stands in for what Menu UI would declare itself. Core has no resource for content types, so its alter names the one a second example module supplies, `NodeTypeResource`. It adds the two keys with core's titles, descriptions and defaults, and holds the parent link to the menus chosen:

```php
--8<-- "modules/surface_examples_menu_ui/src/Alter/MenuUiNodeTypeAlter.php:37:40"

  // The constructor is left out. It takes core's menu parent selector and
  // the entity type manager.

--8<-- "modules/surface_examples_menu_ui/src/Alter/MenuUiNodeTypeAlter.php:63:76"

--8<-- "modules/surface_examples_menu_ui/src/Alter/MenuUiNodeTypeAlter.php:88:99"

}
```

An alter's keys are stored under `third_party_settings.<module>`, where `<module>` is the module that declares the alter. `mountOf: 'menu_ui'` names Menu UI instead, because here a stand-in module declares Menu UI's keys. The values are stored where core keeps them, so core's content type form and the resource read and write the same config. An alter that Menu UI declared itself would not need the argument.

`parentInChosenMenus()` is a refiner: it takes the menus sent and returns the parent links allowed for them. It asks the same core service that fills the select list on core's form.

**What is served.** The schema for the article content type has the two keys at `third_party_settings.menu_ui`. Two of the site's menus are shown, and the proof of concept's form hints are left out:

```json
"menu_ui": {
  "title": "Menu settings",
  "type": ["object", "null"],
  "properties": {
    "available_menus": {
      "title": "Available menus",
      "description": "Content of this type can be placed in the selected menus.",
      "type": ["array", "null"],
      "items": {
        "title": "Menu machine name",
        "type": "string",
        "oneOf": [
          {"const": "footer", "title": "Footer"},
          {"const": "main", "title": "Main navigation"}
        ],
        "portable-check": {
          "drupal:SurfaceValidReference": {"entityTypeId": "menu"}
        }
      },
      "uniqueItems": true,
      "default": ["main"]
    },
    "parent": {
      "title": "Default parent link",
      "description": "Choose the menu link to be the default parent for a new link in the content authoring form.",
      "type": ["string", "null"],
      "default": "main:"
    }
  },
  "additionalProperties": false
}
```

**What is refused.** A parent link in a menu that is not chosen is refused through every way in. Over HTTP:

```http
PATCH /surface-api/node.type/article
Content-Type: application/merge-patch+json

{"third_party_settings": {"menu_ui": {"available_menus": ["main"], "parent": "footer:"}}}
```

The answer is a 422. Its `type`, `title` and two empty lists are left out:

```json
{
  "status": 422,
  "detail": "One value was refused; nothing was written.",
  "errors": [
    {
      "path": "/third_party_settings/menu_ui/parent",
      "code": "enum",
      "message": "The value you selected is not a valid choice. This applies when Menu settings: Available menus holds its current value. Choose <Main navigation>.",
      "params": {"value": "footer:", "allowed": ["main:", null]}
    }
  ]
}
```

**What the example does not do.**

- The served schema states `parent` as any string. Its list depends on the menus sent and on the site's menu links, so it is checked when a value is sent.
- The message is the one any list gives. Core's form says "The selected menu link is not under one of the selected menus."
- `null` is accepted and stored for both keys. Core never stores it there. That is the `null` in `allowed` above.
- When a menu is deleted, core removes it from every content type's settings in a hook. That stays core's hook.

An alter for a made-up contributed module, storing its keys under its own name, is on [What contrib sees](../adopting/contrib.md#alter).

| | |
|---|---|
| **A Drupal developer recognizes** | Third-party settings, and a class found by its attribute, as a `#[Hook]` class is |
| **The other reader sees** | An object keyed by the module that owns the settings, with each menu listed by id and label, described like any other key |

!!! question "TBD"
    - `mountOf:` is new and not settled. Whether one module may declare keys stored under another module's name, and under which rules, is open.
    - An alter's key cannot say it is never `null`. Whether it should be able to is open.
    - `third_party_settings.<module>` is how the keys are stored. Whether a caller should send and read them at that path, or at a shorter one, is open.
    - Simple config has no third-party settings. Where another module's keys go there is part of [the path into core](../path/index.md).
    - A content entity has nowhere to store such a key. As built, the proof of concept refuses, in create and update, an alter that adds one there.
    - Some modules add keys beside the owner's own by altering its config schema, not under third-party settings. No path for those is built.

## Another module narrows a rule, adds a choice or answers access {#narrow}

A module restricts what another module's data may hold, adds one more value to a list, or decides who may change it.

**The real cases, in core today.** Menu UI adds a check to nodes it does not own, in `hook_entity_type_build()`:

```php
    if (isset($entity_types['node'])) {
      $entity_types['node']->addConstraint('MenuSettings', []);
    }
```

Content Moderation decides who may update moderated content, in `hook_entity_access()`. Both work because content entities have validation and access that every write runs. For config, a check a module adds in `hook_form_alter()` runs only in that form.

**In the proof of concept.** An alter does all three, and each has a limit:

| An alter may | With | The limit |
|---|---|---|
| Tighten a rule on the owner's key | `narrow()`, or a `#[RefinesInput]` method | It may never loosen. A rule that widens what the owner allows is refused when the resource is first built |
| Add a value to the owner's list | `extendChoices()` | The alter answers for its own value only. It cannot remove the owner's |
| Answer access | The access interface an owner's access class implements | It is asked after the owner. The stricter answer stands |

The built examples are the proof of concept's own. On [Structures](structures.md#another-module), an example module limits an event's capacity to 100 unless a license is set. No alter of a real core or contributed rule is built yet.

Contributed modules make the same three moves today. Read from their source, and not run through the proof of concept: Group, Domain Access, Workbench Access and Field Permissions answer access, and Entity Reference Revisions adds its field type to the ones two core widgets accept.

| | |
|---|---|
| **A Drupal developer recognizes** | `addConstraint()` in an alter hook, and `hook_entity_access()` |
| **The other reader sees** | The narrowed rule in the schema. It follows the rule of JSON Schema's `allOf`: every added schema must also pass, so a value can only become more restricted |

!!! question "TBD"
    - Whether an alter may change a rule the owner declared, or only add to it.
    - Whether "tighten, never loosen" holds for every real case. Some contributed modules loosen a rule in a form today, and they have no path here.

## Another module adds an action {#work}

A module adds work that is not a save to something another module owns.

**The real case.** Core's image module flushes an image style's generated images. A module for a CDN could add its own action beside it: purge the style from the CDN.

**In core today.** The flush is a route with a confirmation form, `ImageStyleFlushForm`, that calls `ImageStyle::flush()`. A module that adds an action adds a route and a form of its own.

**In the proof of concept.** Triggers are a prototype, and so far only test modules declare one. A trigger names the resource it acts on. This is the flush, in a test module where an example resource stands in for core's image styles:

```php
--8<-- "tests/modules/surface_trigger_test/src/Trigger/ImageStyleFlush.php:25:31"

  // The constructor is left out.

--8<-- "tests/modules/surface_trigger_test/src/Trigger/ImageStyleFlush.php:46:51"

--8<-- "tests/modules/surface_trigger_test/src/Trigger/ImageStyleFlush.php:61:70"
```

A second test module stands in for the CDN module. Its trigger names the same resource, and nothing in the first module changes:

```php
--8<-- "tests/modules/surface_trigger_cdn_test/src/Trigger/ImageStylePurge.php:41:48"
```

A trigger cannot be altered. A module that wants other work on the same resource adds a trigger of its own.

| | |
|---|---|
| **A Drupal developer recognizes** | An attribute on the method that does the work, as `#[Hook]` is |
| **The other reader sees** | A named action on the resource, with its own input schema and permission. Over HTTP the flush is `POST /surface-api/image.style/thumb:flush` |

!!! question "TBD"
    - Whether a trigger with input is a class and one without is a method, as now, or one form covers both.
    - A confirmation step for a destructive trigger is not decided.

## A field type describes what it holds {#field-values}

A field type describes the values of one item for the field it is on, so the description can follow the field's settings.

**The real case.** An address field can hide properties, require them and limit the countries. [Example 3](../adopting/fields-and-tools.md#values) shows the Address module's Typed Data definition today and the declaration in the proof of concept.

A module can also describe a field type it does not own, in a class marked `#[FieldItemStructure(type: 'telephone')]`, an attribute of the content entity example module. A test module does so for core's telephone field. One field type takes one description: the two together are refused.

| | |
|---|---|
| **A Drupal developer recognizes** | A static method on the field type class, beside `propertyDefinitions()` |
| **The other reader sees** | One definition for each field, with only the keys that field takes |

!!! question "TBD"
    Two places can describe one field type. Whether both are needed is open.

## A module covers every thing of a kind {#derive}

A module makes one resource for each thing of a kind the site has, where writing a class for each would repeat the same lines.

**The real case.** Core has many config entity types, and contributed modules add more. An example module derives a resource for each from its config schema and its entity type definition:

```php
--8<-- "modules/surface_examples_config_entity/src/Resource/ConfigEntityResources.php:84:85"
```

`BASE` is `entity.config`, so a view display's resource is `entity.config:entity_view_display`. A resource a module declares for one type replaces the derived one: the placed block resource replaces `entity.config:block`.

| | |
|---|---|
| **A Drupal developer recognizes** | A plugin deriver |
| **The other reader sees** | One resource for each type, each with its own schema. Nothing shows that it was derived |

!!! question "TBD"
    Whether core attaches a resource to a config entity type as a handler, or derives it, is an [open question](../open/index.md#config-entities).

## A form alter {#form-alter}

`hook_form_alter()` keeps working on every hand-written form. On a generated form it still changes how the form looks: markup, a message, a redirect. A setting or a check added there reaches only that form, so it belongs in [an alter that adds keys](#add-keys). [What contrib sees](../adopting/contrib.md) covers when a form alter has to move.

## Not written up yet

- A variant one module adds to another module's key by hand, with `#[Variant]`.
- An alter that rewords or places an owner's key, and one that stores a key differently from how it is asked for.
- A widget plugin that draws a key.
- A list of choices that comes from the site, such as a theme's regions.
- A constraint plugin a key names as its check.
- The base classes for blocks, formatters, conditions and actions that read a declared structure.
