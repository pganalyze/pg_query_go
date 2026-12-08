# pg_query_go [![GoDoc](https://godoc.org/github.com/pganalyze/pg_query_go/v18?status.svg)](https://godoc.org/github.com/pganalyze/pg_query_go/v18)

Go version of https://github.com/pganalyze/pg_query

This Go library and its cgo extension use the actual PostgreSQL server source to parse SQL queries and return the internal PostgreSQL parse tree.

You can find further background to why a query's parse tree is useful here: https://pganalyze.com/blog/parse-postgresql-queries-in-ruby.html


## Installation

```
go get github.com/pganalyze/pg_query_go/v18@latest
```

Due to compiling parts of PostgreSQL, the first time you build against this library it will take a bit longer.

Expect up to 3 minutes. You can use `go build -x` to see the progress.

## Usage

### Parsing a query into JSON

Put the following in a new Go package, after having installed pg_query as above:

```go
package main

import (
	"fmt"

	pg_query "github.com/pganalyze/pg_query_go/v18"
)

func main() {
	tree, err := pg_query.ParseToJSON("SELECT 1", 0)
	if err != nil {
		panic(err)
	}
	fmt.Printf("%s\n", tree)
}
```

Running will output the query's parse tree as JSON:

```json
{"version":170004,"stmts":[{"stmt":{"SelectStmt":{"targetList":[{"ResTarget":{"val":{"A_Const":{"ival":{"ival":1},"location":7}},"location":7}}],"limitOption":"LIMIT_OPTION_DEFAULT","op":"SETOP_NONE"}}}]}
```

### Parsing a query into Go structs

When working with the query information inside Go its recommended you use the `Parse()` method which returns Go structs:

```go
package main

import (
	"fmt"

	pg_query "github.com/pganalyze/pg_query_go/v18"
)

func main() {
	result, err := pg_query.Parse("SELECT 42", 0)
	if err != nil {
		panic(err)
	}

	// This will output "42"
	fmt.Printf("%d\n", result.Stmts[0].Stmt.GetSelectStmt().GetTargetList()[0].GetResTarget().GetVal().GetAConst().GetIval().Ival)
}
```

You can find all the node types in the `pg_query.pb.go` Protobuf definition.

### Parser options

`Parse`, `ParseToJSON`, `Fingerprint`, `FingerprintToUInt64` and `Summary` accept parser options
that control how the input is parsed. Pass `0` (`pg_query.ParseDefault`) for the standard
top-level SQL grammar, as shown in the examples above.

The options consist of a parse mode (which grammar to use), optionally combined with flags
that mirror Postgres settings:

```go
// Parse a type name instead of a full SQL statement
result, err := pg_query.Parse("character varying(32)", pg_query.ParseTypeName)

// Parse like a server that has standard_conforming_strings = off
result, err = pg_query.Parse(`SELECT 'a\'b'`, pg_query.DisableStandardConformingStrings)

// Mode and flags can be combined
result, err = pg_query.Parse("integer", pg_query.ParseTypeName|pg_query.DisableEscapeStringWarning)
```

| `ParserOptions`                    | effect                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------- |
| `ParseDefault` (0)                 | parse using the standard top-level SQL grammar                            |
| `ParseTypeName`                    | parse a type name (e.g. `integer`, `character varying(32)`)               |
| `ParsePlPgSqlExpr`                 | parse a PL/pgSQL expression                                               |
| `ParsePlPgSqlAssign1`              | parse a PL/pgSQL assignment (target 1)                                    |
| `ParsePlPgSqlAssign2`              | parse a PL/pgSQL assignment (target 2)                                    |
| `ParsePlPgSqlAssign3`              | parse a PL/pgSQL assignment (target 3)                                    |
| `DisableBackslashQuote`            | `backslash_quote = off` (default is `safe_encoding`, which is effectively on) |
| `DisableStandardConformingStrings` | `standard_conforming_strings = off` (default is on)                       |
| `DisableEscapeStringWarning`       | `escape_string_warning = off` (default is on)                             |

### Deparsing a parse tree back into a SQL statement

In order to go back from a parse tree to a SQL statement, you can use the deparsing functionality:

