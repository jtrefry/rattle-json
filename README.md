<p align="center">
  <img src="docs/brand/banner.jpg" width="100%" alt="rattle-framework-json: JSON in, typed values out. Errors that name the field. The picture is of River Ghost, a pale rattlesnake beside a river.">
</p>

<h1 align="center">rattle-framework-json</h1>

<p align="center">
  <b>Turns JSON into your own <a href="https://github.com/anthropics/rattle">Rattle</a> types, and back.</b>
</p>

<p align="center">
  <a href="https://github.com/jtrefry/rattle-framework-json/actions/workflows/test.yml"><img src="https://github.com/jtrefry/rattle-framework-json/actions/workflows/test.yml/badge.svg?branch=main" alt="Tests"></a>
  <img src="https://img.shields.io/badge/never_panics-proved-12a071" alt="Never panics: proved">
  <img src="https://img.shields.io/badge/status-research_preview-orange" alt="Status: research preview">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
</p>

<p align="center">
  <a href="#the-design">The design</a> · <a href="#an-example">Example</a> · <a href="#what-is-included">What is included</a> · <a href="#add-it-to-your-app">Add it to your app</a> · <a href="https://github.com/jtrefry/rattle-framework">All libraries</a>
</p>

## The design

You describe your data as a normal type, and add `FromJson` and `ToJson` to its `#[derive]` line. The library then writes the code that turns JSON into that type, and the type into JSON.

Reading is strict. If the JSON does not match your type exactly, you get an error that says where the problem is.

