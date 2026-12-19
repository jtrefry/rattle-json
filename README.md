# rattle-json

JSON parse and write for [Rattle](https://github.com/anthropics/rattle).

This library is part of [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api). That app is the guide for goals, architecture, and coding patterns.

The public names follow the Rust [`serde_json`](https://docs.rs/serde_json) crate where they fit. This slice parses and writes objects, arrays, strings, numbers, `true`, `false`, and `null`. Encoding is explicit.

## Clone

Develop on x86-64 Linux. Sibling clones under one parent folder are the local Bazel layout:

```
git clone https://github.com/anthropics/rattle.git
git clone https://github.com/jtrefry/rattle-json.git
git clone https://github.com/jtrefry/rattle-tiny-api.git
```

On the VM those folders live under `/home/j`. `MODULE.bazel` points `rattle` at `../rattle/rattle`.

## Build and test

```
bazel test //:json_test
```

A faster unproved build of the library:

```
bazel build //:json_unproved
```

## Use from another Bazel module

```
bazel_dep(name = "rattle_json")
local_path_override(
    module_name = "rattle_json",
    path = "../rattle-json",
)
```

Then depend on `@rattle_json//:json`.

## Publishing

Rattle has no official crate registry. Publish this library by tagging a GitHub release, such as `v0.1.0`. Consumers depend on that git revision with Bazel. Local builds use the sibling clone.

## License

MIT License. See [LICENSE](LICENSE).
