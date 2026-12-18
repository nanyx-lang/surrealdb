# nanyx.surrealdb

A [SurrealDB](https://surrealdb.com) client for [Nanyx](https://github.com/nanyx-lang/nanyx), written in Nanyx over the
`Http` context a host provides: it runs under any host that provides `Http`, such as the console host and the HTTP host
under `nanyx run`. It speaks SurrealDB's [RPC protocol](https://surrealdb.com/docs/reference/protocols/rpc-protocol)
over HTTP, with CBOR, so SurrealQL's values come back as they are, and is tested against SurrealDB 4.1.0. It needs
compiler 0.86.0 or later.

## Install

In a package:

```bash
nanyx install nanyx.surrealdb
```

That adds `(package = "nanyx.surrealdb", from = #version("0.2"))` to the manifest's `dependencies`, locks the version
in `nanyx.lock` and downloads it. A script names it in an `::install` line instead:

```nanyx
::install nanyx.surrealdb 0.2.0
```

## Use

```nanyx
::install nanyx.surrealdb 0.2.0

import nanyx.surrealdb/surreal as surreal & (Client)

type Person = (name: string, born: int)

def db = surreal.at("http://localhost:8000", "shop", "people")

def ada = (name = "Ada", born = 1815)
def before = "SELECT name, born FROM person WHERE born < $year"

match surreal.signin(db, #root, "root", "root")
  | #some(client) ->
    ignore(surreal.query(client, "CREATE person CONTENT $person", (person = ada)))

    match surreal.queryAs(type list(Person), client, before, (year = 1900))
      | #some(people) -> (for people | p -> println("{p.name}, born {p.born}"))
      | e -> println("{e}")
  | e -> println("{e}")
```

`surreal.at(url, namespace, database)` names a server and the namespace and database to use. It opens no connection:
over HTTP each call is a request of its own. `signin(client, level, user, password)` signs in as a root user (`#root`),
a user of the namespace (`#namespace`) or a user of the database (`#database`), and gives a client carrying the token
SurrealDB gave back; `withToken` uses a token you already have.

`query(client, text, variables)` runs SurrealQL, one statement or many, and gives what each statement gave, in order,
as a `Statement`: `#ok(value)` with its result as a `Value`, or `#failed(message)`. One statement failing
doesn't hide the others' results. `variables` is a record whose fields the query reads as `$name`, or `()` for none:
pass values as variables rather than writing them into the text. `queryWith(client, text, [(name, value), ...])` takes
its variables as `Value`s, to send a record ID, a datetime or a duration as itself. `queryAs(type T, client, text,
variables)` reads what the last statement gave into `T`, as `nanyx.cbor` reads one, and fails with the first failed
statement's message.
`version(client)` gives the server's version.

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
::install nanyx.surrealdb 0.2.0

import nanyx.surrealdb/surreal as surreal & (Client, Value)

def db = surreal.at("http://localhost:8000", "shop", "people")

match surreal.signin(db, #root, "root", "root")
  | #some(client) ->
    def ada: Value = #record(table = "person", id = #string("ada"))
    def visit = "CREATE visit SET who = $who, at = time::now(), stayed = $stayed"
    println(surreal.queryWith(client, visit, [("who", ada), ("stayed", #duration(90s))]))
  | e -> println("{e}")
```

`queryAs` reads into a type of your own, and a type can't hold a `Value`, so it first makes the result plain: a record
ID becomes its text, `"person:ada"`, a datetime ISO 8601 text, a duration its nanoseconds, which a `Time(int)` field
reads, a UUID and a decimal their text, and `NONE` null, which an optional field reads as `#none`.

## Testing without SurrealDB

`nanyx.surrealdb/fake` is a SurrealDB kept in memory. `fake.serve(answer, body)` runs `body` under an `Http` that
answers every request, so code that uses the client is tested with no server and no network. It doesn't run SurrealQL:
`answer` is given each query's text and variables and says what each statement gives, `#statements([...])`, or that
the query is invalid, `#invalidQuery(message)`. The fake signs in `fake.user` with `fake.password` and gives
`fake.token`; it turns away other credentials, and queries without that token, as SurrealDB does.

```nanyx
::install nanyx.surrealdb 0.2.0

import (
  nanyx.surrealdb/fake as fake
  nanyx.surrealdb/surreal as surreal & (Client)
)

def count: [Async, Console, Http] () -> () = { _ ->
  def db = surreal.at("http://localhost:8000", "shop", "people")

  match surreal.signin(db, #root, fake.user, fake.password)
    | #some(client) -> println(surreal.queryAs(type int, client, "RETURN count(person)", ()))
    | e -> println("{e}")
}

fake.serve({ _, _ -> #statements([#ok(#int(2))]) }, count)

-- #some(2)
```

## Tests

`tests/run.sh` runs each script in `tests` with `nanyx run` and compares what it prints with its `.expected` file.
Those scripts use `fake.serve`, so no SurrealDB is needed. `tests/run.sh tests/live` runs the scripts in `tests/live`
against a real SurrealDB on `localhost:8000`, whose root user is `root` with the password `root`:

```bash
docker run --rm -d -p 8000:8000 --name nyx-surrealdb surrealdb/surrealdb:v4.1.0 start --user root --pass root memory
tests/run.sh tests/live
docker stop nyx-surrealdb
```

CI runs both, starting SurrealDB 4.1.0 in Docker.
