# blood-yaml-json

Encode any `std.Json` value (including `@derive(std.Json)` structs and `std.json.Value`) as clean YAML using stock [Blood](https://github.com/anomalyco/blood) `0.0.28`'s `yaml` emitter.

## What this adds over upstream Blood

Upstream Blood `0.0.28` provides `std.json` (which derives JSON serialization with `@std.Json(rename: ...)` and `@std.Json(omit_empty)`) and `pkg/yaml` (which parses and emits `yaml.Doc` trees), but does **not** connect the two: you cannot directly serialize a `@derive(std.Json)` record or `std.json.Value` to YAML without manually constructing a `yaml.Doc`.

`blood-yaml-json` adds a zero-FFI, zero-capability (`caps: []`) bridge (`yaml_json.encode`):

- Serializes any `T: std.Json` via `std.json.encode`, parses the JSON as flow YAML via `yaml.Doc.parse_view_into`, and emits formatted block YAML with `yaml.emit_with_src`.
- Preserves `@std.Json(rename: ...)` wire names and `@std.Json(omit_empty)` field omission automatically.
- Keeps JSON scalar types distinct when emitting YAML (for example, `"true"`, `"null"`, `"42"`, `"---"`, `"!tag"`, and `"*alias"` stay quoted strings rather than becoming YAML booleans, nulls, numbers, tags, or aliases).

## Quick start (Blood 0.0.28)

Install with `blood pkg add` or declare in `package.blood`:

```sh
blood pkg add github:zachgrayio/blood-yaml-json@v0.1.0 --name yaml_json
```

```blood
Package {
    name: "example"
    toolchain: "0.0.28"
    deps: [
        Dep { name: "yaml", source: .Blood }
        Dep { name: "yaml_json", source: .Git { url: "https://github.com/zachgrayio/blood-yaml-json.git", tag: "v0.1.0" } }
    ]
}
```

Save as `example.blood`, then run `blood pkg lock` and `blood test --frozen`:

```blood
namespace example

@derive(std.Json)
priv struct Job {
    @std.Json(rename: "run") priv command: str
    priv enabled: bool
    @std.Json(omit_empty) priv note: Option<str> = .None
}

test "encode a derived JSON struct or dynamic JSON value as YAML" {
    let job = Job { command: "true", enabled: false }
    let yaml_text = yaml_json.encode(job, explicit_start: true, indent: 2)?
    assert yaml_text.starts_with("---\n")
    assert yaml_text.contains("run: \"true\"")
    assert !yaml_text.contains("note:")

    let dynamic = std.json.Value.parse(r#"{"name":"demo","enabled":true}"#)?
    let out = yaml_json.encode(dynamic)?
    assert out.contains("name: demo")
}
```

## API overview

| Symbol | Purpose |
| --- | --- |
| `yaml_json.encode<T: std.Json>(value: T, options: yaml.EmitOptions = yaml.EmitOptions {}) -> str` | Encode `value` as YAML (`fails { yaml.Error }`); accepts `yaml.EmitOptions` fields such as `explicit_start` and `indent`. |

## Scope & limits

- A one-way `std.Json` → YAML bridge, not a comment-preserving or round-trip YAML editor.
- The intermediate JSON document is parsed with Blood's stock `yaml` parser limits; any `yaml.Error` offsets refer to that intermediate JSON text.
- Use Blood's official `yaml` package directly when constructing or manipulating YAML document trees with comments, anchors, or tags.

## Development

```sh
blood pkg fetch
blood check --frozen
blood lint --frozen
blood test --frozen
```

## Origin

Independent MIT-licensed package extracted from the [downstream Blood library](https://github.com/zachgrayio/blood/tree/e0c94ebfd7fcc82690bed354ce370fa3d154cda5/pkg/yaml) to run on stock Blood `0.0.28`.
