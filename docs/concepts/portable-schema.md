---
topic: served-contract
human_reviewed: 2026-11-30
---

# Portable Schema

Portable Schema is how a [structure](structures.md) is written down and served. It is JSON Schema 2020-12, the dialect core's serialization module already writes, plus a small agreed set of extension keywords and fixed rules where the standard leaves a choice. It is a library by fago, with validators in PHP and JavaScript that give the same answers on one set of test fixtures.

## A served contract {#served}

A client that wants to send a valid write should learn the rules before it sends, not by being refused. Today core's serialization module describes what a normalizer outputs, and nothing describes what an operation on a config object or an entity accepts. Each [operation](resources-operations.md) serves a schema of what it accepts, composed from the keys its module declares and the ones that are read. A Tool API tool, a headless form and the OpenAPI document then read the same schema.

<figure class="diagram">
<svg viewBox="0 0 560 266" role="img" aria-label="One Portable Schema document per operation describes the input of a generated form, a Tool API tool, an HTTP endpoint and Drush, and each of them runs the same operation.">
<defs><marker id="dia-doors" viewBox="0 0 8 8" refX="8" refY="4" markerWidth="8" markerHeight="8" orient="auto"><path d="M0 0 8 4 0 8z" class="head"/></marker></defs>
<rect x="1" y="72" width="142" height="122" rx="4" class="accent fill"/>
<text x="15" y="98" class="b" text-anchor="start">Portable Schema</text>
<text x="15" y="122" class="s" text-anchor="start">one schema per</text>
<text x="15" y="139" class="s" text-anchor="start">operation, of the</text>
<text x="15" y="156" class="s" text-anchor="start">input it accepts</text>
<rect x="440" y="72" width="119" height="122" rx="4" class=""/>
<text x="454" y="98" class="b" text-anchor="start">Operation</text>
<text x="454" y="122" class="s" text-anchor="start">permission</text>
<text x="454" y="142" class="s" text-anchor="start">checks</text>
<text x="454" y="162" class="s" text-anchor="start">storage</text>
<rect x="202" y="2" width="180" height="52" rx="4" class=""/>
<text x="214" y="24" class="b" text-anchor="start">Generated form</text>
<text x="214" y="42" class="s" text-anchor="start">the elements it draws</text>
<path d="M143 109 C180 109 162 28 198 28" class="line" marker-end="url(#dia-doors)"/>
<path d="M382 28 C418 28 400 109 436 109" class="line" marker-end="url(#dia-doors)"/>
<rect x="202" y="72" width="180" height="52" rx="4" class=""/>
<text x="214" y="94" class="b" text-anchor="start">Tool API tool</text>
<text x="214" y="112" class="s" text-anchor="start">its input schema</text>
<path d="M143 125 C180 125 162 98 198 98" class="line" marker-end="url(#dia-doors)"/>
<path d="M382 98 C418 98 400 125 436 125" class="line" marker-end="url(#dia-doors)"/>
<rect x="202" y="142" width="180" height="52" rx="4" class=""/>
<text x="214" y="164" class="b" text-anchor="start">HTTP endpoint</text>
<text x="214" y="182" class="s" text-anchor="start">its OpenAPI document</text>
<path d="M143 141 C180 141 162 168 198 168" class="line" marker-end="url(#dia-doors)"/>
<path d="M382 168 C418 168 400 141 436 141" class="line" marker-end="url(#dia-doors)"/>
<rect x="202" y="212" width="180" height="52" rx="4" class=""/>
<text x="214" y="234" class="b" text-anchor="start">Drush</text>
<text x="214" y="252" class="s" text-anchor="start">the input it accepts</text>
<path d="M143 157 C180 157 162 238 198 238" class="line" marker-end="url(#dia-doors)"/>
<path d="M382 238 C418 238 400 157 436 157" class="line" marker-end="url(#dia-doors)"/>
<text x="160" y="24" class="s" text-anchor="middle">describes</text>
<text x="416" y="24" class="s" text-anchor="middle">runs</text>
</svg>
<figcaption>Each way in reads the same schema, and each runs the same operation, with the same permission and checks.</figcaption>
</figure>

