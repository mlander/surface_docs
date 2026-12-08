# A field on an entity, before and after

<div class="notice exploratory" role="note" markdown="span">
**Not decided**
The "after" code on this page is a sketch and is not built. The proof of concept reads field definitions as core has them today.
</div>

An entity type declares the fields every bundle has in `baseFieldDefinitions()`, a static method on its class. This page takes one of them, the title of a node, and shows three things: the definition as core has it, what the proof of concept reads from it, and what the node module could write if it declared the field in Portable Schema.

## Today {#today}

This is the title in core's `Node::baseFieldDefinitions()`:

```php
$fields['title'] = BaseFieldDefinition::create('string')
  ->setLabel(t('Title'))
  ->setRequired(TRUE)
  ->setTranslatable(TRUE)
  ->setRevisionable(TRUE)
  ->setSetting('max_length', 255)
  ->setDisplayOptions('view', [
    'label' => 'hidden',
    'type' => 'string',
    'weight' => -5,
  ])
  ->setDisplayOptions('form', [
    'type' => 'string_textfield',
    'weight' => -5,
  ])
  ->setDisplayConfigurable('form', TRUE);
```

One chain of calls states four kinds of fact:

| Call | It states | Kind |
|---|---|---|
| `create('string')` | The value is text, and it is stored in a text column | Description and storage |
| `setLabel()` | The label | Description |
| `setRequired(TRUE)` | A node needs a title | Rule |
| `setSetting('max_length', 255)` | At most 255 characters, which is also the column's length | Rule and storage |
| `setTranslatable()`, `setRevisionable()` | A value is stored per language and per revision | Storage |
| `setDisplayOptions()`, `setDisplayConfigurable()` | The widget, the formatter and their order | Display |

The definition is a PHP object built on a running site. Software outside Drupal cannot read it, so each API that describes the title converts the definition for itself.

## What the proof of concept reads from it {#read}

This part is built. The node module changes nothing, which is [rung 0](index.md#the-ladder). The proof of concept derives each bundle's resource from its field definitions, so a basic page has `create`, `update`, `read` and `delete` operations with `title` among their keys ([Content entities](../path/index.md#content-entities)).

From the definition above it reads:

- the label, "Title"
- that the title is required
- `minLength: 1`, because core counts an empty string as no title
- `maxLength: 255`, from the `max_length` setting
- the widget, from the bundle's form display

A caller sends the title as `{"title": {"value": "Hello"}}`. The field is an object with one key per property of its field type, and a `string` field has one property, `value`.

Reading has a limit. From a field definition the proof of concept can state these rules in the served document: a length, a range, a pattern, a list of choices, and that a reference points at something that exists. A constraint of any other kind still runs when the entity is saved, but the document does not state it, so a caller learns of it only from the refusal.

## Declared in Portable Schema {#declared}

This part is a sketch. The node module owns the title, so it could declare the key the way [Example 1](site-information.md) declares the keys of site information:

```php
$inputs->add('title', Schema::string()
  ->title(t('Title'))
  ->minLength(1)
  ->maxLength(255)
  ->required());
```

The field definition would keep what is about storage and display. It would read the label, the required flag and the length from the declared key, so none of them is written twice:

```php
$fields['title'] = BaseFieldDefinition::create('string')
  ->setTranslatable(TRUE)
  ->setRevisionable(TRUE)
  ->setDisplayOptions('view', [
    'label' => 'hidden',
    'type' => 'string',
    'weight' => -5,
  ])
  ->setDisplayOptions('form', [
    'type' => 'string_textfield',
    'weight' => -5,
  ])
  ->setDisplayConfigurable('form', TRUE);
```

The sketch follows how the address field type declares its settings in [Example 3](fields-and-tools.md#the-address-settings): the class that owns the data declares the keys, and the method core already calls is filled from them.

## What changes {#what-changes}

| | Today | Declared |
|---|---|---|
| Who can read the description | PHP on a running site | Anything that reads JSON Schema |
| "Not empty" | Worked out from `setRequired()` and how core treats an empty string | Written: `minLength(1)` |
| The length | A setting of the field type, `max_length` | A JSON Schema keyword, `maxLength` |
| A rule that needs PHP, such as a unique value | A constraint that a caller cannot see before saving | Named in the document with `->check()`, and run on the server |
| Storage and display | In the same chain as the description | Stay on the field definition |

The stored value, the database column and the form display do not change.

!!! question "TBD"
    - Where the key is declared: on the entity class as sketched here, or handed to `BaseFieldDefinition` so that one chain still holds everything.
    - Whether a field with one property is written as the value itself, as sketched here, or as the object the proof of concept reads today, `{"value": "Hello"}`.
    - Whether translatable and revisionable stay on the field definition or become annotations in the schema.
    - A field a site builder adds has no code to declare it in, so it stays read from its field definition.

## Keys declared as attributes {#attributes}

<div class="notice exploratory" role="note" markdown="span">
**Experimental**
This way of declaring keys is built and tested in the proof of concept. Whether core would offer it beside the builder calls is not decided.
</div>

The proof of concept has a second way to declare a key. The key is a property of the class, and attributes on the property state what PHP cannot. The title would be:

```php
#[Input('Title')]
#[Schema(minLength: 1, maxLength: 255)]
public string $title;
```

PHP states the key's name, its type, its default and whether it must be given: a property whose type is not nullable and that has no default is required. `#[Input]` is Surface API's and gives the label. `#[Schema]` is Portable Schema's and takes the same keywords as the builder.

The proof of concept's example module declares one resource both ways: the catering settings of an event. A test holds the two served documents equal. These are three of its keys as properties:

```php
--8<-- "modules/surface_examples/src/Resource/CateringResource.php:52:65"
```

These are the same three keys as builder calls:

```php
--8<-- "modules/surface_examples/src/Resource/CateringByMethodResource.php:42:59"
```

| | Builder calls | Attributes |
|---|---|---|
| The key's type, default and whether it is required | Stated in the calls | Stated by the property, where an IDE and static analysis read them |
| What a value may be | Any PHP, such as `t()` or a list read from the site | A constant. A label is a plain string that is made translatable when the class is read, and a text inside `#[Schema]` is written `new TranslatableMarkup()` |
| The served document | The same | The same |

!!! question "TBD"
    - Which of the two core would offer, or both.
    - An entity class reads its fields through `__get()`, so a property named `title` on `Node` would take the field's place. For an entity type the properties would sit on a class of their own.