```go
package main

import (
	"fmt"

	pg_query "github.com/pganalyze/pg_query_go/v18"
)

func main() {
	result, err := pg_query.Parse("SELECT 42", 0)
	if err != nil {
		panic(err)
	}

	result.Stmts[0].Stmt.GetSelectStmt().GetTargetList()[0].GetResTarget().Val = pg_query.MakeAConstStrNode("Hello World", -1)

	stmt, err := pg_query.Deparse(result)
	if err != nil {
		panic(err)
	}
	fmt.Printf("%s\n", stmt)
}
```

This will output the following:

```
SELECT 'Hello World'
```

Note that it is currently not recommended to pass unsanitized input to the deparser, as it may lead to crashes.

### Fingerprinting a query

```go
package main

import (
	"fmt"

	pg_query "github.com/pganalyze/pg_query_go/v18"
)

func main() {
	fingerprint, err := pg_query.Fingerprint("SELECT * FROM contacts.person WHERE id IN (1, 2, 3, 4);", 0, 0)
	if err != nil {
		panic(err)
	}

	// This will output "5735f5c64dd9f68e"
	fmt.Printf("%s\n", fingerprint)
}
```

Fingerprinting allows you to identify similar queries that are different only
because of the specific object being queried (e.g. different object ids in the
`WHERE` clause) or because of formatting. It is intended to be a superset of
the Postgres `queryid` mechanism: constant values are ignored, so
`... WHERE id = 123` and `... WHERE id = 456` get the same fingerprint.

`Fingerprint` returns the fingerprint as a hex string, use `FingerprintToUInt64`
to get it as a `uint64` instead. Both take the parser options as their second
argument (see above), and the fingerprint options as their third argument.
Pass `0` for either when no specific options are needed.

Postgres 18 significantly changed how schema names and table aliases in `FROM`
clauses are handled for `queryid`, and pg_query follows that by default:

- **Postgres 17 and earlier**: the schema name was significant, and table
  aliases were always ignored.
- **Postgres 18 (default)**: schema names are ignored, and a table alias (if
  present) is used instead of the relation name.

This means that fingerprints differ from those calculated by pg_query_go v6
and earlier, unless you pass `pg_query.FingerprintRangeVarPG17Compat`:

```go
// Postgres 18 behaviour (default): schema is ignored and the alias replaces the relation name
a, _ := pg_query.Fingerprint("SELECT * FROM public.users u", 0, 0)
b, _ := pg_query.Fingerprint("SELECT * FROM myschema.users u", 0, 0)
// a == b ("6640d8be64880eed")

// Postgres 17 compatible fingerprints take the schema into account
a, _ = pg_query.Fingerprint("SELECT * FROM public.users u", 0, pg_query.FingerprintRangeVarPG17Compat)
b, _ = pg_query.Fingerprint("SELECT * FROM myschema.users u", 0, pg_query.FingerprintRangeVarPG17Compat)
// a != b ("d3198777453aef12" vs "91e880cf13f4f219")
```

Available fingerprint options (these can be combined with a bitwise OR):

| `FingerprintOptions`               | effect                                                                    |
| ---------------------------------- | ------------------------------------------------------------------------- |
| `FingerprintDefault` (0)           | Postgres 18 query ID behaviour                                            |
| `FingerprintRangeVarIgnoreAliases` | relation names are always fingerprinted; aliases are ignored              |
| `FingerprintRangeVarIncludeSchema` | schema names are also fingerprinted in SELECT/DML statements              |
| `FingerprintRangeVarPG17Compat`    | combination of the two above, matching Postgres 17 (and pg_query_go v6) fingerprints |
| `FingerprintFullRelname`           | fingerprint the full relation name instead of ignoring 2+ consecutive digits (which by default groups date/number-suffixed partitions together) |

### Parsing a PL/pgSQL function into JSON (Experimental, Deprecated)

Note: `ParsePlPgSqlToJSON` is deprecated, and will be replaced by a Protobuf-based
variant in a future release.

Put the following in a new Go package, after having installed pg_query as above:

```go
package main

import (
	"fmt"

	pg_query "github.com/pganalyze/pg_query_go/v18"
)

func main() {
	tree, err := pg_query.ParsePlPgSqlToJSON(
		`CREATE OR REPLACE FUNCTION cs_fmt_browser_version(v_name varchar, v_version varchar)
  			RETURNS varchar AS $$
  			BEGIN
  			    IF v_version IS NULL THEN
  			        RETURN v_name;
  			    END IF;
  			    RETURN v_name || '/' || v_version;
  			END;
  			$$ LANGUAGE plpgsql;`)
	if err != nil {
		panic(err)
	}
	fmt.Printf("%s\n", tree)
}
```

