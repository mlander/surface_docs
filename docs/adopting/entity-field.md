# A field definition, before and after

Core can bring Portable Schema in two ways:

1. **The existing method returns it.** `baseFieldDefinitions()` keeps its place, and describes each field in Portable Schema instead of with setter calls.
2. **The field becomes a structure, on a resource.** A structure is the field's description with an owner and an id. A resource holds it with the operations that may be taken and who may take them.

The first changes the language a field is described in. The second adds what a field definition has never said: what a write takes, who may send it, and what another module may change. This page shows both on one field, the title of a node.

<div class="notice exploratory" role="note" markdown="span">
**Two sketches**
The code under "The method returns Portable Schema" and under "Define" is a sketch and is not built. Everything else on this page is built in the proof of concept.
</div>

## Today {#today}

An entity type declares the fields every bundle has in `baseFieldDefinitions()`, a static method on its class. This is the title in core's `Node::baseFieldDefinitions()`:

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

The chain describes the stored value and how it is displayed. The rest of what a caller needs to write a title is elsewhere, in PHP:

| A caller needs to know | Where core has it |
|---|---|
| The label, the type and the rules of the value | This chain |
| What creating a page takes, and what editing one takes | The node form |
| Whether this account may set a field | The node access handler, asked field by field |
| A choice that depends on the account, such as the text formats of a body field | The widget, when it builds the form |
| What another module changed | `hook_entity_base_field_info_alter()`, which receives the definitions and may change anything in them, and `hook_form_alter()`, which changes one form |

## The method returns Portable Schema {#method}

This is a sketch, and the method name is made up. The description moves into a schema, and the chain keeps storage and display:

```php
$fields['title'] = BaseFieldDefinition::create('string')
  ->setValueSchema(Schema::string()
    ->title(t('Title'))
    ->minLength(1)
    ->maxLength(255))
  ->setRequired(TRUE)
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

The first row of the table is now in a language software outside Drupal reads, and a client can check a title before it sends one. The other four rows are where they were, because a field definition was never asked them:

- **The schema describes a stored value, not a write.** It names no operation, so it cannot say that a create sends no id, or that an update keeps a key that is left out.
- **Access stays in PHP.** The document cannot say which fields this account may set.
- **A choice that depends on the account is still worked out by a widget.** Another way in has to work it out again.
- **An alter hook receives the schema and may change anything in it.** It may loosen a rule the owner declared, and nothing records that it did.

A form, a Tool API tool and an HTTP endpoint for a node would each still fill in those four for themselves.

## A structure, on a resource {#structure}

This part is built. The proof of concept reads the definition above as core has it, so the node module changes nothing ([rung 0](index.md#the-ladder)). It makes two things from it:

| | Id | What it is |
|---|---|---|
| A structure | `field.item:node.page.title` | The title's keys and rules, in Portable Schema |
| A resource | `entity.content:node.page` | The basic page: one such structure per field, with the operations `create`, `update`, `read` and `delete` |

Three contracts come with a structure. Each answers one of the rows a field definition leaves open.

### Define {#define}

The owner states the keys, once. For the title they are read from the field definition: the label, that it is required, `minLength: 1` because core counts an empty string as no title, `maxLength: 255` from the `max_length` setting, and the widget from the bundle's form display.

Reading can state these rules: a length, a range, a pattern, a list of choices, and that a reference points at something that exists. A constraint of any other kind still runs when the entity is saved, but the document does not state it. An owner that declares the key can state it. This is a sketch of the node module declaring the title:

```php
$inputs->add('title', Schema::string()
  ->title(t('Title'))
  ->minLength(1)
  ->maxLength(255)
  ->required());
```

If `baseFieldDefinitions()` returned Portable Schema, the structure would be read from that, with less lost than from today's definition. The two ways are not alternatives: the first is a better source for the second.

### Refine {#refine}

A rule that depends on the account or on stored values narrows a key when the operation runs, and the narrowed key is what the caller is served. The title has no such rule. The body of a basic page does: its `format` key lists the text formats the field allows, and a refiner narrows them to the formats this account may use. In a declared structure a refiner is a method marked `#[RefinesInput]`. It runs for every way in, so the form's widget no longer holds the rule alone.

### Extend {#extend}

Another module adds keys to the structure, or narrows a rule further, with an alter of the resource. What it adds is in every contract, form and Tool API tool. It cannot loosen, replace or remove a rule the owner declared.

An alter of a content entity's resource is built this far: its keys are drawn, checked and offered. They are not stored yet, because a content entity has no place for another module's keys. [What contrib sees](contrib.md#alter) shows an alter that is stored, on a content type.

### The operations and their access {#operations}

The resource says what each write takes and who may send it:

| Operation | Takes | Asks |
|---|---|---|
| `create` | The fields, and no id | Create access for the bundle |
| `update` | The id, and the fields to change | Update access for that page |
| `read` | The id | View access |
| `delete` | The id | Delete access |

Each field is then asked through core's field access, and the answer is in the served document:

| Core's answer for the field | In the document, the form and the Tool API tool |
|---|---|
| May edit | Open |
| May view, not edit | Locked: shown, marked read only, and a value sent for it is ignored |
| Neither | Left out |

Core lets only an account with `administer nodes` change a node's author and creation date. For any other account those two keys are locked, and the document that account is served says so.

## Side by side {#side-by-side}

| A caller needs to know | Today | The method returns Portable Schema | A structure, on a resource |
|---|---|---|---|
| The label, the type and the rules | A PHP object | JSON Schema | JSON Schema |
| What a create or an update takes | The node form | Not stated | One document per operation |
| Whether this account may set a field | PHP | Not stated | Open, locked or left out, per key |
| A choice that depends on the account | The widget | Not stated | Narrowed by a refiner, for every way in |
| What another module may change | Anything | Anything | Add keys and narrow rules, never loosen |
| Where to ask | PHP, by entity type and field name | The same | By id, over HTTP, as a Tool API tool or in PHP |

Portable Schema is the language in both of the last two columns. The structure and the resource are how it is attached to Drupal: who owns a description, how it is narrowed and added to, and which operation it is input to.

!!! question "TBD"
    - Where the owner of a base field declares its keys: on the entity class, or in a class of its own.
    - Whether a field with one property is sent as the value itself, as sketched under "Define", or as the object the proof of concept reads today, `{"title": {"value": "Hello"}}`.
    - Where another module's keys on a content entity are stored.

## Declaring the keys as attributes {#attributes}

<div class="notice exploratory" role="note" markdown="span">
**Experimental**
This way of declaring keys is built and tested in the proof of concept. Whether core would offer it beside the builder calls is not decided.
</div>

"Define" has a second spelling. The key is a property of the class, and attributes on the property state what PHP cannot. The title would be:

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
