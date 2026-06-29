# buf rejects legacy-named oneof fields despite `enforce_naming_style = STYLE_LEGACY`

Minimal reproduction showing that [`buf`](https://github.com/bufbuild/buf) does **not**
honor `features.enforce_naming_style = STYLE_LEGACY` when it is set on a `oneof`.

In Edition 2024 the default `enforce_naming_style` is `STYLE2024`, which rejects
field names like `oneof_e_1` with `field name should be snake_case`. Opting into
`STYLE_LEGACY` is supposed to disable that enforcement for the scope it applies to.

buf applies this correctly at **message** scope but ignores it at **oneof** scope.

## Files

- [`proto/oneof_legacy_naming.proto`](proto/oneof_legacy_naming.proto) — **the bug.**
  A `oneof` sets `features.enforce_naming_style = STYLE_LEGACY`, yet buf still
  rejects its legacy-named fields.
- [`proto/message_legacy_naming.proto`](proto/message_legacy_naming.proto) — **control.**
  The same feature at **message** scope; buf accepts it. This shows buf understands
  the feature and only mishandles the oneof case.
- [`buf.yaml`](buf.yaml) — a minimal `v2` buf module.

## Reproduce

```console
$ buf --version
1.71.0

$ buf build
proto/oneof_legacy_naming.proto:26:11:field name should be snake_case
proto/oneof_legacy_naming.proto:27:11:field name should be snake_case
```

`buf build` (which does **not** run any lint rules) fails — so this is buf's
protobuf **compiler** enforcing `STYLE2024` on the oneof fields, not a lint rule
that could simply be disabled.

The control file compiles cleanly on its own:

```console
$ buf build --path proto/message_legacy_naming.proto
$ echo $?
0
```

## Expected

An up-to-date `protoc` accepts the oneof file, because `STYLE_LEGACY` disables
naming-style enforcement for the oneof and its fields:

```console
$ protoc --version
libprotoc 35.1

$ protoc --proto_path=proto -o /dev/null proto/oneof_legacy_naming.proto
$ echo $?
0
```

## Summary

| Scope of `enforce_naming_style = STYLE_LEGACY` | `protoc` | `buf build` |
| --- | --- | --- |
| message (`message_legacy_naming.proto`) | accepts | accepts |
| oneof (`oneof_legacy_naming.proto`) | accepts | **rejects** |

buf should propagate the `oneof`-level `enforce_naming_style` feature to the
fields declared inside that oneof.
