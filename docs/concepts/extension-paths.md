# Extension paths

<div class="notice exploratory" role="note" markdown="span">
**Not decided**
Every path on this page is exploratory. Most of them run in the proof of concept, and none is settled: the names, the attributes and the places a module writes them are expected to change.
</div>

A module extends data in two directions. It describes what it adds itself, such as a new plugin's settings. And it adds to what another module owns, such as a setting on a content type. Each section below starts from a pattern modules use today, taken from core or a contributed module, and then shows the Surface API concept that supports it.

## Two readers

Each path has to work for two people:

- **A Drupal developer**, who knows hooks, plugins, attributes such as `#[Hook]` and `#[Block]`, third-party settings and config schema. They should be able to guess where the code goes and what it is called.
- **A developer who does not know Drupal**, who reads the served schema or the OpenAPI document. They know JSON Schema and typed API descriptions. They should be able to read what a path produced without learning how Drupal produced it.

Where the two pull apart, the path should change until neither has to learn the other's vocabulary. Each section below says what a Drupal developer already recognizes, what the other reader sees, and what is open.

## The paths

| A module wants to | Pattern today | Concept |
|---|---|---|
| Let one key choose a plugin, with that plugin's settings | Core: config schema's `[%parent.type]` and a hand-written form, for the formatter on a view display and a placed block | [Variants](#plugin-settings) |
| Describe its own plugin's settings | Core: a schema file, `defaultSettings()` and `settingsForm()`, for the trimmed text formatter | [A structure on the plugin](#own-plugin) |
| Add settings to something it does not own | Core: Menu UI's form alter, entity builder and third-party settings on a content type | [An alter that adds keys](#add-keys) |
| Tighten a rule, add a choice or answer access on something it does not own | Core: Menu UI's `addConstraint()` on a node, Content Moderation's `hook_entity_access()` | [An alter that narrows](#narrow) |
| Add an action to something it does not own | Core: a route and a confirmation form, for flushing an image style | [A trigger](#work) |
| Describe what a field holds | Contrib: the Address module's `propertyDefinitions()` | [Item values on the field type](#field-values) |
| Change how one form looks | `hook_form_alter()` | [It stays a form alter](#form-alter) |

## A key chooses a plugin, and its settings come with it {#plugin-settings}

One key holds a plugin id. A second key holds that plugin's settings, and which keys it takes depends on the first.

**The pattern today.** On a content type's "Manage display" page, each field has a format, and the format chosen decides the settings beside it. Block layout does the same: the block chosen decides the settings form. Core ties the two keys together in config schema with a dynamic type. This is the formatter on a view display, from [`core.entity.schema.yml`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/config/schema/core.entity.schema.yml):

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

`[%parent.type]` is filled in from a stored value. Before a value is stored, nothing lists the formatters or says which settings each one takes. Field UI's form does that by hand: it builds the list from the formatter plugin manager and swaps in the chosen formatter's settings form. A caller that is not that form has nothing to read.

**The concept: variants.** The module that owns the data declares both keys, and says that the second varies by the first and which class lists the variants. A caller can then read every choice, with its settings, before a value exists.

**The formatter, as a sketch.** The proof of concept has not declared a view display this way, so this is not built. It shows the two keys of one field's display. `FormatterPluginStructures` does not exist. It would list the site's formatters, each with the structure of its settings:

```php
$inputs->add('type', Schema::string()
  ->title(t('Format'))
  ->required());

$inputs->add('settings', Schema::object()
  ->title(t('Settings'))
  ->annotation('x-surface-variants', ['by' => 'type', 'from' => FormatterPluginStructures::class]));
```

**The built case: a placed block.** The placed block resource declares the same two keys. It is an example module's stand-in for what core's block module would declare ([Example 2](../adopting/place-block.md)):

```php
--8<-- "modules/surface_examples_block/src/Resource/BlockPlacementResource.php:119:127"
```

`BlockPluginStructures` lists every block plugin the block layout offers, each with the structure of its settings. The served document has one condition for each plugin. This is the one for core's branding block:

```json
--8<-- "tests/fixtures/block-placement/block.placement.create.full.json:420:440"
```

| | |
|---|---|
| **A Drupal developer recognizes** | A plugin id beside its settings, and config schema's `[%parent.type]` |
| **The other reader sees** | `if` and `then` on `plugin`: plain JSON Schema, with every choice written out |

!!! question "TBD"
    - `x-surface-variants` with `by` and `from` is the proof of concept's own spelling. Whether the key could name a plugin manager directly, as the `PluginExists` constraint already does, is open.
    - OpenAPI readers know this shape as `oneOf` with a `discriminator`. Whether to serve that as well as `if` and `then` is open.
    - A formatter fits only some field types. How a variants list narrows by another value, such as the field's type, is not shown here.

## A plugin describes its own settings {#own-plugin}

A module that adds a plugin describes that plugin's settings. A key with variants, such as the one above, then offers the plugin with those settings.

**The pattern today.** Core's trimmed text formatter has one setting, the trim length, and states it in three places. Its type and label are in [`text.schema.yml`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/modules/text/config/schema/text.schema.yml):

```yaml
field.formatter.settings.text_trimmed:
  type: mapping
  label: 'Trimmed text display format settings'
  mapping:
    trim_length:
      type: integer
      label: 'Trim length'
```

Its default, title, description and minimum are in two methods of [`TextTrimmedFormatter`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/modules/text/src/Plugin/Field/FieldFormatter/TextTrimmedFormatter.php):

```php
  public static function defaultSettings() {
    return [
      'trim_length' => '600',
    ] + parent::defaultSettings();
  }

  public function settingsForm(array $form, FormStateInterface $form_state) {
    $element['trim_length'] = [
      '#title' => $this->t('Trimmed limit'),
      '#type' => 'number',
      '#field_suffix' => $this->t('characters'),
      '#default_value' => $this->getSetting('trim_length'),
      '#description' => $this->t('If the summary is not set, the trimmed %label field will end at the last full sentence before this character limit.', ['%label' => $this->fieldDefinition->getLabel()]),
      '#min' => 1,
      '#required' => TRUE,
    ];
    return $element;
  }
```

The minimum is only in the form, so only the form applies it.

**The concept: a structure on the plugin.** The plugin declares each setting once, with its type, title, description, default and rules, and an attribute on the plugin class says where.

**The trimmed formatter, as a sketch.** No core plugin declares a structure in the proof of concept, so this is not built. It shows core's formatter with its one setting declared once. `TypedFormatterBase` is the proof of concept's base class for formatters:

```php
#[FieldFormatter(
  id: 'text_trimmed',
  label: new TranslatableMarkup('Trimmed'),
  field_types: [
    'text',
    'text_long',
    'text_with_summary',
  ],
)]
#[UsesStructure]
class TextTrimmedFormatter extends TypedFormatterBase implements StructureInterface {

  public static function defineInputs(BlueprintInterface $inputs): void {
    $inputs->add('trim_length', Schema::integer()
      ->title(t('Trimmed limit'))
      ->description(t('The trimmed text ends at the last full sentence before this character limit.'))
      ->minimum(1)
      ->default(600)
      ->required());
  }

  // defaultSettings() and settingsForm() are no longer written. The base
  // class answers both from the structure. The methods that render the text
  // are left out.

}
```

A caller would then read the setting with everything the form holds today:

```json
"trim_length": {
  "title": "Trimmed limit",
  "description": "The trimmed text ends at the last full sentence before this character limit.",
  "type": "integer",
  "minimum": 1,
  "default": 600
}
```

Core's description names the field it is on. The sketch's does not, because a declared description is the same for every field.

**The built case: the Address field type.** The contributed Address module's field type has three settings for each field: the available countries, a language override and the field overrides. The proof of concept cannot change the Address module, so an example module's subclass of its field type carries the declaration ([Example 3](../adopting/fields-and-tools.md#the-address-settings) has the whole of it):

```php
--8<-- "modules/surface_examples_address/src/Plugin/Field/FieldType/SurfaceAddressItem.php:67:69"
```

The keys are declared in a static `defineInputs()` on the same class. A plugin can name a separate structure class instead, as the proof of concept's example block does with `#[UsesStructure(ExampleBlockStructure::class)]`.

| | |
|---|---|
| **A Drupal developer recognizes** | An attribute on a plugin class, and a static method beside `defaultSettings()` |
| **The other reader sees** | One named definition for each plugin, under `$defs` |

!!! question "TBD"
    - Whether the declaration belongs on the plugin class, in a class of its own, or both, as now.
    - A field type has two sets of settings, one for the field and one for its storage. `#[UsesStructure]` names one set. How a plugin names a second is not built.
    - Whether keys could be declared as attributes on properties instead of calls in a method.

## Another module adds settings to something it does not own {#add-keys}

A module stores its own settings on another module's config, and wants them offered and checked wherever that config is edited.

**The pattern today.** Core's Menu UI module keeps two settings on every content type: the menus its content may be placed in, and the default parent link. Contributed modules whose source keeps settings on another module's config entity the same way include Field Group, Scheduler, Maxlength, Field Permissions and Conditional Fields.

Menu UI alters the content type form, copies the submitted values onto the content type in an entity builder, and describes them in its own config schema. From [`MenuUiHooks.php`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/modules/menu_ui/src/Hook/MenuUiHooks.php) and [`menu_ui.schema.yml`](https://git.drupalcode.org/project/drupal/-/blob/11.x/core/modules/menu_ui/config/schema/menu_ui.schema.yml):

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

**The concept: an alter that adds keys.** A class names the resource it adds to, and declares its keys there once. An example module, [`surface_examples_menu_ui`](https://git.drupalcode.org/project/surface/-/tree/e1ee846d/modules/surface_examples_menu_ui), stands in for what Menu UI would declare itself. Core has no resource for content types, so its alter names the one a second example module supplies, `NodeTypeResource`. It adds the two keys with core's titles, descriptions and defaults, and holds the parent link to the menus chosen:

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
      "type": "array",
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
      "type": "string",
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
      "params": {"value": "footer:", "allowed": ["main:"]}
    }
  ]
}
```

Sending `null` for either key is refused as well, because each always holds a value. Core never stores `null` there.

**What the example does not do.**

- The served schema states `parent` as any string. Its list depends on the menus sent and on the site's menu links, so it is checked when a value is sent.
- The message is the one any list gives. Core's form says "The selected menu link is not under one of the selected menus."
- When a menu is deleted, core removes it from every content type's settings in a hook. That stays core's hook.

An alter for a made-up contributed module, storing its keys under its own name, is on [What contrib sees](../adopting/contrib.md#alter).

| | |
|---|---|
| **A Drupal developer recognizes** | Third-party settings, and a class found by its attribute, as a `#[Hook]` class is |
| **The other reader sees** | An object keyed by the module that owns the settings, with each menu listed by id and label, described like any other key |

!!! question "TBD"
    - `mountOf:` is new and not settled. Whether one module may declare keys stored under another module's name, and under which rules, is open.
    - A key an alter adds takes `null` only where its type says so. The rule is new and not settled.
    - `third_party_settings.<module>` is how the keys are stored. Whether a caller should send and read them at that path, or at a shorter one, is open.
    - Simple config has no third-party settings. Where another module's keys go there is part of [the path into core](../path/index.md).
    - A content entity has nowhere to store such a key. As built, the proof of concept refuses, in create and update, an alter that adds one there.
    - Some modules keep their keys beside the owner's own, not under third-party settings. `#[Alters(..., mounted: FALSE)]` is a first path for them, new and not settled. It is refused at the root of a config entity and for a key the owner's shipped config schema already describes.

## Another module narrows a rule, adds a choice or answers access {#narrow}

A module restricts what another module's data may hold, adds one more value to a list, or decides who may change it.

**The pattern today.** Menu UI adds a check to nodes it does not own, in `hook_entity_type_build()`:

```php
    if (isset($entity_types['node'])) {
      $entity_types['node']->addConstraint('MenuSettings', []);
    }
```

Content Moderation decides who may update moderated content, in `hook_entity_access()`. Both work because content entities have validation and access that every write runs. For config, a check a module adds in `hook_form_alter()` runs only in that form.

**The concept: an alter that narrows.** The same alter class does all three, and each has a limit:

| An alter may | With | The limit |
|---|---|---|
| Tighten a rule on the owner's key | `narrow()`, or a `#[RefinesInput]` method | It may not loosen. A declared rule that widens what the owner allows is refused when the resource is built, and a method's wider answer is refused when it answers. There is one exception, below |
| Add a value to the owner's list | `extendChoices()` | The alter answers for its own value only. It cannot remove the owner's |
| Answer access | The access interface an owner's access class implements | It is asked after the owner. The stricter answer stands |

The exception: an alter may rule out a key its owner requires, but only while a key the alter itself added holds a value. While the alter's keys hold nothing, every rule the owner declared stands.

The built examples are the proof of concept's own. On [Structures](structures.md#another-module), an example module limits an event's capacity to 100 unless a license is set. No alter of a real core or contributed rule is built yet.

Contributed modules make the same three moves today. Read from their source, and not run through the proof of concept: Group, Domain Access, Workbench Access and Field Permissions answer access, and Entity Reference Revisions adds its field type to the ones two core widgets accept.

| | |
|---|---|
| **A Drupal developer recognizes** | `addConstraint()` in an alter hook, and `hook_entity_access()` |
| **The other reader sees** | The narrowed rule in the schema. It follows the rule of JSON Schema's `allOf`: every added schema must also pass, so a value can only become more restricted |

!!! question "TBD"
    - Whether an alter may change a rule the owner declared, or only add to it.
    - The exception is new and not settled. Some contributed modules loosen a rule in a form today in other ways, and they have no path here.

## Another module adds an action {#work}

A module adds work that is not a save to something another module owns.

**The pattern today.** Core's image module flushes an image style's generated images. A module for a CDN could add its own action beside it: purge the style from the CDN.

The flush is a route with a confirmation form, `ImageStyleFlushForm`, that calls `ImageStyle::flush()`. A module that adds an action adds a route and a form of its own.

**The concept: a trigger.** A trigger is a named action that names the resource it acts on. Triggers are a prototype, and so far only test modules declare one. This is the flush, in a test module where an example resource stands in for core's image styles:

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

**The pattern today and the concept.** An address field can hide properties, require them and limit the countries. [Example 3](../adopting/fields-and-tools.md#values) shows the Address module's Typed Data definition today and the declaration in the proof of concept.

A module can also describe a field type it does not own, in a class marked `#[FieldItemStructure(type: 'telephone')]`, an attribute of the content entity example module. A test module does so for core's telephone field. One field type takes one description: the two together are refused.

| | |
|---|---|
| **A Drupal developer recognizes** | A static method on the field type class, beside `propertyDefinitions()` |
| **The other reader sees** | One definition for each field, with only the keys that field takes |

!!! question "TBD"
    Two places can describe one field type. Whether both are needed is open.

## A form alter {#form-alter}

`hook_form_alter()` keeps working on every hand-written form. On a generated form it still changes how the form looks: markup, a message, a redirect. A setting or a check added there reaches only that form, so it belongs in [an alter that adds keys](#add-keys). [What contrib sees](../adopting/contrib.md) covers when a form alter has to move.

## Reading config schema is an interim step {#interim}

Where a module has declared nothing, the proof of concept reads core's config schema. A plugin with no structure is offered with the settings its schema file lists, and a config entity type with no resource gets one derived from its schema. This keeps what is not converted yet reachable. It is not one of the paths: a module writes nothing new, and what config schema does not hold, such as defaults, descriptions and most rules, is not served.

## Not written up yet

- A variant one module adds to another module's key by hand, with `#[Variant]`.
- An alter that rewords or places an owner's key, and one that stores a key differently from how it is asked for.
- A widget plugin that draws a key.
- A list of choices that comes from the site, such as a theme's regions.
- A constraint plugin a key names as its check.
- The base classes for blocks, formatters, conditions and actions that read a declared structure.