Running will output the function's parse tree as JSON:

```json
$ go run main.go
[
{"PLpgSQL_function":{"datums":[{"PLpgSQL_var":{"refname":"v_name","datatype":{"PLpgSQL_type":{"typname":"varchar"}}}},{"PLpgSQL_var":{"refname":"v_version","datatype":{"PLpgSQL_type":{"typname":"varchar"}}}},{"PLpgSQL_var":{"refname":"found","datatype":{"PLpgSQL_type":{"typname":"bool"}}}}],"action":{"PLpgSQL_stmt_block":{"lineno":2,"body":[{"PLpgSQL_stmt_if":{"lineno":3,"cond":{"PLpgSQL_expr":{"query":"v_version IS NULL","parseMode":2}},"then_body":[{"PLpgSQL_stmt_return":{"lineno":4}}]}},{"PLpgSQL_stmt_return":{"lineno":6,"expr":{"PLpgSQL_expr":{"query":"v_name || '/' || v_version","parseMode":2}}}}]}}}}
]
```

Note that `RETURN v_name` (line 4) is output without the returned variable, since
simple variable returns are not currently included in the JSON output.

## Benchmarks

```
$ make benchmark
go build -a
go test -test.bench=. -test.run=XXX -test.benchtime 10s -test.benchmem -test.cpu=4
goos: darwin
goarch: arm64
pkg: github.com/pganalyze/pg_query_go/v18
cpu: Apple M4 Max
BenchmarkParseSelect1-4                    7806720        1513 ns/op        960 B/op    16 allocs/op
BenchmarkParseSelect2-4                    2507316        4790 ns/op       2688 B/op    55 allocs/op
BenchmarkParseCreateTable-4                1000000       11702 ns/op       7952 B/op   147 allocs/op
BenchmarkParseSelect1Parallel-4           22481062       531.6 ns/op        960 B/op    16 allocs/op
BenchmarkParseSelect2Parallel-4            7438501        1617 ns/op       2688 B/op    55 allocs/op
BenchmarkParseCreateTableParallel-4        2991099        4024 ns/op       7952 B/op   147 allocs/op
BenchmarkRawParseSelect1-4                11654295        1021 ns/op         48 B/op     1 allocs/op
BenchmarkRawParseSelect2-4                 4038196        2959 ns/op        128 B/op     1 allocs/op
BenchmarkRawParseCreateTable-4             1702528        7035 ns/op        512 B/op     1 allocs/op
BenchmarkRawParseSelect1Parallel-4        40796870       283.1 ns/op         48 B/op     1 allocs/op
BenchmarkRawParseSelect2Parallel-4        15305004       792.2 ns/op        128 B/op     1 allocs/op
BenchmarkRawParseCreateTableParallel-4     6245776        1899 ns/op        512 B/op     1 allocs/op
BenchmarkFingerprintSelect1-4             10991856        1091 ns/op         16 B/op     1 allocs/op
BenchmarkFingerprintSelect2-4              4797531        2496 ns/op         16 B/op     1 allocs/op
BenchmarkFingerprintCreateTable-4          2691900        4444 ns/op         16 B/op     1 allocs/op
BenchmarkNormalizeSelect1-4               18488348       651.5 ns/op         16 B/op     1 allocs/op
BenchmarkNormalizeSelect2-4               10289839        1161 ns/op         48 B/op     1 allocs/op
BenchmarkNormalizeCreateTable-4            7202769        1644 ns/op        128 B/op     1 allocs/op
PASS
ok       github.com/pganalyze/pg_query_go/v18     253.455s

```

Note that allocation counts exclude the cgo portion, so they are higher than shown here.

See `benchmark_test.go` for details on the benchmarks.


## Authors

- [Lukas Fittl](mailto:lukas@fittl.com)


## License

Copyright (c) 2015, Lukas Fittl <lukas@fittl.com><br>
Copyright (c) 2016-2025, Duboce Labs, Inc. (pganalyze) <team@pganalyze.com>
pg_query_go is licensed under the 3-clause BSD license, see LICENSE file for details.

This project includes code derived from the [PostgreSQL project](http://www.postgresql.org/),
see LICENSE.POSTGRESQL for details.