As an example, these are two keys in the document for saving core's site information settings, whose PHP is on [Structures](structures.md#declared-in-code). They are plain JSON Schema with one extension keyword, `portable-check`, naming a constraint the server also runs:

```json
"mail": {
  "title": "Email address",
  "description": "The From address in automated emails sent during registration and new password requests, and other notifications. (Use an address ending in your site's domain to help prevent this email being flagged as spam.)",
  "type": "string",
  "format": "email",
  "portable-check": {
    "drupal:Email": {}
  }
},
"page": {
  "title": "Pages",
  "type": "object",
  "properties": {
    "front": {
      "title": "Default front page",
      "description": "Specify a relative URL to display as the front page.",
      "type": "string",
      "pattern": "^/",
      "default": "/user/login",
      "portable-check": {
        "drupal:ValidPath": {}
      }
    },
    "403": {
      "title": "Default 403 (access denied) page",
      "description": "This page is displayed when the requested document is denied to the current user. Leave blank to display a generic \"access denied\" page.",
      "type": ["string", "null"],
      "pattern": "^/",
      "portable-check": {
        "drupal:ValidPath": {}
      }
    },
    "404": {
      "title": "Default 404 (not found) page",
      "description": "This page is displayed when no other content matches the requested document. Leave blank to display a generic \"page not found\" page.",
      "type": ["string", "null"],
      "pattern": "^/",
      "portable-check": {
        "drupal:ValidPath": {}
      }
    }
  },
  "additionalProperties": false,
  "required": ["front"]
}
```

The served contract is never stricter than the validation that judges the write: what validation accepts, the schema accepts. Where a rule cannot be stated as a keyword, the schema stays wider and names the rule for the server to check. Tests run each example's accepted and refused values through validation and through a standard JSON Schema validator.

## Core's constraints in the document {#constraints}

Core's constraint plugins stay. Each lands in the document in one of four ways, so a client knows which checks it can run itself and which only the server runs:

| Kind | Core's constraints | In the document |
|---|---|---|
| Converts to a keyword | Range, Length, Count, NotBlank, Regex, UniqueItems, Choice | `minimum` and `maximum`, `minLength` and `maxLength`, `minItems` and `maxItems`, `pattern`, `uniqueItems`, and `oneOf` with each choice's label. A client checks these itself. |
| A keyword and a server check | Email, Uuid | `format`, with the constraint also named under `portable-check`, since the format admits values the constraint refuses |
| Runs only on the server | `ValidPath`, a reference that must name an existing entity, a check written in code | Named under `portable-check` with its options. The client knows the check exists and the server runs it. |
| Deferred | A list from the site too long to write out, such as the entities to choose from | Left out and marked deferred, with an `x-portable-links` link where a client fetches the list |

Where a keyword says the same as a constraint, such as `maxLength` for `Length` or `pattern` for `Regex`, declare the keyword: any JSON Schema validator runs it, and a `drupal:` check is left for rules only the server can judge.

## Extension keywords

Plain JSON Schema keywords come first. Most of what core's definitions cannot say today has a standard keyword that core's output does not use yet: `maxLength`, `default`, `if`/`then` for a rule between keys, `writeOnly` for a secret. A generic validator reads all of them. A small set needs extension keywords:

| What it is for | Keyword |
|---|---|
| A rule only the server can check, such as a constraint with no standard keyword, and its message | `portable-check`, `x-portable-messages` |
| A group of keys chosen by another key's value | `portable-typeBy` |
| Hints for drawing a form: widget, placeholder, grouping, weight. Written only when a caller asks, so the contract names no widget | `x-portable-ui` |
| Where to ask the server for what the document leaves out, such as an entity lookup | `x-portable-links` |

!!! question "TBD"
    Which dialect core adopts, and how its validators relate to the one core uses for component props, is an [open question](../open/index.md#schema-language).

---

Portable Schema is part of the [foundation](../path/index.md#foundation) of the path into core.
