---
human_reviewed: 2026-11-30
---

# Example 3: Fields and Tool API tools

A field on a bundle becomes one resource, `field.instance`, with three operations: `create` adds an existing field to another bundle; `create_with_storage` makes a new field, its storage included; and `update` changes a field on its bundle. Each operation becomes a Tool API tool. The three read one structure, so their inputs agree.

## Today

Tool Belt, the contributed module of ready-made Tool API tools, ships one plugin class per action on fields. `field_add` and `field_update` each declare `label`, `description`, `required` and `settings` in their own attribute, and the copies already differ: `field_add` describes the label as the "human-readable label for the field on this bundle", `field_update` as the "human-readable label for the field". Nothing makes them agree.

For a field type's settings, `field_add` reads the config schema, the only description it can reach. The address module states its field settings in five places: its config schema, `defaultFieldSettings()`, `fieldSettingsForm()` with the labels and allowed values, and two rules in PHP. The Tool API tool offers what config schema says and nothing the form knows.

## The field resource

The field resource is declared once, for every field type; in core it would sit in the field module. Identity, storage and access are on the class:

```php
--8<-- "modules/surface_examples_field/src/Resource/FieldInstanceResource.php:60:65"
```

The three operations are methods on the class. A method's parameters are what the caller names up front: the entity type and the bundle, and for `create` and `update` the field too:

```php
--8<-- "modules/surface_examples_field/src/Resource/FieldInstanceResource.php:79:92"
```

```php
--8<-- "modules/surface_examples_field/src/Resource/FieldInstanceResource.php:109:122"
```

```php
--8<-- "modules/surface_examples_field/src/Resource/FieldInstanceResource.php:132:140"
```

Each asks the permission Field UI already defines for the entity type, such as `administer node fields` for a content type. The permission depends on the entity type, so the access class, `FieldInstanceAccess`, asks it. It reads the entity type from the operation's `$entity_type` parameter. Each Tool API tool takes `entity_type` as an input of its own, beside the field's values.

The keys are declared once, in `defineInputs()`, and every operation reads them. The first four say which field it is, and those the operation already knows are fixed:

```php
--8<-- "modules/surface_examples_field/src/Resource/FieldInstanceResource.php:145:200"
```

`settings` depends on `field_type`. A field type that declares its settings structure uses it. Every other field type has its settings read from its config schema, `field.field_settings.<field type>`, so the Tool API tools can add any field Field UI can.

## The storage, a resource of its own {#field-storage}

A field's storage is shared by every bundle that uses the field: how many values it holds, whether it is translatable, and its settings. It is a second resource, `field.storage`, whose update and read name it by entity type and field name. A change made there says that it reaches every bundle.

`create_with_storage` takes a `storage` as well, because a new field cannot exist without one. One call writes both, the storage first. `Schema::of('field.storage')` points at the storage resource, so its keys and checks are declared once.

`create` and `update` leave it out with `omits: ['storage']`, so a call that names one bundle's field cannot change the storage other bundles share. The field's read leaves it out too and keeps the keys that name it, so what a read returns can be sent back to `update`.

Field UI's edit form changes a field and its storage on one page, and that page stays Field UI's. Through the operations, a storage is changed by `field.storage:update`, in a call and a Tool API tool of its own. The update names the storage's update as a related operation, so a form for it can draw both under one Save.

!!! question "TBD"
    Deleting a field is not built. Core deletes a storage with its last field, so the storage resource needs no delete of its own.

## The address settings

The settings belong to the address field type, `AddressItem`, where `fieldSettingsForm()` and `defaultFieldSettings()` are today. This example plays the address module converting its own class, which becomes its own structure: a group of keys the field holds, with no identity, storage or operations of its own:

```php
#[Structure('field.settings.address', storedAs: AddressStoredAs::class)]
#[UsesStructure]
class AddressItem extends FieldItemBase implements AddressInterface, FieldSurfaceProviderInterface, StructureInterface, FieldItemStructureInterface {

  use SurfaceFieldTypeTrait;

  // The columns, the properties and the accessors are left out.

--8<-- "modules/surface_examples_address/src/Plugin/Field/FieldType/SurfaceAddressItem.php:73:100"

  /**
   * {@inheritdoc}
   */
  public static function defaultFieldSettings() {
    return static::surfaceDefaultFieldSettings(static::class) + [
      'langcode_override' => NULL,
      // Replaced by field_overrides.
      'fields' => [],
    ];
  }
```

The trait draws Field UI's settings form from those keys, in place of `fieldSettingsForm()`, and checks it with the declared rules. It also supplies `defaultFieldSettings()` from the declared defaults. Address writes its own because it stores two more keys: the language override, which declares no default, and the deprecated `fields`, which its other code still reads. The field resource reads the same structure off the field type: when `field_type` is `address`, its `settings` are this, as [Placing a block](place-block.md) reads a block plugin's. Neither module names a class of the other.

