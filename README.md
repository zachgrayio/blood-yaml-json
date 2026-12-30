# yaml_json

Encode std.Json values as YAML with the stock Blood YAML emitter.

## Use from another project

With [Blood 0.0.28](https://github.com/anomalyco/blood/releases/tag/v0.0.28), run:

```sh
blood pkg add github:zachgrayio/blood-yaml-json@v0.1.0 --name yaml_json
```

Review any requested dependency grants, then run `blood pkg lock` and commit `package.lock`. The package name is `yaml_json`.

## Development

From this checkout:

```sh
blood pkg fetch --frozen
blood check --frozen
blood test --frozen
```

Encode a `std.Json` value as YAML using Blood's `yaml` package. No FFI or host capabilities. The conversion respects derived JSON field names and omission rules.

```blood
let data = std.json.Value.parse(r#"{"name":"demo","enabled":true}"#)?
let text = yaml_json.encode(data, explicit_start: true, indent: 2)?
```

This is a JSON-to-YAML bridge, not a round-trip editor. The intermediate JSON is parsed as flow YAML with the stock parser limits. Errors and offsets refer to that JSON. Use `yaml` directly to work with a YAML document tree.

## Origin

Independent MIT-licensed package based on the [downstream Blood library](https://github.com/zachgrayio/blood/tree/e0c94ebfd7fcc82690bed354ce370fa3d154cda5/pkg/yaml). Uses the official compiler, not a patched toolchain.
