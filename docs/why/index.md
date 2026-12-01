# Why

A module should describe its data, its rules and its actions once. A form, an HTTP endpoint, a Drush command and a Tool API tool can then all come from that description, with the same checks and the same permission.

Core already works much like this for content. Field definitions carry constraints, entities and fields have access of their own, and content forms and JSON:API run the same validation. A new content type can be read and written over JSON:API with no code written for it.

Config and plugin settings have no equivalent. Config schema says what is stored. Which keys an action takes, who may take it, which values it accepts and how what is entered becomes what is stored are mostly in a form, in PHP that nothing else can read or run.

## What that costs today

Drush, HTTP clients, ECA and AI agents change the same data, and none of them can use what the form knows. Each new way in writes the input, the checks and the permission again, and nothing makes the copies agree. A caller cannot read what will be accepted, so it learns by being refused. A module that extends a form extends that form only. Most configuration has no write API at all, so a decoupled site sends an administrator back to a Drupal form or writes its own endpoint.

## What one description changes

<figure class="diagram">
<svg viewBox="0 0 560 458" role="img" aria-label="Today a form, a Drush command, an HTTP endpoint and a Tool API tool each have their own input, checks and permission before storage. With a resource, all four are derived from it and go through its one input, checks and permission to storage.">
<defs><marker id="dia-why" viewBox="0 0 8 8" refX="8" refY="4" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 8 4 0 8z" class="head"/></marker></defs>
<text x="1" y="14" class="b" text-anchor="start">Today</text>
<rect x="459" y="28" width="100" height="184" rx="4" class=""/>
<text x="509" y="125.0" class="b" text-anchor="middle">Storage</text>
<rect x="1" y="28" width="150" height="40" rx="4" class=""/>
<text x="14" y="53" class="b" text-anchor="start">Form</text>
<path d="M151 48 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="28" width="230" height="40" rx="4" class="fill"/>
<text x="305" y="53" class="s" text-anchor="middle">its own input, checks, permission</text>
<path d="M420 48 H456" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="76" width="150" height="40" rx="4" class=""/>
<text x="14" y="101" class="b" text-anchor="start">Drush command</text>
<path d="M151 96 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="76" width="230" height="40" rx="4" class="fill"/>
<text x="305" y="101" class="s" text-anchor="middle">its own input, checks, permission</text>
<path d="M420 96 H456" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="124" width="150" height="40" rx="4" class=""/>
<text x="14" y="149" class="b" text-anchor="start">HTTP endpoint</text>
<path d="M151 144 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="124" width="230" height="40" rx="4" class="fill"/>
<text x="305" y="149" class="s" text-anchor="middle">its own input, checks, permission</text>
<path d="M420 144 H456" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="172" width="150" height="40" rx="4" class=""/>
<text x="14" y="197" class="b" text-anchor="start">Tool API tool</text>
<path d="M151 192 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="172" width="230" height="40" rx="4" class="fill"/>
<text x="305" y="197" class="s" text-anchor="middle">its own input, checks, permission</text>
<path d="M420 192 H456" class="line" marker-end="url(#dia-why)"/>
<text x="1" y="258" class="b" text-anchor="start">With a resource</text>
<rect x="459" y="272" width="100" height="184" rx="4" class=""/>
<text x="509" y="369.0" class="b" text-anchor="middle">Storage</text>
<rect x="1" y="272" width="150" height="40" rx="4" class=""/>
<text x="14" y="297" class="b" text-anchor="start">Generated form</text>
<path d="M151 292 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="320" width="150" height="40" rx="4" class=""/>
<text x="14" y="345" class="b" text-anchor="start">Drush</text>
<path d="M151 340 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="368" width="150" height="40" rx="4" class=""/>
<text x="14" y="393" class="b" text-anchor="start">HTTP endpoint</text>
<path d="M151 388 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="1" y="416" width="150" height="40" rx="4" class=""/>
<text x="14" y="441" class="b" text-anchor="start">Tool API tool</text>
<path d="M151 436 H187" class="line" marker-end="url(#dia-why)"/>
<rect x="190" y="272" width="230" height="184" rx="4" class="accent fill"/>
<text x="305" y="352.0" class="b" text-anchor="middle">Resource</text>
<text x="305" y="374.0" class="s" text-anchor="middle">one input, one set of checks,</text>
<text x="305" y="392.0" class="s" text-anchor="middle">one permission per operation</text>
<path d="M420 364 H456" class="line" marker-end="url(#dia-why)"/>
</svg>
<figcaption>Today each way in is written by hand, with rules of its own. With a resource, each is derived and the rules are in one place. A hand-written form keeps working beside it.</figcaption>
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
