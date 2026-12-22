# nanyx.surrealdb

A [SurrealDB](https://surrealdb.com) client for [Nanyx](https://github.com/nanyx-lang/nanyx), written in Nanyx over the
`Http` context a host provides: it runs under any host that provides `Http`, such as the console host and the HTTP host
under `nanyx run`. It speaks SurrealDB's [RPC protocol](https://surrealdb.com/docs/reference/protocols/rpc-protocol)
over HTTP, with CBOR, so SurrealQL's values come back as they are, and is tested against SurrealDB 4.1.0. It needs
compiler 0.90.0 or later.

## Install

In a package:

```bash
nanyx install nanyx.surrealdb
```

That adds `(package = "nanyx.surrealdb", from = #version("0.4"))` to the manifest's `dependencies`, locks the version
in `nanyx.lock` and downloads it. A script names it in an `::install` line instead:

```nanyx
::install nanyx.surrealdb 0.4.0
```

## Use

Code that uses SurrealDB requires the `Surreal` context, and `connect` provides it. A request handler under the HTTP
host that lists people:

```nanyx
::install nanyx.surrealdb 0.4.0
::host nanyx.http.host

module main

import nanyx.surrealdb/surreal as surreal & (Settings, Surreal, SurrealError)

type Person = (name: string, born: int)

def settings: Settings = (
  url = "http://localhost:8000"
  namespace = "shop"
  database = "people"
  level = #root
  user = "root"
  password = "root"
)

def bornBefore: [Async, Surreal] int -> #some(list(Person)) | SurrealError = { year ->
  surreal.queryAs(
    type list(Person)
    "SELECT name, born FROM person WHERE born < $year"
    (year = year)
  )
}

@entry
def main: [Async, Http, MemoryCache] Request -> Response = { _ ->
  match surreal.connect(settings) { bornBefore(1900) }
    | #some(#some(people)) -> Response.text(200, people \map { p -> p.name } \string.join(", "))
    | #some(#statementFailed(message)) -> Response.text(500, message)
    | _ -> Response.text(503, "SurrealDB isn't answering")
}
```

`surreal.connect(settings) { ... }` signs in, runs a function with `Surreal`, and gives what it gives as `#some`, or why
signing in failed. The settings name the server, the namespace and database to use, and a user: a root user (`#root`), a
user of the namespace (`#namespace`) or a user of the database (`#database`).

Signing in is slow (about 30 ms, where a small query takes 1 or 2), since SurrealDB checks a password slowly on purpose.
So `connect` keeps the token SurrealDB gives in the host's `MemoryCache`, and under the HTTP host a later request uses
it rather than signing in again. It keeps a token for 55 minutes, a little less than one lasts by default. When
SurrealDB stops accepting it sooner, `connect` signs in again and runs the query that was refused once more. A user
whose password is changed in SurrealDB stays signed in until the kept token expires. In a component, which has no cache,
each `connect` signs in.

`surreal.open(settings)` signs in and gives a `Client` for a program to keep, and `surreal.using(client) { ... }` runs a
function with `Surreal` from it. It holds no connection, only the token SurrealDB gave, so there is nothing to close.
The token expires, after an hour by default, and queries are `#unauthorized` from then on. `surreal.at(url, namespace,
database)` gives a client that isn't signed in, and `surreal.withToken(client, token)` one that uses a token you already
have.

`query(text, variables)` runs SurrealQL, one statement or many, and gives what each statement gave, in order, as a
`Statement`: `#ok(value)` with its result as a `Value`, or `#failed(message)`. One statement failing doesn't hide the
others' results. `variables` is a record whose fields the query reads as `$name`, or `()` for none: pass values as
variables rather than writing them into the text. `queryWith(text, [(name, value), ...])` takes its variables as
`Value`s, to send a record ID, a datetime or a duration as itself. `queryAs(type T, text, variables)` reads what the
last statement gave into `T`, as `nanyx.cbor` reads one, and fails with the first failed statement's message.
`version(client)` gives the version of a client's server.

Each gives its answer, or why there is none as a `SurrealError`: `#connectionFailed` when the server couldn't be
reached, `#invalidUrl`, `#timeout`, `#cancelled`, `#unauthorized` when credentials or a token weren't accepted, or a
call needed them, `#invalidQuery` when SurrealDB can't parse the query, `#rpcError` for any other error SurrealDB sent
back, `#statementFailed` (from `queryAs`), `#cannotEncode` when the variables can't be written as CBOR,
`#cannotDecode` when the result doesn't fit the type, with the path to what didn't, and `#malformed` when what came
back isn't SurrealDB's answer. None of them crashes the program.

Since HTTP keeps nothing between requests, what a `USE`, `LET` or `BEGIN` does lasts only for the query it is in. A
transaction is one query: `BEGIN; ...; COMMIT`. In SurrealDB 4 a namespace and a database must be defined before they
are used, `DEFINE NAMESPACE IF NOT EXISTS shop; DEFINE DATABASE IF NOT EXISTS people`.

`nanyx.surrealdb/rpc` writes requests and reads answers, for a client of your own.

## Values

The package talks to SurrealDB in CBOR, with SurrealDB's tags, so a value keeps its SurrealQL type. A `Value`
(`nanyx.surrealdb/value`) is one of:

- `#none` and `#null`, SurrealQL's `NONE` and `NULL`, which are different things
- `#bool`, `#int`, `#float`, `#string` and `#bytes`
- `#decimal(text)`, a decimal number's digits, such as `"1.50"`
- `#datetime(Instant)` and `#duration(Time(int))`, to the nanosecond
- `#uuid(bytes)`, its 16 bytes; `value.uuidText` writes it as text
- `#record(table = "person", id = #string("ada"))`, a record ID; `value.recordText` writes it as `person:ada`
- `#table(name)`, `#array(values)` and `#object(fields)`, whose fields keep their order
- `#other(cbor)` for what has no case of its own, such as a range, a set or a geometry, as `nanyx.cbor` read it

`query` writes its variables as `nanyx.cbor` writes a record: a byte array is bytes, a field that is `#none` is left
out, as SurrealDB leaves out a field that is `NONE`, and a `Time(int)` is its nanoseconds, a number, so send a duration,
a datetime or a record ID with `queryWith`:

```nanyx
::install nanyx.surrealdb 0.4.0

import nanyx.surrealdb/surreal as surreal & (Settings, Value)

def settings: Settings = (
  url = "http://localhost:8000"
  namespace = "shop"
  database = "people"
  level = #root
  user = "root"
  password = "root"
)

def ada: Value = #record(table = "person", id = #string("ada"))
def visit = "CREATE visit SET who = $who, at = time::now(), stayed = $stayed"

println(
  surreal.connect(settings) {
    surreal.queryWith(visit, [("who", ada), ("stayed", #duration(90s))])
  }
)
```

`queryAs` reads into a type of your own, and a type can't hold a `Value`, so it first makes the result plain: a record
ID becomes its text, `"person:ada"`, a datetime ISO 8601 text, a duration its nanoseconds, which a `Time(int)` field
reads, a UUID and a decimal their text, and `NONE` null, which an optional field reads as `#none`.

## Testing without SurrealDB

`nanyx.surrealdb/fake` is a SurrealDB kept in memory. `fake.serve(answer, body)` runs `body` under an `Http` that
answers every request, so code that uses the client is tested with no server and no network. It doesn't run SurrealQL:
`answer` is given each query's text and variables and says what each statement gives, `#statements([...])`, or that the
query is invalid, `#invalidQuery(message)`. The fake signs in `fake.user` with `fake.password` and gives `fake.token`;
it turns away other credentials, and queries without that token, as SurrealDB does. `body` is given a `MemoryCache` too,
which starts empty; a `@test` imports the context to use it, `import nanyx/memorycache as (MemoryCache)`.

```nanyx
::install nanyx.surrealdb 0.4.0

import (
  nanyx.surrealdb/fake as fake
  nanyx.surrealdb/surreal as surreal & (Settings)
)

def settings: Settings = (
  url = "http://localhost:8000"
  namespace = "shop"
  database = "people"
  level = #root
  user = fake.user
  password = fake.password
)

fake.serve({ _, _ -> #statements([#ok(#int(2))]) }) {
  println(surreal.connect(settings) { surreal.queryAs(type int, "RETURN count(person)", ()) })
}

-- #some(#some(2))
```

A test can also provide a `Surreal` of its own, which answers as the test needs:

```nanyx
@test
def `people SurrealDB fails to read are an error` = {
  use Surreal(runQuery = { _, _ -> #timeout })
  assert(bornBefore(1900) == #timeout)
}
```

## Tests

`nanyx test .` runs the package's tests, in `tests`, with no server: they check the RPC protocol, and the client against
the fake. The test host has no network, so the tests that need a real SurrealDB are scripts, in `tests/live`:
`tests/run.sh` runs each with `nanyx run` and compares what it prints with its `.expected` file, as CI does. They need a
server on `localhost:8000` whose root user is `root` with the password `root`:

```bash
docker run --rm -d -p 8000:8000 --name nyx-surrealdb surrealdb/surrealdb:v4.1.0 start --user root --pass root memory
tests/run.sh
docker stop nyx-surrealdb
```

CI runs both, starting SurrealDB 4.1.0 in Docker.
