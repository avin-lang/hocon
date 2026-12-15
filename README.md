# hocon

[HOCON](https://github.com/lightbend/config/blob/main/HOCON.md) for Avin: a document read into an
ordinary immutable value, in which every value and every key knows the line and column it was written
at. A program that checks what it reads, such as its settings, a manifest or a description of
something, can point at the line that is wrong.

The package's module is **`dev.avinlang.hocon`**; the import binds `hocon`. A program depends on it in
its `avin.hocon`:

```hocon
dependencies {
  hocon { git = "github.com/avin-lang/hocon", version = "0.0.1" }
}
```

It binds the Sysl package [hocon](https://github.com/sysl-lang/hocon), so **building a program that
uses it needs the `sysl` command** on the machine, which Homebrew installs along with avin. The
program built does not need it.

```avin
import dev.avinlang.hocon

main()
  val text = "base { pin = 16, colour = green }\nled = ${base} { label = \"D1\" }"
  hocon.parse(text, "board.hocon") match
    Ok(doc) ->
      println(doc.at("led.colour").flatMap(v -> v.asString))  // Some(green)
      println(doc.at("led.pin").get.asInt)                    // Some(16)
      println(doc.at("led.pin").get.place)                    // 1:14, where 16 was written
    Err(e) -> println(e)
```

## Reading

```text
parse(text: string, source: string = "hocon", env: string -> Option[string] = emptyEnvironment) -> Result[Value, HoconError]
parse(bytes: Array[byte], source: string = "hocon", env: string -> Option[string] = emptyEnvironment) -> Result[Value, HoconError]
parseFile(file: string, env: string -> Option[string] = emptyEnvironment) -> Result[Value, HoconError]
```

What is read is HOCON: braces and `=` left out where they can be, dotted and quoted keys, `#` and `//`
comments, unquoted strings, `"""` strings over several lines, references (`${a.b}`, and `${?a.b}` for
one that may be missing), and strings, objects and arrays joined by standing side by side. **A name
may be written twice**: two objects merge, and anything else is replaced by the later one. `include`,
`+=` and a value that refers to its own earlier setting are refused, each with a message that says so.

## Values

```text
data Value(node: Node, place: Place)

data Node
  Obj(fields: Vector[Field])
  Arr(items: Vector[Value])
  Str(text: string)
  Num(written: string)
  Bool(value: bool)
  Null

data Field(key: string, keyPlace: Place, value: Value)
data Place(line: int, column: int)
```

- **`get(key)`, `get(index)` and `at("a.b.c")`** reach a value, and answer `None` where there is none.
  `at` splits its path at every dot; a name holding one is reached by `get`. `field(key)` is the field
  itself, with the place of its name. `has`, `keys` and `size` ask about an object.
- **`asString`, `asLong`, `asInt`, `asReal`, `asBool`, `asVector` and `asFields`** take a value apart,
  and answer `None` for a value of another kind. `isNull` asks for `null`, and `kindName` is the kind
  as a message says it, `a number`.
- **A number keeps the text it was written as**, in `asWritten`: `0.10` stays `0.10`, and an integer
  too wide for a `long` keeps every digit. `1.0.0` and `30s` are strings.
- **A place counts lines and columns from 1**, a column in characters. A value a reference brought in
  is at the place its own text was written.

## The environment

`parse` depends on nothing but its arguments. A reference the document has no value for is looked up in
the environment the caller passes, which may be the program's own, `avin.process.env`, or any function
from a name to its text:

```avin
import avin.process
import dev.avinlang.hocon

main()
  val text = "port = 8080\nport = ${?PORT}\nurl = ${DATABASE_URL}"
  hocon.parse(text, "app.hocon", process.env) match
    Ok(doc) -> println(doc.get("port").get.asWritten.get)
    Err(e) -> println(e)  // app.hocon:3:7: no value at `${DATABASE_URL}`, where it is not set
```

The document always wins. A variable's text is a **string** value at the place of the reference, so
`"9090"` and not 9090, and an empty variable is an empty string. One that is not set is an error for
`${PORT}`, and no field at all for `${?PORT}`.

## Errors

```text
data HoconError(source: string, line: int, column: int, message: string, note: string = "")
```

The first thing wrong with a document is its error, which displays as `app.hocon:3:7: message`. `note`
says more where there is more to say: where an unclosed brace was opened, for one. A file that cannot
be read is an error whose line and column are 0, and which displays without them.

A document made to exhaust its reader is an error too. Objects, arrays and the dots of a key nest 128
deep at most; what references come to is at most 256 levels deep, 1,000,000 values and 16 MiB of text.

## Licence

ISC: see `LICENSE`.