The address module does not store these settings the way a caller sends them. It stores the list of countries as a map of each code to itself, and wraps each override in an array of its own. `storedAs` names the class that turns one into the other, `toStored()` and `fromStored()`. Whatever holds the structure applies it, so Field UI and the field's operations store the same values.

The proof of concept cannot change the address module, so a subclass of `AddressItem` carries the structure, swapped in with `hook_field_info_alter()`.

!!! question "TBD"
    A field type also has storage settings. `#[UsesStructure]` names its field settings; how a field type declares the other set is open.

## The result: three Tool API tools whose inputs agree

The operations become `surface:field.instance:create`, `surface:field.instance:create_with_storage` and `surface:field.instance:update`, with no tool class written. The label's description is the same in all three, from one line of `defineInputs()`. A change to the structure, such as a reworded description or another field type's settings, reaches all three at once, because none holds a copy.

## Before and after: what a tool can read {#compared}

A tool can tell its caller only what it can read itself. The difference here is what there is to read about the address settings, not which tool reads it.

Say the caller, such as an AI agent, wants three things from an address field: only the United States and Canada, a required organization, and a hidden last name. Before it writes anything, all it has is the tool's input schema, read once the field and the bundle are named. The proof of concept's [comparison test](https://git.drupalcode.org/project/surface/-/blob/ad59b6d2/modules/surface_examples_field/COMPARISON.md) generates both schemas below.

### Before: config schema

Config schema is the only description of the settings a tool can read, and it describes how they are stored. `tool_belt:field_add` builds its settings input from it, so for the overrides it tells the caller this:

```json
--8<-- "modules/surface_examples_field/COMPARISON.md:611:640"
```

That is a list of objects, each with one string named `override`. It does not say which address property an override is for, or what the string may be. Address stores the property as the list's key, and config schema does not describe a list's keys. Following this schema, the closest the caller gets, as `settings`, is:

```json
{
  "available_countries": ["US", "CA"],
  "field_overrides": [{"override": "required"}, {"override": "hidden"}]
}
```

Nothing in it says that the organization is required and the last name hidden. Redesigning the tool would not change that. The property names, the three values and the country list are in the PHP that builds the settings form, so a tool could do better only by writing them out again, for each field type.

### After: the declared structure

The address field type declares its settings as a structure, and any tool can read it, a hand-written one too. `surface:field.instance:create` does, so for the overrides it tells the caller this (the first two of twelve properties):

```json
--8<-- "modules/surface_examples_field/COMPARISON.md:350:389"
```

`create_with_storage` is told the field type in the call, so its caller asks `surface:field.instance:create_with_storage:schema` for the same settings first.

Each address property is named and labeled, with the three values it takes. The caller sends what it wants, as `settings`:

```json
{
  "available_countries": ["US", "CA"],
  "field_overrides": {"organization": "required", "familyName": "hidden"}
}
```

`storedAs` then writes it the way the address module stores it today.

### What changes for the caller

| The caller needs to know | From config schema | From the structure |
|---|---|---|
| Which address property an override is for | Not described | Twelve named properties, each with its label |
| What an override may be | Any string | `hidden`, `optional` or `required` |
| Which countries it may list | Any string | The country list, by code |
| Which languages it may choose | Any string | The site's languages |
| What each setting does | Filler text: "The input definition for Override" | A description of the setting |
| Whether to use `fields` | Offered like any other key. It is deprecated, and when set it overrules `field_overrides` | Not offered |

The structure's rules are also what checks the call, and the same structure draws Field UI's form and checks a call over HTTP or Drush. A key the settings do not declare, such as `country_code` among the overrides, is refused by name, and nothing is created.

## The address values, on the same class {#values}

The settings are one of two things the address field type describes. The other is what one address holds on a piece of content: a country and the address properties.

### Today: Typed Data

Core describes a field's values in Typed Data, in the field type's `propertyDefinitions()`. This is [the address module's](https://git.drupalcode.org/project/address/-/blob/2.0.4/src/Plugin/Field/FieldType/AddressItem.php#L169):

```php
  public static function propertyDefinitions(FieldStorageDefinitionInterface $field_definition) {
    $properties = [];
    $properties['langcode'] = DataDefinition::create('string')
      ->setLabel(t('The language code'));
    $properties['country_code'] = DataDefinition::create('string')
      ->setLabel(t('The two-letter country code'));
    $properties['administrative_area'] = DataDefinition::create('string')
      ->setLabel(t('The top-level administrative subdivision of the country'));
    $properties['locality'] = DataDefinition::create('string')
      ->setLabel(t('The locality (i.e. city)'));
    $properties['dependent_locality'] = DataDefinition::create('string')
      ->setLabel(t('The dependent locality (i.e. neighbourhood)'));
    $properties['postal_code'] = DataDefinition::create('string')
      ->setLabel(t('The postal code'));
    $properties['sorting_code'] = DataDefinition::create('string')
      ->setLabel(t('The sorting code'));
    $properties['address_line1'] = DataDefinition::create('string')
      ->setLabel(t('The first line of the address block'));
    $properties['address_line2'] = DataDefinition::create('string')
      ->setLabel(t('The second line of the address block'));
    $properties['address_line3'] = DataDefinition::create('string')
      ->setLabel(t('The third line of the address block'));
    $properties['organization'] = DataDefinition::create('string')
      ->setLabel(t('The organization'));
    $properties['given_name'] = DataDefinition::create('string')
      ->setLabel(t('The given name'));
    $properties['additional_name'] = DataDefinition::create('string')
      ->setLabel(t('The additional name'));
    $properties['family_name'] = DataDefinition::create('string')
      ->setLabel(t('The family name'));

    return $properties;
  }
```

That is fourteen strings, the same for every address field. The method is handed the field's storage. The settings above belong to the field on one bundle, so the method cannot read them.

What the settings change about the values is in two other methods of the class. Both are methods of an item object, and read the field's settings through it:

- `getProperties()` removes the properties the field hides.
- `getConstraints()` adds the `Country` check with the field's available countries, and the `AddressFormat` check with the field's overrides.

Whatever describes the field from its definitions, such as a Tool API tool's input schema or an OpenAPI document, gets the fourteen strings. It is not told that this field hides the middle name, requires the organization or allows three countries.

Returning Portable Schema from `propertyDefinitions()` would not change that. The method would state the same fourteen strings in another language, and it would still be handed only the storage.

### In the proof of concept: a second declaration

The class that declares the settings in `defineInputs()` declares the values in a second static method, `defineItem()`. It is handed the field, so it reads the field's settings:

```php
--8<-- "modules/surface_examples_address/src/Plugin/Field/FieldType/SurfaceAddressItem.php:170:198"
```

Each field gets keys of its own:

- A property the field hides is not a key.
- A property the field requires is required once a country is given. `narrow()` declares that as a rule, so it is served as a condition and is not code that runs only when a value is checked.
- The country is one of the field's available countries, or any country when the field lists none.
- Each property is at most as long as its database column.
- `langcode` is not a key. The item sets it, not a caller.

The labels are the ones the settings structure already declares for the overrides, so the two cannot differ.

### What a caller reads

The proof of concept's [content entity example](https://git.drupalcode.org/project/surface/-/tree/ad59b6d2/modules/surface_examples_entity) derives one resource for each bundle from its field definitions, as [the path](../path/index.md#content-entities) describes. For a field whose type declares its values, it uses that declaration.

Say a basic page has an address field that hides the middle name, requires the organization and allows Canada, France and the United States. The input schema of the page's `create` operation describes the field as this. Three of its twelve keys are shown, and the proof of concept's own `x-surface` and message keywords are left out:

```json
{
  "title": "Address",
  "description": "The Address field (address) of page, as one item.",
  "type": "object",
  "properties": {
    "country_code": {
      "title": "Country",
      "type": ["string", "null"],
      "oneOf": [
        {"const": "CA", "title": "Canada"},
        {"const": "FR", "title": "France"},
        {"const": "US", "title": "United States"},
        {"const": null}
      ],
      "portable-check": {
        "drupal:Country": []
      }
    },
    "given_name": {
      "title": "First name",
      "type": ["string", "null"],
      "maxLength": 255
    },
    "organization": {
      "title": "Organization",
      "type": ["string", "null"],
      "maxLength": 255
    }
  },
  "additionalProperties": false,
  "allOf": [
    {
      "if": {
        "properties": {"country_code": {"not": {"enum": [null, ""]}}},
        "required": ["country_code"]
      },
      "then": {
        "properties": {"organization": {"type": "string", "minLength": 1}},
        "required": ["organization"]
      }
    }
  ]
}
```

The middle name is absent, and a call that sends `additional_name` is refused by name. The three countries are listed with their labels. The organization's rule is plain JSON Schema, so a client can check it before it sends anything. A Tool API tool, an HTTP call and a generated form read this one description.

The declaration does not state what each country's address format requires or leaves unused, its subdivisions or its postal code pattern. The entity's validation checks those on every write, as it does today.

!!! question "TBD"
    Whether a country's address format becomes declared rules is open. The declared rules and the entity's validation overlap, and they do not yet agree on every value.
