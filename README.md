<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-json: JSON in, typed values out. Errors that name the field. The picture is of River Ghost, a pale rattlesnake beside a river.">
</p>

<h1 align="center">rattle-json</h1>

<p align="center">
  <b>JSON for <a href="https://github.com/anthropics/rattle">Rattle</a>, read straight into your own types.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-json/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-json/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#an-example">Example</a> · <a href="#what-goes-wrong-and-what-you-hear">Errors</a> · <a href="#reference">Reference</a> · <a href="#try-it">Try it</a>
</p>

Describe your data once, as a struct. From that one description you get a reader, a writer, and a JSON Schema, and a message that names the exact field when something does not fit.

**Building an app?** Start one level up, where more is done for you: [rattle-web](https://github.com/jtrefry/rattle-web) for websites and web apps, or [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) for JSON APIs. They are frameworks for building with AI, where the compiler checks the work, and this library is one of their parts. Use it directly for something of your own.

## An example

```rust
#![dialect(Rust)]
#![never_panics]

use std::io::{stdout, Write};

use json::{from_str, from_value, to_string, to_value, DecodeError, FromJson, ToJson};

#[derive(FromJson, ToJson)]
struct Task {
    title: String,
    done: bool,
    tags: Vec<String>,
}

fn finish(text: &str) -> Result<String, DecodeError> {
    let mut task: Task = from_value(&from_str(text)?)?;
    task.done = true;
    Ok(to_string(&to_value(&task))?)
}

fn main() {
    for text in [
        r#"{"title":"pack water","done":false,"tags":["hike"]}"#,
        r#"{"title":"pack water","done":false,"tags":["hike",7]}"#,
        r#"{"title":"pack water","dome":false,"tags":[]}"#,
    ] {
        let line = match finish(text) {
            Ok(text) => text,
            Err(error) => format!("refused: {error}"),
        };
        let _ = stdout().write_all(format!("{line}\n").as_bytes());
    }
}
```

It prints:

```text
{"title":"pack water","done":true,"tags":["hike"]}
refused: $.tags[1]: expected a string
refused: $.dome: unknown field
```

CI builds this program on every change, and the compiler proves that it cannot panic.

## What goes wrong, and what you hear

Reading is strict, so mistakes show up where they are made:

| The JSON has | What happens |
|---|---|
| A misspelled field | Refused by name. It is not quietly ignored |
| The same field twice | Refused |
| A required field missing | Refused by name. Only an `Option` may be left out |
| The wrong type, deep inside | The path says where: `$.tags[1]: expected a string` |
| A number that does not fit the type | Refused. It is never cut down to size |
| Something that is not JSON | A short reason |

## Reference

The public names follow the Rust [`serde_json`](https://docs.rs/serde_json) crate where they fit.

| Take | To get |
|---|---|
| `from_str`, `from_slice` | A `Value` from text or bytes |
| `from_value::<T>` | Your own type from a `Value`, or a `DecodeError` with the path |
| `to_value`, then `to_string` or `to_vec` | JSON from your own type |
| `Value`, `Number`, `Map` | JSON of any shape. `get`, `as_str`, `as_bool`, and `as_i64` read it |
| `Dict<String, T>` | An object whose keys are data |

`FromJson` and `ToJson` cover `Value`, `bool`, `String`, integers, `f64`, `Option<T>`, `Vec<T>`, and tuples, which are arrays of their length. Derive them for a struct with named fields, an enum of plain names, or an enum of structs. For generic types and tuple structs, implement them by hand with `field`, `expect_fields`, and `variant_name`.

An `Option` that is `None` is written as `null`. A field named by a keyword is written `r#type`, and is `type` in the JSON. `self` has no such form in Rattle: write `self_`.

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

## See it in a live game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Every move a player makes, and every update they get back, is JSON that this library reads and writes. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Try it

Rattle builds on x86-64 Linux. You need `git`, `curl`, and [Bazelisk](https://github.com/bazelbuild/bazelisk) installed as `bazel`. The compiler and the libraries sit side by side in one folder:

```sh
mkdir rattle-dev && cd rattle-dev
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
git clone https://github.com/jtrefry/rattle-json

# A prebuilt compiler, so you need not bootstrap it
mkdir -p rattle/rattle/build
curl -fsSL -o rattle/rattle/build/rattle https://github.com/jtrefry/rattle-tiny-api/releases/download/rattle-3237c14/rattle
echo "f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle" | sha256sum -c
chmod +x rattle/rattle/build/rattle
```

Then run the program above:

```sh
cd rattle-json && bazel run //:task
```

The first build also checks the proofs of the standard library, which takes 10 minutes or more. Later builds reuse them.

## Use it in your app

Add this to `MODULE.bazel`, and `@rattle_json//:json` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_json")
local_path_override(
    module_name = "rattle_json",
    path = "../rattle-json",
)
```

Rattle has no package registry, so an app names the folder of each library it uses.

## Read this before you ship

- **Rattle is a research preview.** Anthropic says it is not security audited and should not be used in production. The same goes for this library.
- **What is proved:** memory safety, and that no function here can panic, whatever it is given. The rest is tested, not proved. Rattle's [threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) says what its proofs rest on.
- **Running out of memory** still ends the process.

## The family

| Repo | What it is |
|---|---|
| [rattle-web](https://github.com/jtrefry/rattle-web) | Websites and web apps: pages, sign-in, sessions, assets |
| [rattle-tiny-api](https://github.com/jtrefry/rattle-tiny-api) | JSON APIs: keys, a store, OpenAPI |
| [rattle-axum](https://github.com/jtrefry/rattle-axum) | The routes, extractors, WebSockets, and server under both |
| [rattle-http](https://github.com/jtrefry/rattle-http), [rattle-json](https://github.com/jtrefry/rattle-json), [rattle-crypto](https://github.com/jtrefry/rattle-crypto), [rattle-postgres](https://github.com/jtrefry/rattle-postgres), [rattle-gzip](https://github.com/jtrefry/rattle-gzip) | The parts, each usable alone |
| [rattle-trail](https://github.com/jtrefry/rattle-trail) | The showcase: a multiplayer 3D game. [Play it now](https://rattletrail.com) |

To work on this library, start with [AGENTS.md](AGENTS.md), and test with `bazel test //...`. The [architecture](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/README.md) and [coding patterns](https://github.com/jtrefry/rattle-tiny-api/blob/main/docs/architecture/patterns.md) are shared by the whole family.

The snake at the top is River Ghost, one of the rare ones to be found in [Rattle Trail](https://github.com/jtrefry/rattle-trail).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
