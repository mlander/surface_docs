# Why not Portable Schema alone

[Portable Schema](../concepts/portable-schema.md) is JSON Schema with a few added keywords, and its validators in PHP and JavaScript give the same answers. Core could adopt it by having each place that describes data today describe it in Portable Schema: config schema, field definitions, plugin settings, a Tool API tool's input. That is worth doing, and this proposal builds on it.

It answers one question: which language a description is written in. Four others stay open:

- Where a description is declared, and which module owns it.
- How a rule that depends on the account or on stored values narrows it.
- How another module adds to it.
- Which action it is the input to, and who may take that action.

Structures and resources answer those. Portable Schema is the description. Structures and resources are how it is attached to Drupal.

## The same description in a new language {#same-description}

Each place that describes data today says what it was built to say. Writing it in Portable Schema does not change what that is.

Config schema is the clearest case, because it describes what is stored. `system.site` stores 11 keys, `uuid` and `weight_select_max` among them, and core's site information form edits 6. If `system.site`'s config schema were written in Portable Schema, software outside Drupal could read it, and a client could check a value before sending it. It would still list 11 stored keys.

What a caller needs to change the site name would still be in the form:

| A caller needs to know | Config schema today | Config schema in Portable Schema | A structure, on a resource |
|---|---|---|---|
| The type, the label and the rules of each key | Read by Drupal only | JSON Schema | JSON Schema |
| Which keys this action takes | The form | The form | The operation's document |
| Who may take it | The form's route | The form's route | The operation's permission |
| A rule that depends on who is acting | The form's validation | The form's validation | A check the operation runs, named in the document |
| What another module added | Its form alter, on that form only | Its form alter, on that form only | In the document, for every way in |

A Tool API tool or an HTTP endpoint for the same settings would have to state the middle rows again, in either language. [Why not forms from config schema](not-config-schema-forms.md) lists what a form needs that a description of storage does not hold.

## What a structure adds {#structure}

A [structure](../concepts/structures.md) is a description with an owner and an id. Three contracts come with it.

### Define {#define}

The module that owns the data declares each key once, with its label, default and rules. The examples on this page are from the proof of concept's example modules, which stand in for core converting its own code. This is the front page key of site information:

```php
--8<-- "modules/surface_examples_site/src/Resource/SiteInformationResource.php:96:102"
```

`pattern` is a JSON Schema keyword, so any client can run it. `drupal:ValidPath` needs the site, so the document names it and the server runs it. Core has this rule today in the form's validation, where only that form runs it.

A module declares what it owns and reads what it does not. Keys nobody has declared are read from config schema or field definitions, so nothing has to be converted first.

### Refine {#refine}

Some rules depend on another key, on the account or on what is stored. A refiner narrows a key when the operation runs, and the caller is served the narrowed key. When a block is placed, the regions offered depend on the theme chosen:

```php
--8<-- "modules/surface_examples_block/src/Resource/BlockPlacementResource.php:161:164"
```

Core has this rule in the block form, which rebuilds its region list when the theme changes. As a refiner it runs for a form, a Tool API tool and an HTTP call alike. A refiner can only narrow what the owner declared.

### Extend {#extend}

Another module adds a key to a structure it does not own, or narrows one of its rules, with an alter. This is a contributed module adding a list of audience tags to content types:

```php
--8<-- "modules/surface_examples_extras/src/Alter/NodeTypeAlter.php:61:62"

  // The constructor is left out.

  public function alterInputs(BlueprintAdditionsInterface $inputs): void {

    // A second setting is left out.

--8<-- "modules/surface_examples_extras/src/Alter/NodeTypeAlter.php:101:109"
  }
```

The key is then part of the content type's document, and every way in takes it and checks it. An alter cannot loosen, replace or remove a rule the owner declared. Today the same module alters core's content type form, and only that form has the setting ([What contrib sees](../adopting/contrib.md#alter)).

## What a resource adds {#resource}

A [resource](../concepts/resources-operations.md) is a structure with a place to store it and the named actions that may be taken. Each action is an operation with its own permission:

```php
--8<-- "modules/surface_examples_site/src/Resource/SiteInformationResource.php:47:56"
```

A description of stored data cannot say this. `configure` takes 6 of the 11 keys and asks "administer site configuration", the permission the form's route asks today. Another operation on the same config object can take other keys and ask another permission. Each operation serves its own document, so a caller reads what this action accepts before it calls.

## The generated forms, tools and endpoints are the test {#test}

A form, a Tool API tool and an HTTP endpoint can be generated from a resource. They are useful in their own right. They are also how the description is tested: if a form can be drawn and a write checked from the description alone, nothing is missing from it. In the proof of concept, a fact that a generated form needed and the description did not hold was added to the structure or the resource.

## They go together {#together}

The two are not alternatives. A structure is read from whatever describes the data, so a description written in Portable Schema is a better source than today's, with less lost when it is read. And Portable Schema needs a place in Drupal to be declared, owned, narrowed and added to.

Adopting Portable Schema natively and adding structures and resources can happen in the same step. A module then converts one resource at a time, and what it has not converted keeps being read ([Adopting it](../adopting/index.md)).
