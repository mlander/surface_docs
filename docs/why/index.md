# Why

A module should describe its data, its rules and its actions once. A form, an HTTP endpoint, a Drush command and a Tool API tool can then all come from that description, with the same checks and the same permission.

Core already works much like this for content. Field definitions carry constraints, entities and fields have access of their own, and content forms and JSON:API run the same validation. A new content type can be read and written over JSON:API with no code written for it.

Config and plugin settings have no equivalent. Config schema says what is stored. Which keys an action takes, who may take it, which values it accepts and how what is entered becomes what is stored are mostly in a form, in PHP that nothing else can read or run.

## What that costs today

Drush, HTTP clients, ECA and AI agents change the same data, and none of them can use what the form knows. Each new way in writes the input, the checks and the permission again, and nothing makes the copies agree. A caller cannot read what will be accepted, so it learns by being refused. Worse, bad data may not be refused at all. Config schema does not have to state every restriction, so a rule often exists only in a form's validation, where no other way in runs it. Where the schema does state a constraint, `Config::save()` does not run it. A module that extends a form extends that form only. Most configuration has no write API at all, so a decoupled site sends an administrator back to a Drupal form or writes its own endpoint.

## What one description changes

<figure class="diagram">
<svg viewBox="0 0 560 554" role="img" aria-label="Today, for config and plugin settings, a form, a Drush command, an HTTP endpoint and a Tool API tool are each written by hand, with their own input, checks and permission before storage. With a resource, all four are generated from it and go through its one input, checks and permission to storage.">
<defs><marker id="dia-why" viewBox="0 0 8 8" refX="8" refY="4" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 8 4 0 8z" class="head"/></marker></defs>
<text x="1" y="14" class="b" text-anchor="start">Today, for config and plugin settings</text>
<rect x="459" y="28" width="100" height="232" rx="4" class=""/>
<text x="509" y="149.0" class="b" text-anchor="middle">Storage</text>
<rect x="1" y="28" width="150" height="52" rx="4" class=""/>
<text x="14" y="50" class="b" text-anchor="start">Form</text>
<text x="14" y="68" class="s" text-anchor="start">written by hand</text>
<path d="M151 54 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="28" width="230" height="52" rx="4" class="fill"/>
<text x="305" y="59" class="s" text-anchor="middle">its own input, checks, permission</text>
<path d="M420 54 H456" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="88" width="150" height="52" rx="4" class=""/>
<text x="14" y="110" class="b" text-anchor="start">Drush command</text>
<text x="14" y="128" class="s" text-anchor="start">written by hand</text>
<path d="M151 114 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="88" width="230" height="52" rx="4" class="fill"/>
<text x="305" y="119" class="s" text-anchor="middle">its own input, checks, permission</text>
<path d="M420 114 H456" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="148" width="150" height="52" rx="4" class=""/>
<text x="14" y="170" class="b" text-anchor="start">HTTP endpoint</text>
<text x="14" y="188" class="s" text-anchor="start">written by hand</text>
<path d="M151 174 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="148" width="230" height="52" rx="4" class="fill"/>
<text x="305" y="179" class="s" text-anchor="middle">its own input, checks, permission</text>
<path d="M420 174 H456" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="208" width="150" height="52" rx="4" class=""/>
<text x="14" y="230" class="b" text-anchor="start">Tool API tool</text>
<text x="14" y="248" class="s" text-anchor="start">written by hand</text>
<path d="M151 234 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="208" width="230" height="52" rx="4" class="fill"/>
<text x="305" y="239" class="s" text-anchor="middle">its own input, checks, permission</text>
<path d="M420 234 H456" class="line" marker-end="url(#dia-why)"/>
<text x="1" y="306" class="b" text-anchor="start">With a resource, every way in is generated</text>
<rect x="459" y="320" width="100" height="232" rx="4" class=""/>
<text x="509" y="441.0" class="b" text-anchor="middle">Storage</text>
<rect x="1" y="320" width="150" height="52" rx="4" class="accent fill"/>
<text x="14" y="342" class="b" text-anchor="start">Form</text>
<text x="14" y="360" class="s" text-anchor="start">generated</text>
<path d="M151 346 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="380" width="150" height="52" rx="4" class="accent fill"/>
<text x="14" y="402" class="b" text-anchor="start">Drush command</text>
<text x="14" y="420" class="s" text-anchor="start">generated</text>
<path d="M151 406 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="440" width="150" height="52" rx="4" class="accent fill"/>
<text x="14" y="462" class="b" text-anchor="start">HTTP endpoint</text>
<text x="14" y="480" class="s" text-anchor="start">generated</text>
<path d="M151 466 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="500" width="150" height="52" rx="4" class="accent fill"/>
<text x="14" y="522" class="b" text-anchor="start">Tool API tool</text>
<text x="14" y="540" class="s" text-anchor="start">generated</text>
<path d="M151 526 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="320" width="230" height="232" rx="4" class="accent fill"/>
<text x="305" y="406.0" class="b" text-anchor="middle">Resource</text>
<text x="305" y="426.0" class="s" text-anchor="middle">written once</text>
<text x="305" y="454.0" class="s" text-anchor="middle">one input, one set of checks,</text>
<text x="305" y="472.0" class="s" text-anchor="middle">one permission per operation</text>
<path d="M420 436 H456" class="line" marker-end="url(#dia-why)"/>
</svg>
<figcaption>Today each way in is written by hand, with rules of its own. A resource is written once, and the form, the Drush command, the HTTP endpoint and the Tool API tool are all generated from it. A hand-written form keeps working beside it.</figcaption>
</figure>

