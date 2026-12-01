# Why

Drupal says what data is stored. Config schema does it for config, and field definitions for content. What someone may do with that data is mostly written in a form: which keys an action takes, who may take it, which values it accepts, and how what is entered becomes what is stored. A form is PHP that nothing else can read or run.

When forms were the main way to change a site, that worked. Drush, HTTP clients, ECA and AI agents now change the same data, and none of them can use what the form knows.

## What that costs today

Each new way in writes the input, the checks and the permission again, and nothing makes the copies agree. A caller cannot read what will be accepted, so it learns by being refused. A module that extends a form extends that form only. Most configuration has no write API at all, so a decoupled site sends an administrator back to a Drupal form or writes its own endpoint.

## What one description changes

A module describes its data once, with its rules, and names the actions on it, each with the permission it asks. Config, plugin settings and content are described the same way. Everything else reads that description:

- **Every way in runs the same operation.** A form, a Tool API tool, an HTTP endpoint and a Drush command accept the same values, refuse the same ones with the same message.
- **The permission is not left to each author.** Today a new way in is protected only if its author remembers to check. A way in that runs an operation through the runner has its permission and access asked first, with no check of its own to write.
- **A caller can read the rules first.** Each operation has a schema a client or an agent reads before it calls, and an operation can run without writing, to say what would change or be refused.
- **A site can list what can be done on it.** Every operation, with its input and its permission, is in one list, which an AI agent or an admin interface can read to find out what it may offer.
- **An extension reaches every way in.** A module adds its key to the description, and it is in the Tool API tool, the HTTP endpoint and Drush, and in the form once it is generated.
- **Rules are tested once.** A rule in a form is tested by building and submitting the form. An operation is tested without one, and every way in runs what was tested.
- **There is less to write.** A module with a description does not write each way in by hand, and can let the form be generated.

## API-first

Each operation is usable over HTTP, from Drush and as a Tool API tool as soon as it is declared, and a form is one more way to run it ([HTTP](../concepts/resources-operations.md#http)). A decoupled front end can place a block or save the site settings under the permission core's own page asks.

When the form comes first, whoever adds an API later has to find the rules in the form and write them again. When the operation comes first, the form and the API read the same rules.

!!! question "TBD"
    HTTP and OpenAPI are assumed. Where they live, in core or in a module, is [open](../open/later.md).

## Why JSON Schema and OpenAPI

The description is served as JSON Schema, and every endpoint is in one OpenAPI document. Both are standards that tools outside Drupal already read, so a client needs no Drupal code to use them.

JSON Schema gives:

- **Checks before sending.** Validators exist for most languages. A client runs the rules that are keywords, such as a length, a pattern or a list of choices, and knows which ones only the server can check ([how each lands](../concepts/portable-schema.md#constraints)). Portable Schema has validators in PHP and JavaScript that give the same answers, so the browser and the server do not disagree on a rule both run.
- **Forms drawn anywhere.** The types, labels, descriptions, defaults and choices are in the document, so a JavaScript application can draw the form, with no form to rebuild by hand.
- **A description AI agents already take.** Tool calling and MCP describe a tool's input in JSON Schema, so an operation's schema is passed on without translation.
- **What core already uses.** Core's component props are JSON Schema, and its serialization module writes it for what a normalizer outputs. This adds what an action accepts.

OpenAPI gives:

- **Generated clients.** TypeScript, PHP, Python and other clients, with their types, are generated from the document and regenerated when it changes.
- **Documentation and mock servers.** Existing tools turn the document into reference pages, or into a server that answers as the site would, so a front end can be built before the site is ready.
- **Contract tests.** Two versions of the document can be compared in a build, so a change that would break a client is found before release.

## Why in core

The data most modules act on is core's: content types, fields, blocks, site settings. In a contributed module, someone other than the owner has to describe it. The proof of concept supplies its own resource for content types because core has none, and a second module doing the same would describe them again. Described in core, each has one description, kept by the maintainers of the code it describes, that contributed modules can extend.

It also has to be something modules can rely on. A module can drop a hand-written form or a Tool API tool only if the description that replaces it is there on every site. Form arrays [may change in a minor release](https://www.drupal.org/about/core/policies/core-change-policies/frontend-bc-policy#render-arrays), so code that alters a form has nothing firm to depend on. An operation's schema is a document: two versions can be compared, and a breaking change is found before release.

The cost is low. It is opt in, it is added beside the code a module already has, and stored data does not change. [Adopting it](../adopting/index.md) goes step by step.

## Questions readers bring

- **[Why not Tool API?](not-tool-api.md)** Tool API has a role in this. Surface takes its idea one step further.
- **[Why not forms from config schema?](not-config-schema-forms.md)** Config schema says what is stored. A form says what someone may do. And why one more description is the way to stop writing the others by hand.
- **[What it builds on](builds-on.md).** Constraint plugins, JSON Schema, Form API and the rest, as they are, and what could be written once in place of several times.
