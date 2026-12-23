# yaml

YAML 1.2, read into a sysl value, bound to [libyaml](https://github.com/yaml/libyaml).

*An independent sysl package for libyaml. It is not affiliated with or endorsed by libyaml's authors or trademark holders.*

```sysl
import sh.sysl.yaml.{parse, describe}

parse(text) match
    Ok(doc) -> print(doc.get("kind").unwrap().as_str().unwrap())
    Err(e) -> print(describe(e))
```

```
dependencies {
  yaml { git = "github.com/sysl-lang/yaml", version = "0.2.0" }
}
```

The coordinate names the package, `yaml`; the module a program imports is `sh.sysl.yaml`.

## Installing libyaml

libyaml is not vendored — it is a hosted C library every platform packages:

```
brew install libyaml
apt install libyaml-dev
pacman -S libyaml
```

That is the whole of it. The manifest declares the library under the name `pkg-config` files it as,
sysl asks `pkg-config` where its headers and link line are, and a build needs no flags:

```
sysl test .
```

**It needed two flags until sysl 0.0.94**, and that is why this package's floor is where it is. A
`pkg_config` key used to be checked by the same rule as a `headers` name, which allowed letters,
digits, `_` and `-` and no dot — and libyaml files as **`yaml-0.1`**, which is not a name this
package chose. So the requirement had to be declared as a header one and every build handed
libyaml's two directories on the command line. Card `0380` gave a `.pc` name a rule of its own.

The name is **quoted** in the manifest because it holds a dot, and an unquoted dot is HOCON's path
separator.

## What it is

A reader. There is no emitter: `parse` takes a document and answers with a `Value`, or with the first
thing wrong with it. Writing YAML properly — block style, chosen quoting, folding, a line width — is
a second package's worth of decisions and nothing here needs it yet.

The tree owns itself: a mapping is a `Buf[Entry]` and a sequence a `Buf[Value]`, with no reference
anywhere, so every walk over a document is an ordinary `match` and nothing has to be dereferenced
first. That is `sysl-lang/json`'s shape and `sysl-lang/toml`'s, deliberately — a program handed a
configuration file should not have to learn a third idiom because it arrived in a third format.

```sysl
enum Value
    Null
    Bool(b: bool)
    Int(n: long, text: string)
    Big(digits: string, text: string)
    Real(x: real, text: string)
    Str(s: string)
    Seq(items: Buf[Value])
    Map(entries: Buf[Entry])

struct Entry
    key: Value
    value: Value
    name: Option[string]
```

**A mapping's key is a `Value`, not a `string`**, which is where this differs from JSON: `? [a, b]`
is a legal key and so is `1`. `get` takes a `string` because that is what a caller almost always has;
`entry(i)` is how the others are reached, and how a mapping is walked in the order it was written.

## Numbers, and the text they were written as

A number has the type and the value the core schema gives it, and beside them **the text the document
has**. `version: 1.10` is the real 1.1, and the version is `1.10`:

```sysl
val version = doc.get("version").unwrap()

version.as_real()        // Some(1.1)
version.number_text()    // Some("1.10")
```

- `Int` is a whole number a `long` holds, and `Big` is one past that, with its value in decimal in
  `digits` whatever base it was written in. That is `sysl-lang/json`'s split. `Real` is a `real`, since
  that is what the schema's float is, infinity and not-a-number included; an exact decimal is made from
  the text.
- **The text takes no part in `==`**: `12` and `0xC` are equal, and so are `1.1` and `1.10`. `1` and `1.0`
  are not, because their types differ.
- A value prints with its text, so nothing it was read from is rewritten.
- `int_of(5)` and `real_of(0.5)` make a number a program has computed.

**`Entry.name` is the key as a string**, exactly as the document has it: `007`, `1.10`, `True` and `~`,
where `key` is the number, the boolean or the null. It is `None` for a key that is a sequence or a
mapping. A program that treats every key as text wants this and not a rendering of `key`. Two different
keys can have one name — a document may hold both `1` and `"1"` — so such a program checks for that.

## Where a value was written

`parse_located` reads the same document into a tree of `Node`s, each with the span of source it was
written in, so a program can point at a value that is well-formed YAML and still wrong:

```sysl
import sh.sysl.parsing.{error, source_of}
import sh.sysl.yaml.{parse_located, Str}

val src = source_of("page.md", text)
val doc = parse_located(src)?
val title = doc.get("title").unwrap()

title.value match
    Str(s) -> println(s)
    _ -> println(error(title.span, "'title' must be a string").render(src))
```

`Node.value` is the ordinary `Value`, `fields` and `items` are its children, and `get`, `at` and `field`
reach into them; `field("title").unwrap().key.span` is where the key is. `Node.text` is a scalar's text
before the schema gave it a type. The shape is `sysl-lang/toml`'s, and `Source`, `Span` and `Diagnostic`
are `sysl-lang/parsing`'s. `parse_all_located` reads a stream of documents, and each has a `_with` form that takes
`Limits`.

A span counts **bytes** of the source and covers:

- a scalar's own text, quotes included, with no blank or comment beside it; a block scalar runs from its
  `|` to its last line with something on it;
- a flow collection from bracket to bracket, and a block collection from its first key or `-` to the end
  of its last value — the root is one of these, rather than the whole file;
- an anchor and a tag with the node they are on;
- an alias's `*name`, while what is inside it keeps the spans of the anchored text;
- for a value that was not written (`a:`), nothing, at the place it would have been.

Front matter is part of a larger file: `parse_located(sub_source(src, span))` reads that part and its
spans are the file's.

`parse` builds none of this and its errors are an `Error`, which `parse_located` turns into a
`Diagnostic`. The two accept the same documents.

## Four decisions, each of which another YAML reader makes differently

**A plain scalar resolves by the YAML 1.2 core schema.** `true` and `false` are booleans; **`yes`,
`no`, `on` and `off` are strings**. A 1.1 tool disagrees, and this is the difference most likely to
be mistaken for a bug — it is also the safer answer, since a document meaning the boolean can write
`true`, while the 1.1 rule leaves no way to write the country code `NO`. Quoting always wins:
`"null"` is the four-letter string, and a literal block is text whatever it holds. An explicit
`!!int`, `!!float`, `!!bool`, `!!str` or `!!null` beats the schema; a tag this package does not know
leaves the value as its text.

**An alias is resolved into the tree, under a budget.** `*name` reads as the value its `&name`
introduced, so a document comes back as a tree rather than a graph and every walk is a plain `match`.
The value is *shared* rather than copied, so the memory is the document's — but the budget is charged
the expanded size, which is what refuses the "billion laughs" shape:

```sysl
parse_with(text, Limits(1000000, 1000))    // nodes, depth — the defaults
```

A document expanding past `max_nodes` is `TooLarge` and one nesting past `max_depth` is `TooDeep`,
both before anything runs for a noticeable time. **A recursive document is refused**: an anchor is
bound after the node it names has been read, so `&a [*a]` is `UnknownAlias` rather than a value that
contains itself. The **event** tier below hands over `Alias` unresolved, for a program that wants the
graph.

**A `<<` merge key is an ordinary key.** It is a YAML 1.1 extension that 1.2 dropped, and folding it
would make a key the caller can see disappear into the mapping around it. `get("<<")` answers
whatever the document wrote there. So a key beside a `<<` and the same key inside what it names are not
a repeat, and two `<<` in one mapping are.

**A key written twice in one mapping is an error**, as the specification has it and libyaml does not:
`DuplicateKey` has the key and the place of both. Two keys are the same when YAML says the nodes are
equal, which is the type and the value and not the spelling:

| one key | two keys |
|---|---|
| `a` and `"a"` | `a` and `A` |
| `1`, `+1`, `007` with `7`, `1` with `0x1` | `1` and `"1"`; `1` and `1.0` |
| `1.1` and `1.10`; `.nan` and `.NaN` | `true` and `"true"` |
| `~` and `null` | `~` and `""` |
| `{a: 1, b: 2}` and `{b: 2, a: 1}` | `[a, b]` and `[b, a]` |

A tag this package does not know is dropped from the value, so `!x a` and `a` are one key here though the
specification has them as two.

## The event tier

`Parser` is libyaml's pull parser, one event at a time — which is what the document model is written
in terms of, and what a program streaming something large, or one that cares about anchors and
styles as written, wants instead.

```sysl
val p = parser(text)?

loop
    val l = p.next()?

    l.event match
        StreamEnd -> break
        Scalar(value, anchor, tag, style, _, _) -> print(l.start.line, value)
        _ -> ()
```

Every event carries the span it came from — two `Mark`s, each with a line, a column in characters and a
byte `offset`, all from zero, and as libyaml places them — and a scalar carries its anchor, its tag and the style it
was written in. Nothing has been resolved at this tier: `Alias` is a name, and a scalar is its text.

## Several documents in one stream

`parse` reads the one document a stream carries. An empty stream is `Null`; a stream carrying two is
`NotOneDocument`, rather than the first of them, so a program expecting one configuration file hears
about the second `---`. `parse_all` is what reads a Kubernetes manifest:

```sysl
for doc in parse_all(text)?.view()
    print(doc.get("kind").unwrap())
```

An anchor does not cross a `---`, which is what the spec says.

## What it is checked against

The [YAML test suite](https://github.com/yaml/yaml-test-suite) — 402 leaf cases from the `data`
branch, each an input document and either the event stream it must produce or a marker saying it must
be refused. The corpus is committed, so `sysl test .` runs it with no network.

**330 conform and 72 diverge.** The divergences are libyaml's rather than this binding's: libyaml is
a YAML **1.1** parser and the suite is written for **1.2**, so 51 valid documents are refused, 16
invalid ones are accepted, and 5 produce a different event stream. Every one is named in
`suite_tests.sysl` with what it does instead, and **the list is asserted in both directions** — a
case that starts conforming reddens the test and names the line to delete, so an upgrade of libyaml
that fixes one is reported rather than absorbed.

What that file checks is not "does libyaml agree with the suite", which is a fact about libyaml. It
is that *this binding reproduces libyaml exactly*, re-implementing the suite's own event notation
over `Parser` — which is what exercises every field of every event.

The same corpus checks the positions: every document in it that libyaml reads is read into both trees, which
must agree, and every span must be inside its parent's, after the one before it, and free of blanks at
its ends.

Beside it are 97 tests of everything the corpus cannot see: the schema, the text of numbers and keys,
repeated keys, what each span covers, the anchors, the budgets, the destructor, and the layout the C and
the sysl have to agree about.

## The C

One file, `sh/sysl/yaml/c/shim.c`, and it is there for one reason: `yaml_event_t` carries its payload
in an untagged **union**, which sysl has no way to spell. The shim flattens the live arm into a
record of scalars and pointers and owns the event's lifetime — it deletes the previous event before
parsing the next — so the pointers a caller sees are good until the next call and cannot be got
wrong. Everything else in libyaml is declared directly.

The parser's C state is placed in a `[N]u64` field of the `&Parser` box, with `N` from a `c const`
over `sizeof`: libyaml's parser holds pointers into buffers it allocated, so it must not move, and a
box does not. `sizeof` and `_Alignof` are both asserted against the C in the tests rather than
trusted.

**Run under AddressSanitizer with `SYSL_EXTRA_CFLAGS="-fsanitize=address -g"`.** It instruments the
sysl and the shim; libyaml itself was compiled by whoever packaged it, so it covers this package's
half and not the library's. A leak is a measurement rather than a test: 50,000 and 500,000 parses of
the same document hold 2.21 MB and 2.26 MB resident, which is what the destructor running looks like.

## Licence

ISC.
