---
human_reviewed: 2026-11-30
---

# What contrib sees

Nothing changes for a contributed module until it, or the module whose data it uses, chooses to adopt. No API is removed or deprecated, stored config does not change, and form alters keep working on every hand-written form.

Only the new way in is strict. `Config::save()`, a config action and a hand-written form behave as they do today. A config object gets no new way in until its owner declares an operation and names the permission it asks.

## At each rung

The rungs are the steps of the [adoption ladder](index.md). A module climbs them at its own pace, and each works without the next.

"Owner" is the module whose data it is. "Another module" reads, writes or extends it.

| Owner's rung | The owner | Another module |
|---|---|---|
| 0. Nothing | No change. | No change. |
| 1. A resource beside the form(s) | Adds a resource class. Its forms, routes and config schema stay. | Nothing has to change. Its `hook_form_alter()` still runs. If it adds settings or checks, it should add an alter of the resource as well, so they reach every other way in ([below](#alter)). It may also call the operation. |
| 2. An explicit structure | Declares a plugin's settings in Portable Schema. | Nothing has to change. If it has plugins of its own, it is encouraged to declare their settings in Portable Schema too, or to fill in their config schema: labels and constraints there are read until it does. |
| 3. The generated form(s) | Points each form's route at the operation's form. | The form has a new form id and element tree, so a `hook_form_alter()` on it has to move. A module that added its alter at rung 1 deletes its form alter instead, or keeps only what is cosmetic. |
| 4. Old code removed | Deletes the hand-written form classes, often whole. | Nothing beyond rung 3. |

## Adding an alter at rung 1 {#alter}

A form alter changes one form. Once the owner has a resource, a Tool API tool, an HTTP call or Drush runs the operation without that form. A setting the form alter adds cannot be sent there and is missing from the contract, and a check it adds does not run. Values already stored are kept.

An alter of the resource adds the same setting to the contract.

<figure class="diagram">
<svg viewBox="0 0 560 254" role="img" aria-label="A form alter reaches only the owner's form. An alter of the resource reaches the Tool API tool, the HTTP endpoint and Drush, and the form once it is generated, from rung 3.">
<defs><marker id="dia-alter" viewBox="0 0 8 8" refX="8" refY="4" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 8 4 0 8z" class="head"/></marker></defs>
<rect x="1" y="2" width="190" height="52" rx="4" class=""/>
<text x="14" y="24" class="b" text-anchor="start">Form alter</text>
<text x="14" y="42" class="s" text-anchor="start">hook_form_alter()</text>
<rect x="1" y="134" width="190" height="52" rx="4" class="accent fill"/>
<text x="14" y="156" class="b" text-anchor="start">Alter of the resource</text>
<text x="14" y="174" class="s" text-anchor="start">alterInputs()</text>
<rect x="369" y="2" width="190" height="52" rx="4" class=""/>
<text x="382" y="24" class="b" text-anchor="start">Owner's form</text>
<text x="382" y="42" class="s" text-anchor="start">hand-written at rung 1</text>
<rect x="369" y="68" width="190" height="52" rx="4" class=""/>
<text x="382" y="90" class="b" text-anchor="start">Tool API tool</text>
<text x="382" y="108" class="s" text-anchor="start">its input schema</text>
<rect x="369" y="134" width="190" height="52" rx="4" class=""/>
<text x="382" y="156" class="b" text-anchor="start">HTTP endpoint</text>
<text x="382" y="174" class="s" text-anchor="start">its OpenAPI document</text>
<rect x="369" y="200" width="190" height="52" rx="4" class=""/>
<text x="382" y="222" class="b" text-anchor="start">Drush</text>
<text x="382" y="240" class="s" text-anchor="start">the input it accepts</text>
<path d="M191 28 H365" class="line" marker-end="url(#dia-alter)"/>
<path d="M191 154 C290 154 270 94 365 94" class="line" marker-end="url(#dia-alter)"/>
<path d="M191 160 H365" class="line" marker-end="url(#dia-alter)"/>
<path d="M191 166 C290 166 270 226 365 226" class="line" marker-end="url(#dia-alter)"/>
<path d="M191 148 C300 148 250 42 365 42" class="line read" marker-end="url(#dia-alter)"/>
<text x="240" y="78" class="s" text-anchor="end">from rung 3</text>
</svg>
<figcaption>A form alter reaches one form. An alter of the resource reaches every other way in, and the form too once it is generated (dashed).</figcaption>
</figure>

The two examples below come from [`surface_examples_extras`](https://git.drupalcode.org/project/surface/-/tree/e1ee846d/modules/surface_examples_extras), an example module in the proof of concept. It stands in for a contributed module that adds settings to core's content types: here, a list of audience tags, which says who content of that type is written for. It adds them both ways, so the two can be compared.

### Example, today: altering the content type form

This is what a contributed module does now. It alters core's content type form, `node_type_form`, and that form is the only place that offers the setting and checks it:

```php
--8<-- "modules/surface_examples_extras/src/Hook/NodeTypeFormHooks.php:68:69"

    // Loading the content type and its stored tags is left out.

--8<-- "modules/surface_examples_extras/src/Hook/NodeTypeFormHooks.php:82:86"

      // A second setting is left out.

--8<-- "modules/surface_examples_extras/src/Hook/NodeTypeFormHooks.php:112:122"
```

Its element validator splits the text on commas, lower cases each tag and checks it. Only this form runs it. None of this has to change at rung 1.

### Example, the ask: adding it to the contract

This is what it would add once content types have a resource. Core has none today, so the proof of concept supplies one, `NodeTypeResource`, in a second example module, [`surface_examples_node_type`](https://git.drupalcode.org/project/surface/-/tree/e1ee846d/modules/surface_examples_node_type). In core, that resource would be the node module's.

The ask is one class. `#[Alters]` names the resource it adds to, and `alterInputs()` declares the setting: its type, its label and the check each tag has to pass. `NodeTypeReviewSettings` is the example module's own class of setting names:

```php
--8<-- "modules/surface_examples_extras/src/Alter/NodeTypeAlter.php:61:62"

  // The constructor is left out.

  public function alterInputs(BlueprintAdditionsInterface $inputs): void {

    // A second setting is left out.

--8<-- "modules/surface_examples_extras/src/Alter/NodeTypeAlter.php:101:109"
  }
```

With that class, the setting is part of the content type operations wherever they run: the Tool API tool, the HTTP endpoint and its OpenAPI description, and Drush. A caller sends a list of tags, and a tag that fails the check is refused. The setting is stored where the form alter already stores it, under `third_party_settings.<module>`. Config entities such as content types have that place today, and simple config would get it ([Structures](../concepts/structures.md)). An alter can add keys and narrow the owner's rules, and cannot loosen them.

Until the owner reaches rung 3 the module keeps both, the form alter and the class, and the setting is described twice. A module whose form alter is only cosmetic needs no alter.

## When a form alter has to move

Rung 3 is optional, and its cost arrives one owner at a time. Core's policy allows form arrays to change in a minor release ([frontend backward compatibility](https://www.drupal.org/about/core/policies/core-change-policies/frontend-bc-policy#render-arrays)), and core would move its own forms one at a time.

Settings and checks move to an alter of the resource, as above. The generated form draws them with the owner's keys, so the form alter for them can go. Form alters can still change how the generated form looks, such as its markup, or add a message or a redirect.

## A module that copies another module's definitions

A module that writes its own copy of another module's data definitions, for Tool API tools or ECA, can read the operation's contract instead and delete the copy. [Example 3](fields-and-tools.md) shows this for fields: Tool Belt, a contributed module of Tool API tools, reads a field's settings from config schema, and a declared structure gives it more to read. Nothing makes it do so.
