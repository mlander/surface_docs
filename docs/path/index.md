# The path into core

The proof of concept works from end to end, but core does not take it as one piece. It moves in three steps. Each is reviewed by the maintainers of the subsystem it touches, needs only the steps before it, and pays off on its own.

## The sequence

1. **Portable Schema** ([Structures](../concepts/structures.md), [Portable Schema](../concepts/portable-schema.md)). The builder a module declares its keys with, and the validators that check values against them. Where a module has no Portable Schema definitions of its own, they are filled in by reading what it has: config schema, field definitions or a JSON Schema document. A module describes the data it owns once, and PHP and JavaScript check it by the same rules.
2. **Operations for simple config** ([Resources and operations](../concepts/resources-operations.md)). A config object gets named operations beside its form(s), each with a permission, and a write through one is validated. Each serves one document of what it accepts, never stricter than the validation that judges the write. From it come a Tool API tool, an HTTP endpoint with its OpenAPI description, and a Drush command, all with one set of checks. Another module can narrow an operation's rules with [an alter](../concepts/structures.md#another-module), which reaches every way in, and can add keys where core has a place to store them ([below](#at-the-same-time)).
3. **Generated forms, when wanted** ([Forms](../concepts/resources-operations.md#forms)). A form drawn from the same description, which a module adopts at its own pace. The hand-written form can then go.

Nothing asks Form API to change before step 3.

## At the same time

**Groundwork in core** ([Groundwork](groundwork.md)). Core's data definitions learn to state a default, examples, labels for choices, and rules that depend on another key, such as a price that is required only when pricing is "paid". These changes can land now, alongside the steps. A module that changes nothing is still read from its config schema and field definitions, so the more those can state, the more it offers without any work of its own. A declared key states all of these already, so the two do not wait for each other.

**A place in simple config for another module's keys.** A key an alter adds to a config entity is stored in the third-party settings core already gives it. Simple config has no such place, so a module that extends it keeps a config object of its own. A small change to core would give it one, and no step waits for it.

## How a step moves

Each step is prototyped in the proof of concept, extracted as a change to one core subsystem, tried on real core and contributed modules, filed as a core issue that stands on its own, and reviewed by that subsystem's maintainers. What review changes goes back into the proof of concept.

None of the three steps is drafted as a core issue yet. Three groundwork issues are open in core's queue, and the rest of the groundwork is drafted in the proof of concept's [core gaps](https://git.drupalcode.org/project/surface/-/blob/b6564983/docs/core-gaps.md#the-order), which still lists it as the first of five steps.

## What stays out

Staged edits, a React client and a code generator stay in the proof of concept and are not proposed now ([Stays in the proof of concept](stays-in-poc.md)).

!!! question "TBD"
    HTTP endpoints and their OpenAPI document are assumed throughout; where they live is [open](../open/later.md).

The proof of concept shows that a settings object's rules can be stated once and that every way in can be held to them. It does not show that this order is the only one, or that its PHP API is the one core should adopt. Whether each fits a minor release is checked on [Release fit](release-fit.md).

!!! question "TBD"
    Where the pieces land in core, and under which names, is an [open question](../open/index.md#where-the-parts-land). Step 1 also depends on which schema language core adopts, and on its license ([open question](../open/index.md#schema-language)).
