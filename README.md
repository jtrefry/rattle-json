# rattle-json

JSON parse and write for [Rattle](https://github.com/anthropics/rattle).

**Building an app?** This is one of the parts. Start with [Rattle Web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs: frameworks for building with AI, where the compiler checks the work.

This library is part of [Rattle Tiny API](https://github.com/jtrefry/rattle-tiny-api). Goals, architecture, and coding patterns live in that repository:

- [Architecture](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/README.md)
- [Coding patterns](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/patterns.md)
- [Library plan](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/plans/libraries.md)

The public names follow the Rust [`serde_json`](https://docs.rs/serde_json) crate where they fit. Encoding is explicit.

## Public API

This slice parses and writes objects, arrays, strings, numbers, `true`, `false`, and `null`:

- `Value`, `Number`, and `Map`
- `from_str` and `from_slice`
- `to_string` and `to_vec`
- `Error` with a short reason

`Value::get`, `Value::as_bool`, and `Value::as_str` read common fields.

### Typed values

- `FromJson` and `ToJson`, implemented for `Value`, `bool`, `String`, integers, `f64`, `Option<T>`, and `Vec<T>`
- `from_value` and `to_value`, named after `serde_json`
- `#[derive(FromJson, ToJson)]` for structs with named fields and for enums of unit variants
- `DecodeError`, whose path names the failing field, such as `$.tags[1]: expected a string`
- `field`, `expect_fields`, and `variant_name`, the helpers the derives call

```rust
use json::{FromJson, ToJson};

#[derive(FromJson, ToJson)]
struct Task {
    title: String,
    done: bool,
    note: Option<String>,
}

let task: Task = json::from_value(&json::from_str(text)?)?;
let text = json::to_string(&json::to_value(&task))?;
```

Decoding is strict. A struct refuses unknown and repeated keys, so a misspelled field fails instead of being ignored. A required field must be present. An `Option` field may be absent or `null`, and encodes `None` as `null`. A field named by a keyword is written `r#type`, and is `type` in the JSON. `self` has no such form in Rattle: write `self_`. Integers must be whole numbers in range for their type. A unit enum reads and writes its variant name as a string. The derives do not cover generic types, tuple structs, or enums with data: implement `FromJson` and `ToJson` by hand for those.

### Messages

An enum of structs is one JSON object with a field `type` that names the variant, for messages of several kinds. `Nothing` is the struct of a variant that has no fields of its own.

```rust
#[derive(FromJson, ToJson, Schema)]
#[allow(non_camel_case_types)]
enum ToServer {
    say(Say),       // {"type":"say","text":"hello"}
    leave(Nothing), // {"type":"leave"}
}
```

A `Dict<String, T>` is an object whose keys are data, and a tuple is an array of its length.

### Schemas

`#[derive(Schema)]` describes a type as JSON Schema, from the same fields the other derives read. `T::schema(&mut types)` returns a `$ref`, and `Types::to_map` gives every named schema for `components.schemas` in OpenAPI.

```rust
#[derive(FromJson, Schema)]
/// A thing to do.
struct NewTask {
    /// What to do.
    title: String,
    note: Option<String>,
}
```

Doc comments become descriptions. Write the type's own doc comment **below** the `#[derive]`: the compiler hides one above it from derives.

To test JSON that a program writes by hand, `types.check(&schema, &value)` says what is wrong with it, such as `$.steps[2]: missing title`.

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