**Building an app?** Start with a framework: [rattle-framework-web](https://github.com/jtrefry/rattle-framework-web) for websites, or [rattle-framework-api](https://github.com/jtrefry/rattle-framework-api) for JSON APIs. This library is one of the parts they are built from, and you can also use it on its own.

## Why it is built this way

Most data that enters an app is JSON from a browser or another program, and you cannot trust it. Checking every field by hand is slow, and it is easy to forget one. With a type, the check is always there.

It is strict because small mistakes are otherwise hard to find. If someone sends `dome` instead of `done`, many libraries ignore the unknown field, and nobody notices. This one refuses it and names the field.

## An example

This program marks a task as done. The second and third inputs contain mistakes.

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

## What is included

| Name | What it does |
|---|---|
| `from_str`, `from_slice` | Reads text or bytes into a `Value`, which can hold any JSON |
| `from_value::<T>` | Turns a `Value` into your own type. The error says where the problem is |
| `to_value`, then `to_string` or `to_vec` | Turns your own type into JSON |
| `Value`, `Number`, `Map` | JSON of any shape. Read it with `get`, `as_str`, `as_bool` and `as_i64` |
| `Dict<String, T>` | An object whose keys are data, such as names of players |
| `FromJson`, `ToJson`, `Schema` | The traits that `#[derive]` implements for your types |

The names follow Rust's [`serde_json`](https://docs.rs/serde_json) where possible.

## What happens when the JSON is wrong

| Problem | What you get |
|---|---|
| A misspelled field | An error with the field's name |
| The same field twice | An error |
| A required field is missing | An error with the field's name. Only an `Option` can be left out |
| The wrong type, even deep inside | An error with its position, such as `$.tags[1]: expected a string` |
| A number that does not fit the type | An error. The number is never cut down to fit |
| Text that is not JSON | An error with a short reason |

## Which types you can use

- `bool`, `String`, whole numbers, `f64`, `Option<T>`, `Vec<T>`, tuples (as JSON arrays) and `Value`
- Your own structs with named fields, enums of plain names, and enums of structs
- For generic types and tuple structs, `#[derive]` does not work. Implement the traits yourself, with the help of `field`, `expect_fields` and `variant_name`

An `Option` that is `None` is written as `null`. If a field's name is a Rust keyword, write it as `r#type`, and it is `type` in the JSON. The only exception is `self`, which has to be `self_`.

## Messages of several kinds

Use an enum of structs when one connection carries different kinds of messages. The JSON has a field named `type` that says which kind it is. Use `Nothing` for a message without any data.

```rust
#[derive(FromJson, ToJson, Schema)]
#[allow(non_camel_case_types)]
enum ToServer {
    say(Say),       // {"type":"say","text":"hello"}
    leave(Nothing), // {"type":"leave"}
}
```

## Schemas

A JSON Schema is a description of your type that other programs can read. OpenAPI documents use it, for example. Add `Schema` to the `#[derive]` line to generate it:

```rust
#[derive(FromJson, Schema)]
/// A thing to do.
struct NewTask {
    /// What to do.
    title: String,
    note: Option<String>,
}
```

- Your comments become the descriptions. Write the comment for the type itself **below** the `#[derive]` line, because the compiler does not show `#[derive]` a comment that is above it.
- `T::schema(&mut types)` returns a reference to the schema, and `Types::to_map` returns all the schemas that were collected.
- `types.check(&schema, &value)` is useful in tests. It tells you how a piece of JSON differs from the schema, such as `$.steps[2]: missing title`.

## Add it to your app

If you created your app with [rattle-framework](https://github.com/jtrefry/rattle-framework/blob/main/docs/start.md), run this in the app's folder:

```sh
python3 libs/rattle-framework/scripts/app.py add json
```

It also adds any other libraries that this one needs.

If you set up your app by hand, add this to `MODULE.bazel`, and add `@rattle_framework_json//:json` to the `deps` in `BUILD.bazel`:

```
bazel_dep(name = "rattle_framework_json")
local_path_override(
    module_name = "rattle_framework_json",
    path = "../rattle-framework-json",
)
```

Rattle does not have a package registry yet, so your app has to list the folder of every library it uses.

## Run the example yourself

You need x86-64 Linux, `git`, `curl`, and [Bazelisk](https://github.com/bazelbuild/bazelisk) installed as `bazel`. Put the compiler and the libraries next to each other in one folder:

```sh
mkdir rattle-dev && cd rattle-dev
git clone https://github.com/anthropics/rattle
git -C rattle checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
git clone https://github.com/jtrefry/rattle-framework-json

# Download the compiler, so that you do not have to build it
mkdir -p rattle/rattle/build
curl -fsSL -o rattle/rattle/build/rattle https://github.com/jtrefry/rattle-framework-api/releases/download/rattle-3237c14/rattle
echo "f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0  rattle/rattle/build/rattle" | sha256sum -c
chmod +x rattle/rattle/build/rattle
```

Then run the program above:

```sh
cd rattle-framework-json
bazel run //:task
```

The first build takes 10 minutes or more, because it also checks the proofs of Rattle's own library. Later builds are much faster.

## See it in a real game

[![A hiker on a forest path at a coiled golden rattlesnake, with a red ring that shows how far it can bite.](https://raw.githubusercontent.com/jtrefry/rattle-trail/main/docs/images/trail.jpg)](https://rattletrail.com)

**[Play Rattle Trail now](https://rattletrail.com)**, free in your browser. It is a multiplayer 3D game, and the showcase for the whole family. Every move a player makes, and every update they get back, is JSON that this library reads and writes. The [game's code](https://github.com/jtrefry/rattle-trail) is open too.

## Before you use it in production

- **Rattle is a research preview.** Anthropic says that it has not been security audited and should not be used in production. The same is true of this library.
- **Know what the proof covers.** The compiler proves that this library is memory safe and can never panic. It does not prove that the library does the right thing. We use tests for that. [Rattle's threat model](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md) explains what the proofs assume.
- **Running out of memory** still stops the program.

## More

This is one of the small libraries that make up [rattle-framework](https://github.com/jtrefry/rattle-framework). Its documentation explains [the goals](https://github.com/jtrefry/rattle-framework/blob/main/docs/goals.md), [how the libraries fit together](https://github.com/jtrefry/rattle-framework/blob/main/docs/dependencies.md), and [every feature you can use today](https://github.com/jtrefry/rattle-framework/blob/main/docs/features.md).

To work on this library, start with [AGENTS.md](AGENTS.md). Run the tests with `bazel test //...` on x86-64 Linux.

The snake at the top is River Ghost, one of the rare ones to be found in [Rattle Trail](https://github.com/jtrefry/rattle-trail).

MIT License. See [LICENSE](LICENSE). An independent project, not affiliated with Anthropic.
