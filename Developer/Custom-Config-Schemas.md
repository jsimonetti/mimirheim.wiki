# Developer Guide: Writing a Custom Config-Editor Schema

This page is for anyone building a third-party mimirheim helper who wants
its configuration to show up as a proper form in **config-editor**, mimirheim's
web-based configuration UI, instead of asking users to hand-edit a YAML file
with no validation or guidance.

You do not need to read mimirheim's source code to follow this page. You do
need a helper that reads its own config from a YAML file, and a package name
users install to enable it.

---

## 1. What a schema file is, and where it goes

A config-editor schema file is a single JSON document, using the file
extension `.schema.json`. The part of the filename before `.schema.json` is
called the entry's **id** and must match `^[a-z0-9][a-z0-9-]*$` (lowercase
letters, digits, and hyphens, starting with a letter or digit) — for example
`solaredge.schema.json` has id `solaredge`.

Drop your file in `<config_dir>/schemas/` — the same directory
`config-editor.yaml` points `config_dir` at, normally `/config` in a
container. config-editor scans that directory on startup and again whenever
`POST /api/reload` is called (there is a reload button in the UI), alongside
its own bundled schemas. There is nothing else to register or configure —
the file's presence is the whole mechanism.

The document must be a valid [JSON Schema](https://json-schema.org/), draft
2020-12 — specifically, the dialect Python's Pydantic library produces via
`model_json_schema()`, since that is what generates mimirheim's own bundled
schemas. If you hand-write yours instead of generating it from a Pydantic
model, that is fine; just keep to plain JSON Schema keywords (`type`,
`properties`, `required`, `enum`, `$ref`, `$defs`, and so on) plus the
handful of extra keywords this page documents.

The document's root must have `"type": "object"` and should set
`"additionalProperties": false` (mimirheim's own convention is
"unknown keys are always rejected, never silently ignored"). The root must
also carry an `x-mimirheim` envelope — that is the entire subject of the
next section.

---

## 2. The `x-mimirheim` envelope

Every schema file's root object must carry an `x-mimirheim` key. This is the
one piece of vocabulary that is specific to mimirheim rather than generic
JSON Schema — it tells config-editor which YAML file your schema edits, how
to group it in the navigation rail, and how to validate it. It has nothing
to do with what your form looks like; that is a separate concern (§3 below).

```json
"x-mimirheim": {
  "file": "solaredge.yaml",
  "category": "pv",
  "order": 0,
  "python_package": "solaredge",
  "python_model": null,
  "exclusive_group": null,
  "required": false,
  "docs_url": null
}
```

| Key | Type | Required | Meaning |
|---|---|---|---|
| `file` | string | yes | The YAML filename this schema edits, e.g. `"solaredge.yaml"`. Must match `^[a-z0-9][a-z0-9_-]*\.yaml$`, must be a bare filename with no path separator, and must not be `"config-editor.yaml"` (config-editor never edits its own live configuration). |
| `category` | string | yes | One of `core`, `prices`, `pv`, `baseload`, `scheduling`, `reporting`, `other`. Any other value is rejected. Controls where your entry appears in the nav rail. |
| `order` | integer | no (default `0`) | Sort key within `category`, lower first. |
| `python_package` | string | yes | The importable package name that determines whether your helper is installed. config-editor never imports it to discover the schema — it only checks importability to decide whether to show an "installed" indicator. |
| `python_model` | string | no | **Bundled schemas only.** A `"module.path:ClassName"` dotted path to a Pydantic model used for a second validation pass. Set on a drop-in schema, it is silently ignored (with a logged warning) — see §4 below for why. |
| `exclusive_group` | string or null | no (default `null`) | Entries sharing a group name are mutually exclusive: enabling one deletes every other member's YAML file as part of the same save. Leave this `null` unless your helper genuinely cannot coexist with another entry. |
| `required` | boolean | no (default `false`) | Leave this `false`. `true` is reserved for `mimirheim.yaml` itself. |
| `docs_url` | string or null | no | An `https://` URL to your helper's own documentation, shown as a link in the UI. `null` if you have none. |

Every key in that table is the complete list config-editor understands — an
unknown key inside `x-mimirheim` is rejected, not silently ignored.

---

## 3. Field vocabulary: making your form actually useful

Beyond `x-mimirheim`, config-editor uses standard JSON Schema for field
definitions, plus a small set of extra keywords from the vendored form
library (Jedison) that this section covers. There is no mimirheim-specific
field-level vocabulary — everything below is generic Jedison configuration.

### Titles

Use the standard JSON Schema `title` keyword on every field. Without it, the
form falls back to the raw property name.

```json
"api_key": {
  "type": "string",
  "title": "API key",
  "description": "SolarEdge monitoring API key for this site."
}
```

### Basic vs. advanced grouping

Put `"x-format": "categories-vertical"` and
`"x-categoryOrder": ["Basic", "Advanced"]` on the enclosing object. Every
field with no `x-category` lands in "Basic"; a field you want tucked away
under "Advanced" sets `"x-category": "Advanced"` on itself:

```json
{
  "type": "object",
  "x-format": "categories-vertical",
  "x-categoryOrder": ["Basic", "Advanced"],
  "properties": {
    "site_id": { "type": "integer", "title": "SolarEdge site ID" },
    "poll_interval_s": {
      "type": "integer",
      "title": "Poll interval (seconds)",
      "default": 300,
      "x-category": "Advanced"
    }
  }
}
```

### Referencing mimirheim's own data: `context`

Every entry except `mimirheim.yaml` itself is given a read-only `context`
subtree, built from the last successfully loaded `mimirheim.yaml`:

```json
{
  "context": {
    "mqtt_topic_prefix": "mimir",
    "pv_arrays": { "roof_south": {...}, "roof_east": {...} },
    "static_loads": { "fridge": {...} }
  }
}
```

You never write this into your schema by hand — config-editor injects it
automatically. You reference it from your own fields with `x-enumSource` or
`x-watch`, both covered below. Because `context` is a snapshot taken when
your entry's tab is opened, a rename made in `mimirheim.yaml` while your
helper's tab is already open only appears after that tab is reloaded.

### Picking one of mimirheim's named entries: `x-enumSource`

If your helper's config needs to reference one of mimirheim's `pv_arrays`
or `static_loads` by name — "which array does this inverter report for" —
point `x-enumSource` at the relevant `context` path. No further
configuration is needed; it resolves to a native dropdown listing the map's
keys, and updates live if `pv_arrays` changes:

```json
"pv_array": {
  "anyOf": [{ "type": "string" }, { "type": "null" }],
  "default": null,
  "title": "mimirheim PV array",
  "x-enumSource": "#/context/pv_arrays"
}
```

Do **not** also set `x-format` on a field like this — the default resolution
for `x-enumSource` is already the dropdown you want; `x-format: "radios"` is
available but not the default and rarely what you want here.

### Auto-derived topics that need the entry's own key: `mimir-topic-placeholder`

A common shape for a helper config is an MQTT topic that is auto-derived
unless the user overrides it, and the derivation needs to know the entry's
own key inside a named map — e.g. an inverter named `roof_south` gets a
default output topic like `mimir/input/pv/roof_south/solaredge`. Standard
Jedison templating (`x-watch`/`x-template`, next section) cannot reach an
item's own map key, so use the `mimir-topic-placeholder` custom editor
instead:

```json
"output_topic": {
  "anyOf": [{ "type": "string" }, { "type": "null" }],
  "default": null,
  "title": "Output topic",
  "description": "Defaults to '{mqtt_topic_prefix}/input/pv/{inverter_key}/solaredge' when not set.",
  "x-category": "Advanced",
  "x-format": "mimir-topic-placeholder"
}
```

This only changes what the input's *placeholder text* shows — it never
calls `setValue()` on your behalf. Keep the field's actual value `null` to
mean "let the helper derive this at runtime," exactly as your own Python
validator should already expect. Do not use `x-template` for a field like
this one.

### Auto-derived values with no per-entry key: `x-watch` + `x-template`

For the rarer case where a value should auto-fill from `context` and needs
no per-entry key component, use `x-watch` (a map of template variable name
to a document-absolute path) plus `x-template` (Mustache `{{ }}` syntax,
with an optional `{{ expr || 'default' }}` fallback):

```json
"status_topic": {
  "anyOf": [{ "type": "string" }, { "type": "null" }],
  "default": null,
  "title": "Status topic",
  "x-category": "Advanced",
  "x-watch": { "prefix": "#/context/mqtt_topic_prefix" },
  "x-template": "{{ prefix.value || 'mimir' }}/input/solaredge/status"
}
```

`x-watch` targets must start with `#/` and be absolute from the document
root (`#/context/mqtt_topic_prefix`, not a relative path) — a relative path
silently resolves to nothing.

---

## 4. Validation: what you get, and what you do not

config-editor validates every submitted config twice:

1. **In the browser, live**, as the user types — this is the same
   dereferenced JSON Schema you wrote, checked by the form library. It is
   there for immediate feedback, not as a security boundary.
2. **On the server, at save time** — the submitted config is validated
   against your JSON Schema with Python's `jsonschema` library. This runs
   for every entry, bundled or drop-in, and is a real trust boundary.

Bundled schemas (the ones shipped inside mimirheim itself) get a *third*
pass: their `x-mimirheim.python_model` names a Pydantic model that is
imported and used to re-validate the submitted config, catching cross-field
and custom-validator checks JSON Schema cannot express.

**Your drop-in schema does not get that third pass, ever, on purpose.**
Setting `x-mimirheim.python_model` on a drop-in schema is not an error — the
schema still loads — but the value is ignored, with a warning logged, and
nothing is imported. Importing a Python dotted path named inside a
user-supplied file would be arbitrary code execution; config-editor will
never do that for a file it did not ship itself. Structural (JSON Schema)
validation is the ceiling for a drop-in's server-side checks. If your helper
needs a cross-field invariant enforced (e.g. "field A and field B must not
both be set"), express as much of it as JSON Schema allows (`oneOf`,
`dependentRequired`, and similar), and enforce the rest yourself when your
helper daemon actually loads the YAML file at startup.

---

## 5. Iterating: `--validate-schemas` and the preview endpoint

You do not need to run the whole config-editor server, open a browser, and
click around to find out whether your schema file is well-formed.

### Validate without starting the server

```bash
uv run python -m config_editor --validate-schemas --config-dir /config
```

This runs the exact same discovery and validation code the running server
uses — not a reimplementation — against every bundled schema plus every
`*.schema.json` file in `<config-dir>/schemas/`. It prints one line per
schema file and exits non-zero if anything was rejected:

```
OK mimirheim
OK nordpool
OK solaredge
REJECTED broken-example.schema.json: x-mimirheim is missing; every mimirheim helper schema must declare an x-mimirheim envelope (SPEC.md §3).
```

Every rejection reason names the offending file and key, and never contains
an absolute filesystem path — it is meant to be actionable on its own.

### Preview a save before it happens

Once your schema loads cleanly, open config-editor in a browser, fill in
your helper's form, and click **Save**. Before anything is written,
config-editor calls its own preview endpoint internally and shows you a
diff of every file the save would touch — including any key your form
submission would delete from the file (this happens because a save writes
exactly what was submitted; a field left blank in the form is not "reverted
to a default," it is removed from the YAML entirely). Confirm to actually
write the files, or cancel to leave everything on disk untouched.

There is also a standalone **Preview** button if you want to see that diff
without going through the save confirmation flow.

---

## 6. Troubleshooting

If `--validate-schemas` rejects your file, the printed reason names the
exact problem. A few common ones:

- **`x-mimirheim is missing`** — you forgot the envelope entirely (§2
  above). See `examples/schemas/broken-example.schema.json.txt` in the
  config-editor package for a minimal file that triggers exactly this.
- **`x-mimirheim.file ... does not match the required pattern`** — the
  filename must be lowercase, end in `.yaml`, and contain no path
  separator.
- **`id ... collides with a bundled schema`** — you chose a filename stem
  that is already used by one of mimirheim's own bundled helpers. Rename
  your file.
- **`contains a non-local $ref`** — every `$ref` in your schema must point
  inside the same document (`"#/$defs/..."`). config-editor never fetches
  a schema over the network, by design.

If your file loads but the form does not behave as you expect, re-read §3
above — most surprises come from mixing up `x-enumSource` (pick one of
mimirheim's existing named entries) with `mimir-topic-placeholder`
(auto-derive a topic string using your own entry's map key), or from using
`x-template` where `mimir-topic-placeholder` was needed instead.

---

## 7. Complete worked example

`examples/schemas/solaredge.schema.json` (shipped in the config-editor
package) is a complete, valid drop-in schema exercising everything on this
page: a named map of device objects (`inverters`), a plain enum
(`mode`), basic/advanced grouping, an `x-enumSource` cross-reference into
`context.pv_arrays`, and the `mimir-topic-placeholder` custom editor. It
passes `--validate-schemas` and is checked by a test so it cannot silently
rot. Reproduced here in full:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$defs": {
    "MqttConfig": {
      "type": "object",
      "additionalProperties": false,
      "title": "MqttConfig",
      "description": "MQTT broker connection parameters.",
      "properties": {
        "host": {
          "type": "string",
          "title": "Broker host",
          "description": "Broker hostname or IP address."
        },
        "port": {
          "type": "integer",
          "title": "Broker port",
          "description": "Broker TCP port.",
          "default": 1883,
          "minimum": 1,
          "maximum": 65535,
          "x-category": "Advanced"
        }
      },
      "required": ["host"],
      "x-format": "categories-vertical",
      "x-categoryOrder": ["Basic", "Advanced"]
    },
    "InverterConfig": {
      "type": "object",
      "additionalProperties": false,
      "title": "InverterConfig",
      "description": "Configuration for one SolarEdge inverter reporting to the SolarEdge monitoring API.",
      "properties": {
        "site_id": {
          "type": "integer",
          "title": "SolarEdge site ID",
          "description": "The site ID assigned by the SolarEdge monitoring portal."
        },
        "api_key": {
          "type": "string",
          "title": "API key",
          "description": "SolarEdge monitoring API key for this site."
        },
        "mode": {
          "type": "string",
          "title": "Inverter phase mode",
          "description": "Electrical phase configuration of the inverter.",
          "enum": ["single-phase", "three-phase"],
          "default": "single-phase"
        },
        "pv_array": {
          "anyOf": [{ "type": "string" }, { "type": "null" }],
          "default": null,
          "title": "mimirheim PV array",
          "description": "Which mimirheim pv_arrays entry this inverter's production maps to.",
          "x-enumSource": "#/context/pv_arrays"
        },
        "output_topic": {
          "anyOf": [{ "type": "string" }, { "type": "null" }],
          "default": null,
          "title": "Output topic",
          "description": "MQTT topic for the retained production payload. Defaults to '{mqtt_topic_prefix}/input/pv/{inverter_key}/solaredge' when not set.",
          "x-category": "Advanced",
          "x-format": "mimir-topic-placeholder"
        },
        "poll_interval_s": {
          "type": "integer",
          "title": "Poll interval (seconds)",
          "description": "How often to poll the SolarEdge monitoring API for this inverter.",
          "default": 300,
          "minimum": 30,
          "x-category": "Advanced"
        },
        "verify_ssl": {
          "type": "boolean",
          "title": "Verify SSL",
          "description": "Verify the SolarEdge API's TLS certificate.",
          "default": true,
          "x-category": "Advanced"
        }
      },
      "required": ["site_id", "api_key"],
      "x-format": "categories-vertical",
      "x-categoryOrder": ["Basic", "Advanced"]
    }
  },
  "type": "object",
  "additionalProperties": false,
  "title": "SolarEdgeConfig",
  "description": "Root configuration for a third-party SolarEdge monitoring helper. Worked example for SPEC.md's drop-in schema vocabulary (plan 70): a named map of device objects (inverters), a plain enum (mode), x-category-based advanced grouping, an x-enumSource cross-reference into context.pv_arrays, and the mimir-topic-placeholder custom editor.",
  "properties": {
    "mqtt": {
      "$ref": "#/$defs/MqttConfig",
      "title": "MQTT",
      "description": "MQTT broker connection settings."
    },
    "inverters": {
      "type": "object",
      "title": "Inverters",
      "description": "Map of inverter name to its SolarEdge monitoring configuration.",
      "additionalProperties": { "$ref": "#/$defs/InverterConfig" }
    }
  },
  "required": ["mqtt", "inverters"],
  "x-format": "categories-vertical",
  "x-categoryOrder": ["Basic", "Advanced"],
  "x-mimirheim": {
    "file": "solaredge.yaml",
    "category": "pv",
    "order": 0,
    "python_package": "solaredge",
    "python_model": null,
    "exclusive_group": null,
    "required": false,
    "docs_url": null
  }
}
```

Copy it into `<config_dir>/schemas/`, run `--validate-schemas`, and open
config-editor to see it rendered.
