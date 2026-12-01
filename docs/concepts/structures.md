---
topic: structure
human_reviewed: 2026-11-30
---

# Structures

A structure describes a thing's data: each key, its type, its allowed values and its rules, with what a caller needs to send a valid value. A form, a Tool API tool, an HTTP endpoint and Drush all read the same structure, and so does validation, so they accept and refuse the same values.

## How a structure is made

A module declares in Portable Schema the keys it owns. Until it does, a structure is read from what already describes the data: config schema, field definitions, or a JSON Schema document such as a component's props. A module changes nothing to be read. But a structure read this way can only say what its source can say, and the [groundwork](../path/groundwork.md) adds to what core's definitions can: defaults, labels for choices, and rules that depend on another key.

<figure class="diagram">
<svg viewBox="0 0 520 266" role="img" aria-label="Keys a module declares in code through the builder, and config schema, field definitions and JSON Schema through readers, all become a structure in Portable Schema.">
<defs><marker id="dia-read" viewBox="0 0 8 8" refX="8" refY="4" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 8 4 0 8z" class="head"/></marker></defs>
<rect x="1" y="2" width="214" height="52" rx="4" class="accent"/>
<text x="15" y="24" class="b" text-anchor="start">Declared in code</text>
<text x="15" y="42" class="s" text-anchor="start">the keys a module owns</text>
<path d="M215 28 H270 C325 28 310 109 355 109" class="line" marker-end="url(#dia-read)"/>
<text x="243" y="21" class="s" text-anchor="middle">builder</text>
<rect x="1" y="72" width="214" height="52" rx="4" class=""/>
<text x="15" y="94" class="b" text-anchor="start">Config schema</text>
<text x="15" y="112" class="s" text-anchor="start">settings not yet converted</text>
<path d="M215 98 H270 C325 98 310 125 355 125" class="line read" marker-end="url(#dia-read)"/>
<text x="243" y="91" class="s" text-anchor="middle">reader</text>
<rect x="1" y="142" width="214" height="52" rx="4" class=""/>
<text x="15" y="164" class="b" text-anchor="start">Field definitions</text>
<text x="15" y="182" class="s" text-anchor="start">content entity fields</text>
<path d="M215 168 H270 C325 168 310 141 355 141" class="line read" marker-end="url(#dia-read)"/>
<text x="243" y="161" class="s" text-anchor="middle">reader</text>
<rect x="1" y="212" width="214" height="52" rx="4" class=""/>
<text x="15" y="234" class="b" text-anchor="start">JSON Schema</text>
<text x="15" y="252" class="s" text-anchor="start">such as a component's props</text>
<path d="M215 238 H270 C325 238 310 157 355 157" class="line read" marker-end="url(#dia-read)"/>
<text x="243" y="231" class="s" text-anchor="middle">reader</text>
<rect x="359" y="58" width="160" height="150" rx="4" class="accent fill"/>
<text x="374" y="86" class="b" text-anchor="start">Structure</text>
<text x="374" y="110" class="b s" text-anchor="start">in Portable Schema</text>
<text x="374" y="137" class="s" text-anchor="start">keys and types</text>
<text x="374" y="156" class="s" text-anchor="start">labels and defaults</text>
<text x="374" y="175" class="s" text-anchor="start">choices</text>
<text x="374" y="194" class="s" text-anchor="start">rules</text>
</svg>
<figcaption>Declared or read, the result is a structure in Portable Schema. A module writes nothing for the readers (dashed).</figcaption>
</figure>

### Declared in Portable Schema {#declared-in-code}

This is how a module converts its own settings, and how core's common settings forms would be converted ahead of time. Each key carries its title, description, default and checks, written with a builder that produces JSON Schema.

As an example, these are four of the keys of core's site information settings, as [`surface_examples_site`](https://git.drupalcode.org/project/surface/-/tree/c72ad42a/modules/surface_examples_site) declares them. It is an example module in the proof of concept that plays core converting its own settings:

```php
--8<-- "modules/surface_examples_site/src/Resource/SiteInformationResource.php:67:94"
```

A declared key is checked against the config schema at its path, so it can only narrow what config schema allows, and config schema keeps being read and written as today. Portable Schema is meant to eventually succeed Typed Data and config schema as the way data is described. That is a long way off.

### Read from config schema

This is the bridge for config another module owns and has not converted, and for plugins and config with no resource class. A mapping becomes a group of keys, a sequence becomes a list, and a type chosen by a sibling key (`[%parent.plugin]`) becomes keys that depend on that sibling. The module writes nothing and changes nothing: a block plugin that has only config schema can already be placed this way.

### Read from field definitions