**A safer site.**

- **The same checks at every way in.** A generated form, an HTTP endpoint, a Drush command and a Tool API tool accept the same values and refuse the same ones.
- **The permission is not left to each author.** Today a new way in is protected only if its author remembers to check. A way in that runs an operation through the runner has its permission and access asked first, with no check of its own to write.

**Clients and AI agents that can find out before they act.**

- **What can be done.** Every operation, with its input and its permission, is in one list, so an agent or an admin interface can find out what a site offers.
- **What will be accepted.** Each operation has a schema to read before calling it.
- **What would happen.** A write can be run without saving, and answers what would change and what would be refused ([dry runs](../concepts/resources-operations.md#dry-run)).

**Less for a module to write and maintain.**

- **No way in written by hand.** Each is derived, and the form can be generated too when the module chooses.
- **Rules tested once.** A rule in a form is tested by building and submitting the form. An operation is tested without one, and every way in uses the rules that were tested.
- **An extension that reaches everything.** A module adds its key to the description once. It is then in the Tool API tool, the HTTP endpoint and Drush, and in the form once it is generated.

## API-first

When the form comes first, whoever adds an API later has to find the rules in the form and write them again. When the operation comes first, the form and the API read the same rules, and the API is there as soon as the operation is declared. A decoupled front end can place a block or save the site settings under the permission core's own page asks.

The description is served as JSON Schema, and every endpoint is in one OpenAPI document ([HTTP and OpenAPI](../concepts/resources-operations.md#http)). Both are standards that tools outside Drupal already read:

- **Checks before sending.** Validators exist for most languages. A client runs the rules that are keywords, such as a length, a pattern or a list of choices, and knows which ones only the server can check ([how each lands](../concepts/portable-schema.md#constraints)). Portable Schema's PHP and JavaScript validators give the same answers, so the browser and the server agree on a rule both run.
- **Forms drawn anywhere.** The types, labels, descriptions, defaults and choices are in the document, so a JavaScript application can draw the form from it.
- **Input AI agents already take.** Tool calling and MCP describe a tool's input in JSON Schema, which is what an operation serves.
- **Clients and documentation.** Typed clients, reference pages and mock servers can be generated from an OpenAPI document.
- **A contract that can be compared.** Form arrays [may change in a minor release](https://www.drupal.org/about/core/policies/core-change-policies/frontend-bc-policy#render-arrays), so code that alters a form has nothing firm to depend on. Two versions of a schema can be compared in a build, so a breaking change is found before release.

Core uses JSON Schema already, for component props and for what its normalizers output. This adds what an action accepts.

!!! question "TBD"
    HTTP and OpenAPI are assumed. Where they live, in core or in a module, is [open](../open/later.md).

## Why in core

The data most modules act on is core's: content types, fields, blocks, site settings. In a contributed module, someone other than the owner has to describe it, and two modules can describe the same thing differently. In core, each has one description, kept by the maintainers of the code it describes, that contributed modules can extend.

It also has to be there to rely on. A module can drop a hand-written form or a Tool API tool only if the description that replaces it is on every site.

## What it asks

Little at the start, and nothing of a module that does not want it. A module adds a resource class beside the code it has, and for simple config a storage class. Its forms, routes, config schema and stored data do not change, and each later step is its own choice ([Adopting it](../adopting/index.md)). Core takes a small foundation first, then one kind of data at a time, each useful without the next ([The path into core](../path/index.md)).

## Questions readers bring

- **[Why not Tool API?](not-tool-api.md)** Tool API has a role in this. Surface takes its idea one step further.
- **[Why not forms from config schema?](not-config-schema-forms.md)** Config schema says what is stored. A form says what someone may do. And why one more description is the way to stop writing the others by hand.
- **[What it builds on](builds-on.md).** Constraint plugins, JSON Schema, Form API and the rest, as they are, and what could be written once in place of several times.
