# Why

Drupal says what data is stored. Config schema does it for config, and field definitions for content. What someone may do with that data is mostly written in a form: which keys an action takes, who may take it, which values it accepts, and how what is entered becomes what is stored. A form is PHP that nothing else can read or run.

When forms were the main way to change a site, that worked. Drush, HTTP clients, ECA and AI agents now change the same data, and none of them can use what the form knows.

## What that costs today

- **The same setting is written several times.** A block's setting is in its config schema, its defaults, its form element, its check and the code that copies it to storage. Nothing makes the copies agree.
- **A check runs in one place.** The front page must be a path the account may visit. Core checks that in the site information form, so `drush config:set` sets the front page without it.
- **Each new way in starts over.** A Tool API tool, an HTTP endpoint or a Drush command writes its own input, its own checks and its own permission. Tool Belt's `field_add` and `field_update` take the same label and describe it differently.
- **A caller cannot find out what is accepted.** The address module stores each override of an address property as a string. Its form knows the string is `hidden`, `optional` or `required`. Config schema does not, so a Tool API tool reading it cannot say ([both are compared](../adopting/fields-and-tools.md#compared)).
- **A module that extends another extends one form.** A setting added to content types with a form alter is in that form only. A Tool API tool for content types does not have it.

## What one description changes

A module describes its data once, with its rules, and names the actions on it, each with the permission it asks. Everything else reads that description:

- **Every way in runs the same operation.** A form, a Tool API tool, an HTTP endpoint and a Drush command accept the same values, refuse the same ones with the same message, and ask the same permission.
- **A caller can read the rules first.** Each operation has a schema a client or an agent reads before it calls, and an operation can run without writing, to say what would change or be refused.
- **An extension reaches every way in.** A module adds its key to the description, and it is in the Tool API tool, the HTTP endpoint and Drush, and in the form once it is generated.
- **There is less to write.** A module with a description does not write each way in by hand, and can let the form be generated.

## Why in core

The data most modules act on is core's: content types, fields, blocks, site settings. In a contributed module, someone other than the owner has to describe it. The proof of concept supplies its own resource for content types because core has none, and a second module doing the same would describe them again. Described in core, each has one description, kept by the maintainers of the code it describes, that contributed modules can extend.

It also has to be something modules can rely on. A module can drop a hand-written form or a Tool API tool only if the description that replaces it is there on every site.

## Questions readers bring

- **[Why not Tool API?](not-tool-api.md)** Tool API has a role in this. Surface takes its idea one step further.
- **[Why not forms from config schema?](not-config-schema-forms.md)** Config schema says what is stored. A form says what someone may do. And why one more description is the way to stop writing the others by hand.
- **[What it builds on](builds-on.md).** Constraint plugins, JSON Schema, Form API and the rest, as they are, and what could be written once in place of several times.