An entity type already has identity, storage, operations and access, so each bundle's resource is derived from its field definitions, one structure per field. A field's structure is always read, because fields are set up on each site.

### Read from JSON Schema {#read-from-json-schema}

Some data already has a JSON Schema: a single-directory component's props, a Tool API tool's input, an OpenAPI component. The proof of concept reads such a document into a structure, so it is drawn, validated and served like any other. `enum` becomes choices, labeled from the component's `meta:enum` where it has one, and `default`, `minLength` or `pattern` become the key's own.

A component's props are the main case. Each component on a site declares its own, in its `*.component.yml` file. A block that lets a site builder choose a component reads the props of whichever is chosen, and the component's author writes nothing more ([Example 2](../adopting/place-block.md#component-block)).

A rule a key cannot hold is kept and checked on the server, and a part that cannot be read at all is refused by name. Annotations that check nothing, such as `deprecated`, are left out, and so is a prop typed as a PHP class.

!!! question "TBD"
    Reading a JSON Schema document is one of the proof of concept's experimental parts. How far core would take it is open ([Questions for another day](../open/later.md)).

## What a structure can say

### Keys that depend on another key {#variants}

A rule can depend on another key's value. "Without a license, at most 100" is a condition from a closed list and an effect that only narrows, written as JSON Schema `if`/`then`. A list can narrow by a sibling, such as a store's regions by its country, and a group of keys can be chosen by a sibling, as a block's settings are chosen by its plugin id.

### Choices

A list of allowed values carries its labels, so the list that validates is the list the form offers and the schema states. Where the site decides the list, such as languages or content types, a class lists it for the site. These lists answer core's `OptionsProviderInterface`, so code that already reads that interface works unchanged.

### Secrets

A key whose stored value is never read back, such as an API key, is marked with JSON Schema's `writeOnly`. This key is from the settings of an example webhook, in [`surface_examples`](https://git.drupalcode.org/project/surface/-/tree/c72ad42a/modules/surface_examples):

```php
--8<-- "modules/surface_examples/src/Resource/WebhookResource.php:39:42"
```

The form draws a password field that keeps the stored value when left empty, the Tool API tool marks the key write only, and no read returns it.

### Computed values {#computed}

A key whose value follows from other keys, such as a machine name from a label, is computed. This is the machine name of a content type, as an example module in the proof of concept declares it ([`surface_examples_node_type`](https://git.drupalcode.org/project/surface/-/tree/c72ad42a/modules/surface_examples_node_type) supplies a resource for content types, since core has none):

```php
--8<-- "modules/surface_examples_node_type/src/Resource/NodeTypeResource.php:120:129"
```

`using` names the class that computes it, from the values of the keys in `from` and nothing else. `when` says when: once, on create; again whenever a source changes; or, as here, only when the caller does not send one. The last is the exception: every other computed key is marked `readOnly`, a form draws it fixed, and a caller cannot set it.

It is checked by its own rules like any key, and a refusal names the keys it came from, since those are what the caller can change. A value that needs a service or the clock, such as a changed time, is not a computed key. Storage adds it.

!!! question "TBD"
    The proof of concept allows a computed key on a resource only. The direction is that a structure and a resource are declared with one builder, and a resource adds only identity, storage and operations.

## Alter/Extend structures {#another-module}

A module adds its own keys to another module's structure in an alter class. It may narrow the owner's rules, never widen them. Its keys are stored under `third_party_settings.<module>`, so the owner's storage and schema never need to know them. Config entities already have this place, and simple config would get it ([the path into core](../path/index.md)).

As an example, `surface_examples` has settings for an event registration, with a title and a capacity. A second module, [`surface_examples_compliance`](https://git.drupalcode.org/project/surface/-/tree/c72ad42a/modules/surface_examples_compliance), stands in for a contributed one that extends it: it adds an event license, limits the capacity to 100 without one, and rewords the title's label. Its alter names the registration's class, `RegistrationStep3Resource`:

```php
--8<-- "modules/surface_examples_compliance/src/Alter/RegistrationComplianceAlter.php:34:35"

  // The translation trait, the State key and the constructor are left out.

--8<-- "modules/surface_examples_compliance/src/Alter/RegistrationComplianceAlter.php:56:72"
}
```

The registration's class is unchanged and does not know the second module exists. Today a form alter changes one form and nothing else that takes the same values, and `hook_config_schema_info_alter()` can loosen any module's rule with no record of who did. Here one alter reaches every way in, and every narrowing is checked. [What contrib sees](../adopting/contrib.md#alter) compares the two.

---

Structures are part of the [foundation](../path/index.md#foundation) of the path into core.
