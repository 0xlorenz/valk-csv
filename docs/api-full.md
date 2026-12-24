
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Controls when `Writer` wraps fields in quotes.
+ enum QuoteStyle { minimal, always, non_numeric, never }
```

### QuoteStyle

Controls when `Writer` wraps fields in quotes.

- `minimal` (default): quotes only fields that need it (containing the delimiter, quote,
  active escape, line breaks, leading/trailing spaces or tabs, a leading comment byte in the
  first column, a leading UTF-8 BOM at the start of the output, or a single empty field row).
- `always`: quotes every field.
- `non_numeric`: quotes every non-numeric field while leaving numbers unquoted when safe.
  Typed encoders (`encode_of`, `write_object`, `write_value`) use the field's static type;
  untyped string/byte writers inspect whether the field text is a clean decimal number.
- `never`: never quotes fields (escaping special bytes only if `escape` is set).

## Functions for 'main'

```js
// Reads headerless CSV bytes into objects of class or struct `T` by mapping non-skipped fields in declaration order to columns `0, 1, 2, ...`.
+ fn decode_bytes_positional[T](data: local &[u8], options: ?Options (null)) Array[T] !Error
// Reads CSV bytes whose first row is a header into objects of class or struct `T`.
+ fn decode_bytes_to[T](data: local &[u8], options: ?Options (null)) Array[T] !Error
// Reads headerless CSV bytes into objects of class or struct `T` using caller-supplied `columns` as the column names.
+ fn decode_bytes_with_header[T](data: local &[u8], columns: Array[String], options: ?Options (null)) Array[T] !Error
// Reads a CSV file at `path` whose first row is a header into objects of class or struct `T`.
+ fn decode_file[T](path: String, options: ?Options (null)) Array[T] !Error
// Reads a headerless CSV file at `path` into objects of class or struct `T` by field declaration order.
+ fn decode_file_positional[T](path: String, options: ?Options (null)) Array[T] !Error
// Reads a headerless CSV file at `path` into objects of class or struct `T` using caller-supplied `columns` as the header names.
+ fn decode_file_with_header[T](path: String, columns: Array[String], options: ?Options (null)) Array[T] !Error
// Reads headerless CSV text into objects of class or struct `T` by mapping non-skipped fields in declaration order to columns `0, 1, 2, ...`.
+ fn decode_positional[T](text: String, options: ?Options (null)) Array[T] !Error
// Reads CSV text whose first row is a header into objects of your own class or struct.
+ fn decode_to[T](text: String, options: ?Options (null)) Array[T] !Error
// Reads headerless CSV text into objects of class or struct `T` using caller-supplied `columns` as the column names.
+ fn decode_with_header[T](text: String, columns: Array[String], options: ?Options (null)) Array[T] !Error
// Streams rows from `data` (any `String` or `local &[u8]`) to `on_row` using a zero-copy `Row` view without allocating row arrays or heap closures. Return `false` from `on_row` to stop early.
+ fn each_row(data: local &[u8], on_row: local fn(Row)(bool), options: ?Options (null)) void !Error
// Streams rows from the file at `path` to `on_row` using a zero-copy `Row` view, closing the file automatically on completion, early stop, or error.
+ fn each_row_file(path: String, on_row: local fn(Row)(bool), options: ?Options (null)) void !Error
// Writes rows as CSV text.
+ fn encode(rows: Array[Array[String]], options: ?Options (null)) String
// Writes rows as CSV directly to `out` and returns the number of bytes written.
+ fn encode_into(rows: Array[Array[String]], out: Writer, options: ?Options (null)) uint !Error
// Writes map rows as CSV text with `columns` as the header row and column order.
+ fn encode_maps(rows: Array[Map[String]], columns: Array[String], options: ?Options (null)) String
// Writes map rows (with `columns` as the header row) directly to `out` and returns the number of bytes written.
+ fn encode_maps_into(rows: Array[Map[String]], columns: Array[String], out: Writer, options: ?Options (null)) uint !Error
// Writes objects of a class or struct as CSV text: a header row with the column names of the fields, then one row per object, which `decode_to` reads back.
+ fn encode_of(items: Array[$T], options: ?Options (null)) String
// Writes objects of a class or struct (with header row) directly to `out` and returns the number of bytes written.
+ fn encode_of_into(items: Array[$T], out: Writer, options: ?Options (null)) uint !Error
// Reads CSV text into rows of fields.
+ fn parse(text: String, options: ?Options (null)) Array[Array[String]] !Error
// Reads CSV bytes into rows of fields.
+ fn parse_bytes(data: local &[u8], options: ?Options (null)) Array[Array[String]] !Error
// Reads a CSV file at `path` into rows of fields.
+ fn parse_file(path: String, options: ?Options (null)) Array[Array[String]] !Error
// Reads CSV text whose first row is a header into one map per row, from column name to field.
+ fn parse_maps(text: String, options: ?Options (null)) Array[Map[String]] !Error
// Reads CSV bytes whose first row is a header into one map per row, from column name to field.
+ fn parse_maps_bytes(data: local &[u8], options: ?Options (null)) Array[Map[String]] !Error
// Reads a CSV file at `path` whose first row is a header into one map per row.
+ fn parse_maps_file(path: String, options: ?Options (null)) Array[Map[String]] !Error
// Detects the CSV dialect (`delimiter`, `quote`, `line_ending`, `header`, and `bom`) from a sample of CSV text or bytes.
+ fn sniff(sample: local &[u8], delimiters: ?local &[u8] (null)) Options
// Reads up to `sample_size` bytes (default 8 KiB) from the file at `path` and detects its CSV dialect with `sniff`.
+ fn sniff_file(path: String, sample_size: uint (8192), delimiters: ?local &[u8] (null)) Options !Error
// Writes `rows` directly to the file at `path` (creating or truncating it).
+ fn write_file(path: String, rows: Array[Array[String]], options: ?Options (null)) void !Error
// Writes map rows (with `columns` as the header row) directly to the file at `path`.
+ fn write_maps_file(path: String, rows: Array[Map[String]], columns: Array[String], options: ?Options (null)) void !Error
// Writes objects of a class or struct (with a header row) directly to the file at `path`.
+ fn write_objects_file(path: String, items: Array[$T], options: ?Options (null)) void !Error
```

### decode_bytes_positional

Reads headerless CSV bytes into objects of class or struct `T` by mapping non-skipped fields
in declaration order to columns `0, 1, 2, ...`.

### decode_bytes_to

Reads CSV bytes whose first row is a header into objects of class or struct `T`.

### decode_bytes_with_header

Reads headerless CSV bytes into objects of class or struct `T` using caller-supplied `columns`
as the column names.

### decode_file

Reads a CSV file at `path` whose first row is a header into objects of class or struct `T`.

### decode_file_positional

Reads a headerless CSV file at `path` into objects of class or struct `T` by field declaration
order.

### decode_file_with_header

Reads a headerless CSV file at `path` into objects of class or struct `T` using caller-supplied
`columns` as the header names.

### decode_positional

Reads headerless CSV text into objects of class or struct `T` by mapping non-skipped fields
in declaration order to columns `0, 1, 2, ...`.

### decode_to

Reads CSV text whose first row is a header into objects of your own class or struct.

Each field is read from the column with its name; columns without a field are ignored. Field
tags customize column mapping: `$tag(csv: "Header Name")` (or `` `csv: "Header Name"` ``)
matches a renamed column, and `$tag(csv: "-")` skips a field (using its default value). The
text converts to the type of the field: numbers, `true`/`false` (also `yes`/`no` and `1`/`0`,
in any case), enums (by variant name, string value, or underlying integer), and strings, or a
nullable one of those. An empty field gives `null` for a nullable field and the default for a
field that has one. A field that is neither nullable nor has a default must have a column, and
every number, bool, and enum must read.

```valk
class User {
    name: String
    age: uint
    email: ?String
}

let users = csv.decode_to[User](text) ! panic("%{E.message} at line %{E.line}")
```

### decode_with_header

Reads headerless CSV text into objects of class or struct `T` using caller-supplied `columns`
as the column names.

### each_row

Streams rows from `data` (any `String` or `local &[u8]`) to `on_row` using a zero-copy `Row`
view without allocating row arrays or heap closures. Return `false` from `on_row` to stop
early.

### each_row_file

Streams rows from the file at `path` to `on_row` using a zero-copy `Row` view, closing the
file automatically on completion, early stop, or error.

### encode

Writes rows as CSV text.

```valk
let text = csv.encode(.{ .{ "name", "note" }, .{ "ada", "says \"hi\", twice" } })
// name,note\r\nada,"says ""hi"", twice"\r\n
```

### encode_into

Writes rows as CSV directly to `out` and returns the number of bytes written.

### encode_maps

Writes map rows as CSV text with `columns` as the header row and column order.

Missing keys in a row are written as empty fields.

### encode_maps_into

Writes map rows (with `columns` as the header row) directly to `out` and returns the number of
bytes written.

### encode_of

Writes objects of a class or struct as CSV text: a header row with the column names of the
fields, then one row per object, which `decode_to` reads back.

Numbers, bools, and enums are formatted directly into the buffer without intermediate strings,
and a `null` is written as an empty field. Field tags control columns:
`$tag(csv: "Header Name")` (or `` `csv: "Header Name"` ``) renames a column header and
`$tag(csv: "-")` skips a field.

### encode_of_into

Writes objects of a class or struct (with header row) directly to `out` and returns the number
of bytes written.

### parse

Reads CSV text into rows of fields.

Every row is returned, the first one too: the `header` option is for a `Reader`, while
`parse_maps` and `decode_to` always read a header.

```valk
let rows = csv.parse("name,age\nada,36\n") ! panic("%{E.message} at line %{E.line}")
println(rows[1][0]) // ada
```

### parse_bytes

Reads CSV bytes into rows of fields.

Behaves like `parse`, accepting any byte slice (such as a `ByteBuffer` view or stack buffer).

### parse_file

Reads a CSV file at `path` into rows of fields.

Every row is returned, the first one too. Closes the file handle automatically on completion
or error.

### parse_maps

Reads CSV text whose first row is a header into one map per row, from column name to field.

A row shorter than the header leaves its missing columns out of its map.

```valk
let users = csv.parse_maps("name,age\nada,36\n") ! panic("%{E.message}")
println(users[0].get("age") !? "") // 36
```

### parse_maps_bytes

Reads CSV bytes whose first row is a header into one map per row, from column name to field.

### parse_maps_file

Reads a CSV file at `path` whose first row is a header into one map per row.

### sniff

Detects the CSV dialect (`delimiter`, `quote`, `line_ending`, `header`, and `bom`) from a
sample of CSV text or bytes.

Inspects up to 16 KiB / 40 rows without allocating per-field strings. Pass custom candidate
`delimiters` (e.g. `",;\t|:"`) to override the default candidate set `",;\t|"`. Falls back
cleanly to standard RFC 4180 defaults on empty or single-column input.

```valk
let opts = csv.sniff(sample)
let rows = csv.parse(sample, opts) ! panic(E.message)
```

### sniff_file

Reads up to `sample_size` bytes (default 8 KiB) from the file at `path` and detects its CSV
dialect with `sniff`.

### write_file

Writes `rows` directly to the file at `path` (creating or truncating it).

### write_maps_file

Writes map rows (with `columns` as the header row) directly to the file at `path`.

### write_objects_file

Writes objects of a class or struct (with a header row) directly to the file at `path`.

## Classes for 'main'

```js
// Thrown when CSV cannot be read, or cannot be written to its destination.
+ union Error {
    syntax(String, uint, uint)
    fields(String, uint, uint)
    header(String, uint, uint)
    type(String, uint, uint)
    io(String, uint, uint)
    limit(String, uint, uint)

    + get column: uint
    + get line: uint
    + get message: String
    + fn to_string() String
}
```

### Error

Thrown when CSV cannot be read, or cannot be written to its destination.

- `syntax(message, line, column)`: the quotes do not follow the rules. A quoted field that is
  never closed is always an error; in strict mode so is a quote inside an unquoted field, and
  text between a closing quote and the delimiter.
- `fields(message, line, column)`: in strict mode, a row has another number of fields than the
  first row.
- `header(message, line, column)`: a header is needed and there is none, a column is looked up
  by a name the header does not have, or a field of the class being read has no column.
- `type(message, line, column)`: a field does not convert to the type of the class field it is
  read into.
- `io(message, line, column)`: reading the source or writing the destination failed.
- `limit(message, line, column)`: the input exceeded a configured safety limit (`max_row_size`,
  `max_fields`, or `max_rows`).

`line` and `column` say where, counting from one; the column counts characters, not bytes.
Both are 0 when the error has no place in the text, such as a failed write.

```js
// How CSV is read and written: the dialect.
+ class Options {
    // Writing: starts the output with a UTF-8 byte order mark, which Excel needs to read the text as UTF-8.
    + bom: bool
    // Reading: match header column names ASCII case-insensitively (`Name`, `name`, `NAME`). Original header casing is preserved in `header()` and `next_map()`.
    + case_insensitive_headers: bool
    // Reading: skips lines that start with this byte, such as `#`. 0 turns comments off.
    + comment: u8
    // The byte between fields: `,` by default, `;` or `\t` for other dialects.
    + delimiter: u8
    // Optional escape byte (such as `'\\'` for MySQL/PostgreSQL CSV exports). `0` turns backslash-style escaping off and uses RFC 4180 doubled quotes only.
    + escape: u8
    // Reading: whether the first row is the header. A `Reader` then keeps it in `header` instead of returning it, and can hand out rows by column name.
    + header: bool
    // Writing: the text after every row. Must be `"\r\n"`, `"\n"`, or `"\r"`. RFC 4180 asks for `"\r\n"`; `"\n"` is the other common choice.
    + line_ending: String
    // Reading: maximum number of fields allowed in a single row (`100_000` by default; `0` for unlimited).
    + max_fields: uint
    // Reading: maximum bytes allowed for a single row (16 MiB by default; `0` for unlimited). Prevents unbounded memory growth on untrusted input with unclosed quotes or missing newlines.
    + max_row_size: uint
    // Reading: maximum number of data rows to read (`1_000_000` by default; `0` for unlimited). With `header: true`, the header row does not count toward this limit.
    + max_rows: uint
    // The byte that quotes a field. Inside a quoted field it is written twice unless `escape` is set.
    + quote: u8
    // Writing: quotes every field, not only the ones that need it. Equivalent to `quote_style: QuoteStyle.always`.
    + quote_all: bool
    // Writing: quote policy (`minimal`, `always`, `non_numeric`, or `never`).
    + quote_style: QuoteStyle
    // Whether quoting is enabled. Set to `false` for raw unquoted formats (such as raw TSV) where literal quote bytes are treated as ordinary data.
    + quoting: bool
    // Reading: skips lines that are empty. When false an empty line is a row with one empty field.
    + skip_empty_lines: bool
    // Reading: number of raw physical lines to skip at the start of the input (after any UTF-8 BOM and before the header or first data row), useful for report preambles.
    + skip_rows: uint
    // Reading: every row must have as many fields as the first row, and quotes must follow RFC 4180 exactly.
    + strict: bool
    // Reading: removes spaces and tabs around unquoted fields, and allows them around quoted fields.
    + trim: bool

    // Microsoft Excel UTF-8 CSV dialect (comma-delimited, `\r\n` line endings, UTF-8 BOM).
    + static fn excel(header: bool (false)) Options
    // Semicolon-delimited CSV dialect commonly used in European Excel exports.
    + static fn semicolon(header: bool (false)) Options
    // Tab-separated values with standard quoting and `\n` line endings.
    + static fn tsv(header: bool (false)) Options
    // Raw unquoted tab-separated values with `\n` line endings (`quoting: false`).
    + static fn tsv_raw(header: bool (false)) Options
    // Standard comma-delimited CSV with Unix `\n` line endings.
    + static fn unix(header: bool (false)) Options
}
```

### Options

How CSV is read and written: the dialect.

Every field has a default, so only what differs has to be named:

```valk
let options = csv.Options { delimiter: ';', header: true }
```

Common presets are available as constructors: `Options.tsv()`, `Options.tsv_raw()`,
`Options.excel()`, `Options.semicolon()`, and `Options.unix()`.

The same options can be given to a `Reader` and a `Writer`, so a file is written the way it
is read. Options that make no sense, such as a delimiter that is also the quote, panic when
the reader or writer is made.

#### bom

Writing: starts the output with a UTF-8 byte order mark, which Excel needs to read the
text as UTF-8.

#### case_insensitive_headers

Reading: match header column names ASCII case-insensitively (`Name`, `name`, `NAME`).
Original header casing is preserved in `header()` and `next_map()`.

#### comment

Reading: skips lines that start with this byte, such as `#`. 0 turns comments off.

#### delimiter

The byte between fields: `,` by default, `;` or `\t` for other dialects.

#### escape

Optional escape byte (such as `'\\'` for MySQL/PostgreSQL CSV exports). `0` turns
backslash-style escaping off and uses RFC 4180 doubled quotes only.

#### header

Reading: whether the first row is the header. A `Reader` then keeps it in `header` instead
of returning it, and can hand out rows by column name.

#### line_ending

Writing: the text after every row. Must be `"\r\n"`, `"\n"`, or `"\r"`. RFC 4180 asks for
`"\r\n"`; `"\n"` is the other common choice.

#### max_fields

Reading: maximum number of fields allowed in a single row (`100_000` by default; `0` for
unlimited).

#### max_row_size

Reading: maximum bytes allowed for a single row (16 MiB by default; `0` for unlimited).
Prevents unbounded memory growth on untrusted input with unclosed quotes or missing newlines.

#### max_rows

Reading: maximum number of data rows to read (`1_000_000` by default; `0` for unlimited).
With `header: true`, the header row does not count toward this limit.

#### quote

The byte that quotes a field. Inside a quoted field it is written twice unless `escape`
is set.

#### quote_all

Writing: quotes every field, not only the ones that need it. Equivalent to
`quote_style: QuoteStyle.always`.

#### quote_style

Writing: quote policy (`minimal`, `always`, `non_numeric`, or `never`).

#### quoting

Whether quoting is enabled. Set to `false` for raw unquoted formats (such as raw TSV)
where literal quote bytes are treated as ordinary data.

#### skip_empty_lines

Reading: skips lines that are empty. When false an empty line is a row with one empty
field.

#### skip_rows

Reading: number of raw physical lines to skip at the start of the input (after any UTF-8
BOM and before the header or first data row), useful for report preambles.

#### strict

Reading: every row must have as many fields as the first row, and quotes must follow
RFC 4180 exactly.

#### trim

Reading: removes spaces and tabs around unquoted fields, and allows them around quoted
fields.

#### excel

Microsoft Excel UTF-8 CSV dialect (comma-delimited, `\r\n` line endings, UTF-8 BOM).

#### semicolon

Semicolon-delimited CSV dialect commonly used in European Excel exports.

#### tsv

Tab-separated values with standard quoting and `\n` line endings.

#### tsv_raw

Raw unquoted tab-separated values with `\n` line endings (`quoting: false`).

#### unix

Standard comma-delimited CSV with Unix `\n` line endings.

```js
// Reads CSV one row at a time, from text in memory, a byte slice, a file, or any `io.Reader`.
+ class Reader {
    // The line the last row that was read starts on, counting from one.
    ~ line: uint
    // The 1-based index of the current/last data record (excludes the header row, comments, and skipped empty lines; 0 before any data record is read).
    ~ record: uint

    // Closes the file that `open` opened. Rows that were not read yet are not returned.
    + fn close() void
    // Returns the index of the column with this name in the header, for `row[index]` or `field(index)`.
    + fn column(name: String) uint !Error
    // Creates a reusable `RowDecoder[T]` that resolves every column index once against the reader's header, avoiding hash-map lookups and row-array allocations on every row.
    + fn decoder[T]() RowDecoder[T] !Error
    // Creates a reusable positional `RowDecoder[T]` for headerless CSVs, mapping non-skipped fields of `T` to columns `0, 1, 2, ...` in declaration order.
    + fn decoder_positional[T]() RowDecoder[T]
    // Iterates every remaining row, invoking `on_row` with a zero-copy `Row` view without allocating row arrays or heap closures. Return `false` from `on_row` to stop early.
    + fn each_row(on_row: local fn(Row)(bool)) void !Error
    // Returns field `index` of the last row, or `null` when it has no such field.
    + fn field(index: uint) ?String
    // Parses field `index` of the last row directly into `T` (`String`, any integer type, `f32`/`f64`, `bool`, any `enum`, or a nullable one of those).
    + fn field_as[T](index: uint) T !Error
    // Parses the field for column `name` of the last row directly into `T`.
    + fn field_as_by_name[T](name: String) T !Error
    // Returns the field for column `name` of the last row, or `null` when the row is shorter than that column.
    + fn field_by_name(name: String) ?String !Error
    // Returns field `index` of the last row as a byte slice without allocating a `String`, or `null` when it has no such field.
    + fn field_bytes(index: uint) ?&[u8]
    // Returns the bytes of the field for column `name` of the last row, or `null` when the row is shorter than that column.
    + fn field_bytes_by_name(name: String) ?&[u8] !Error
    // Returns the number of fields of the last row.
    + get field_count: uint
    // Writes field `index` of the last row into `out`, which is cleared first, and returns whether the field existed.
    + fn field_into(index: uint, out: ByteBuffer) bool
    // Returns the line and column where field `index` of the last row starts, counting from one; the position of the row itself when it has no such field.
    + fn field_position(index: uint) (uint, uint)
    // Creates a reader over a byte slice.
    + static fn from_bytes(data: local &[u8], options: ?Options (null)) Reader
    // Creates a reader over text that is already in memory. The text is not copied, and the fields it returns are views of it.
    + static fn from_string(text: String, options: ?Options (null)) Reader
    // Returns whether the header contains a column named `name`.
    + fn has_column(name: String) bool !Error
    // Returns the header row: empty without the `header` option (or `set_header`), or when the input is empty.
    + fn header() Array[String] !Error
    // Creates a reader over any `io.Reader`, such as a `fs.FileStream` or a socket.
    + static fn new(source: Reader, options: ?Options (null), chunk_size: uint (65536)) Reader
    // Returns the next row, or `null` after the last one.
    + fn next() ?Array[String] !Error
    // Reads the next row into `row`, which is cleared first, and returns whether there was one.
    + fn next_into(row: Array[String]) bool !Error
    // Returns the next row as a map from column name to field, or `null` after the last one.
    + fn next_map() ?Map[String] !Error
    // Reads the next row into `map`, which is cleared first, and returns whether there was one.
    + fn next_map_into(map: Map[String]) bool !Error
    // Reads the next row without making its fields, and returns whether there was one.
    + fn next_row() bool !Error
    // Returns the next row as an object of your own class or struct, or `null` after the last one.
    + fn next_to[T]() ?T !Error
    // Opens a file and reads it `chunk_size` bytes at a time.
    + static fn open(path: String, options: ?Options (null), chunk_size: uint (65536)) Reader !Error
    // Resets this reader to read from a new `io.Reader`, reusing internal buffers and span storage.
    + fn reset(source: Reader, options: ?Options (null)) void
    // Resets this reader to read from a byte slice snapshot, reusing internal buffers and span storage.
    + fn reset_bytes(data: local &[u8], options: ?Options (null)) void
    // Resets this reader to read from `text` in memory without copying, reusing internal buffers and span storage.
    + fn reset_string(text: String, options: ?Options (null)) void
    // Returns a zero-copy `Row` view of the last row read by `next_row`.
    + fn row() Row
    // Supplies column names manually for a headerless CSV input.
    + fn set_header(names: Array[String]) void
}
```

### Reader

Reads CSV one row at a time, from text in memory, a byte slice, a file, or any `io.Reader`.

Fields are views of the input: a row costs one array, and only a quoted field with a doubled
quote or escape inside is copied. `next_row` with `field`, `field_bytes`, `field_into`, and
`field_as` go further and avoid allocating arrays or strings for unused or numeric fields.
A source is read in chunks; a chunk stays in memory while a field of it is in use, so a file
of any size can be read. A row may run over chunk boundaries and over as many lines as it
likes, within the configured `max_row_size`, `max_fields`, and `max_rows` limits.

```valk
let reader = csv.Reader.open("users.csv", csv.Options { header: true }) ! panic("%{E.message}")
while true {
    let row = reader.next_map() ! panic("%{E.message} at line %{E.line}")
    if !isset(row) : break
    println(row.get("email") !? "")
}
```

#### line

The line the last row that was read starts on, counting from one.

#### record

The 1-based index of the current/last data record (excludes the header row, comments, and
skipped empty lines; 0 before any data record is read).

#### close

Closes the file that `open` opened. Rows that were not read yet are not returned.

A reader over another source leaves closing it to its owner.

#### column

Returns the index of the column with this name in the header, for `row[index]` or
`field(index)`.

Throws `header` when there is no such column, or no header.

#### decoder

Creates a reusable `RowDecoder[T]` that resolves every column index once against the
reader's header, avoiding hash-map lookups and row-array allocations on every row.

Needs the `header` option (or `set_header`). Validates that all required fields of `T`
exist in the header when a header is present.

#### decoder_positional

Creates a reusable positional `RowDecoder[T]` for headerless CSVs, mapping non-skipped
fields of `T` to columns `0, 1, 2, ...` in declaration order.

#### each_row

Iterates every remaining row, invoking `on_row` with a zero-copy `Row` view without
allocating row arrays or heap closures. Return `false` from `on_row` to stop early.

#### field

Returns field `index` of the last row, or `null` when it has no such field.

A view of the input unless the field needs unescaping. It stays valid after the next read.

#### field_as

Parses field `index` of the last row directly into `T` (`String`, any integer type,
`f32`/`f64`, `bool`, any `enum`, or a nullable one of those).

Numeric, boolean, and enum fields are parsed directly from the field bytes without
allocating a `String`. Throws `fields` when `index` is out of range, or `type` when the
text does not convert to `T`.

#### field_as_by_name

Parses the field for column `name` of the last row directly into `T`.

Throws `header` when there is no header or no column with that name, `fields` when the row
is shorter than that column, or `type` when the text does not convert to `T`.

#### field_by_name

Returns the field for column `name` of the last row, or `null` when the row is shorter
than that column.

Throws `header` when there is no header or no column with that name.

#### field_bytes

Returns field `index` of the last row as a byte slice without allocating a `String`, or
`null` when it has no such field.

For fields that contain escaped quotes or escape sequences, the returned slice points into
an internal reusable buffer and stays valid until the next read or escaped field access.

#### field_bytes_by_name

Returns the bytes of the field for column `name` of the last row, or `null` when the row
is shorter than that column.

Throws `header` when there is no header or no column with that name.

#### field_count

Returns the number of fields of the last row.

#### field_into

Writes field `index` of the last row into `out`, which is cleared first, and returns
whether the field existed.

Reusing a `ByteBuffer` avoids per-field allocations even for escaped quoted fields.

#### field_position

Returns the line and column where field `index` of the last row starts, counting from
one; the position of the row itself when it has no such field.

#### from_bytes

Creates a reader over a byte slice.

Takes a single immutable snapshot of `data` so returned field views stay safe even if the
caller later mutates or reuses the source buffer.

#### from_string

Creates a reader over text that is already in memory. The text is not copied, and the
fields it returns are views of it.

#### has_column

Returns whether the header contains a column named `name`.

#### header

Returns the header row: empty without the `header` option (or `set_header`), or when the
input is empty.

#### new

Creates a reader over any `io.Reader`, such as a `fs.FileStream` or a socket.

The source is read `chunk_size` bytes at a time, at least 4.

#### next

Returns the next row, or `null` after the last one.

Empty lines are skipped unless `skip_empty_lines` is off, and so are comment lines when a
`comment` byte is set. With the `header` option on, the first row is the header, which
`header` returns, and never comes out of here.

#### next_into

Reads the next row into `row`, which is cleared first, and returns whether there was one.

The same array can take every row in turn, so reading a file allocates nothing per row
besides the fields that need unescaping. Otherwise it behaves like `next`.

#### next_map

Returns the next row as a map from column name to field, or `null` after the last one.

Needs the `header` option (or `set_header`). A row that is shorter than the header leaves
its missing columns out of the map, and fields past the end of the header are dropped;
strict mode turns both into an error.

#### next_map_into

Reads the next row into `map`, which is cleared first, and returns whether there was one.

Mirrors `next_into`: reusing the same map across rows avoids allocating a new map or
intermediate row array per row. Needs the `header` option (or `set_header`).

#### next_row

Reads the next row without making its fields, and returns whether there was one.

`field`, `field_bytes`, `field_into`, `field_as`, and `field_count` read the row until the
next read. This is the cheapest way through a file when you do not need every field.
Otherwise it behaves like `next`.

```valk
while reader.next_row() ! panic("%{E.message} at line %{E.line}") {
    println(reader.field(2) ?? "")
}
```

#### next_to

Returns the next row as an object of your own class or struct, or `null` after the last
one.

Needs the `header` option (or `set_header`): every field of `T` is read lazily from its
column without allocating an intermediate row array. For tight loops over many rows,
`decoder[T]()` resolves column indices once up front for zero map lookups per row.

```valk
while true {
    let user = reader.next_to[User]() ! panic("%{E.message} at line %{E.line}")
    if !isset(user) : break
}
```

#### open

Opens a file and reads it `chunk_size` bytes at a time.

The file closes automatically when it has been read to the end; `close` closes it sooner.

#### reset

Resets this reader to read from a new `io.Reader`, reusing internal buffers and span storage.

Closes any file previously opened with `open`. When `options` is `null`, the existing
options are preserved.

#### reset_bytes

Resets this reader to read from a byte slice snapshot, reusing internal buffers and span
storage.

Closes any file previously opened with `open`. When `options` is `null`, the existing
options are preserved.

#### reset_string

Resets this reader to read from `text` in memory without copying, reusing internal buffers
and span storage.

Closes any file previously opened with `open`. When `options` is `null`, the existing
options are preserved.

#### row

Returns a zero-copy `Row` view of the last row read by `next_row`.

#### set_header

Supplies column names manually for a headerless CSV input.

After calling `set_header`, column-based APIs (`next_map`, `next_map_into`, `next_to`,
`decoder`, `column`, `has_column`, `field_by_name`) use `names` without consuming the
first row of the input as a header.

```js
// A zero-copy view of the `Reader`'s current row.
+ struct Row {
    // Returns field `index` of this row, or `null` when out of range.
    + fn field(index: uint) ?String
    // Parses field `index` of this row directly into `T`.
    + fn field_as[T](index: uint) T !Error
    // Parses the field for column `name` of this row directly into `T`.
    + fn field_as_by_name[T](name: String) T !Error
    // Returns the field for column `name` of this row, or `null` when the row is shorter than that column.
    + fn field_by_name(name: String) ?String !Error
    // Returns field `index` of this row as a byte slice without allocating a `String`.
    + fn field_bytes(index: uint) ?&[u8]
    // Returns the bytes of the field for column `name` of this row, or `null` when the row is shorter.
    + fn field_bytes_by_name(name: String) ?&[u8] !Error
    // Writes field `index` of this row into `out`, which is cleared first, and returns whether it existed.
    + fn field_into(index: uint, out: ByteBuffer) bool
    // Returns the 1-based line and column where field `index` starts.
    + fn field_position(index: uint) (uint, uint)
    // Number of fields in this row.
    + get length: uint
    // 1-based line number where this row started.
    + get line: uint
    // 1-based data record index of this row (excludes the header row, comments, and skipped empty lines).
    + get record: uint
    // Copies all fields of this row into a new `Array[String]`.
    + fn to_array() Array[String]
}
```

### Row

A zero-copy view of the `Reader`'s current row.

Obtained from `reader.row()` or passed to the callback of `each_row`. Valid until the reader
advances to the next row or is reset; `String` values returned by `field` / `field_by_name` /
`to_array` remain valid afterwards.

#### field

Returns field `index` of this row, or `null` when out of range.

#### field_as

Parses field `index` of this row directly into `T`.

#### field_as_by_name

Parses the field for column `name` of this row directly into `T`.

#### field_by_name

Returns the field for column `name` of this row, or `null` when the row is shorter than that column.

#### field_bytes

Returns field `index` of this row as a byte slice without allocating a `String`.

#### field_bytes_by_name

Returns the bytes of the field for column `name` of this row, or `null` when the row is shorter.

#### field_into

Writes field `index` of this row into `out`, which is cleared first, and returns whether it existed.

#### field_position

Returns the 1-based line and column where field `index` starts.

#### length

Number of fields in this row.

#### line

1-based line number where this row started.

#### record

1-based data record index of this row (excludes the header row, comments, and skipped empty lines).

#### to_array

Copies all fields of this row into a new `Array[String]`.

```js
// Decodes rows from a `Reader` into objects of class or struct `T`.
+ class RowDecoder[T] {
    // Decodes the reader's current row (after `reader.next_row()` returned `true`) into `T`.
    + fn decode_current() T !Error
    // Reads the next row from the underlying `Reader` and decodes it into `T`, or returns `null` after the last row.
    + fn next() ?T !Error
    // Re-resolves column indices against the underlying `Reader`'s header after calling `reader.reset*()` or `reader.set_header(...)`, reusing internal storage.
    + fn reset() void !Error
}
```

### RowDecoder

Decodes rows from a `Reader` into objects of class or struct `T`.

Created via `reader.decoder[T]()` (by column name) or `reader.decoder_positional[T]()` (by
declaration order for headerless CSVs). Column indices are resolved once up front, so each row
decodes lazily with zero hash-map lookups, zero intermediate row arrays, and zero string
allocations for numeric, boolean, and enum fields.

```valk
let reader = csv.Reader.open("users.csv", csv.Options { header: true }) ! panic(E.message)
let dec = reader.decoder[User]() ! panic(E.message)
while true {
    let user = dec.next() ! panic("%{E.message} at line %{E.line}")
    if !isset(user) : break
    println(user.name)
}
```

#### decode_current

Decodes the reader's current row (after `reader.next_row()` returned `true`) into `T`.

#### next

Reads the next row from the underlying `Reader` and decodes it into `T`, or returns `null`
after the last row.

#### reset

Re-resolves column indices against the underlying `Reader`'s header after calling
`reader.reset*()` or `reader.set_header(...)`, reusing internal storage.

For positional decoders this is a no-op.

```js
// Writes CSV rows to any `io.Writer`: a `fs.FileStream`, a socket or a `ByteBuffer`.
+ class Writer {
    // Number of complete rows written since creation or the last `reset`.
    ~ rows_written: uint

    // Total bytes emitted since creation or the last `reset` (including buffered bytes not yet flushed).
    + get bytes_written: uint
    // Flushes any buffered rows and closes the file that `open` opened.
    + fn close() void !Error
    // Finishes the current streaming row started with `write_field` / `write_field_bytes` / `write_value` and writes the line ending.
    + fn end_row() void !Error
    // Writes the rows that are waiting to the destination.
    + fn flush() void !Error
    // Creates a writer that writes to `out`.
    + static fn new(out: Writer, options: ?Options (null), buffer_size: uint (FLUSH_SIZE)) Writer
    // Opens (creating or truncating) a file for writing CSV rows.
    + static fn open(path: String, options: ?Options (null), buffer_size: uint (FLUSH_SIZE)) Writer !Error
    // Resets this writer to write to a new `io.Writer`, reusing its internal buffer when possible.
    + fn reset(out: Writer, options: ?Options (null)) void
    // Writes a single field into the current streaming row. Call `end_row` after the last field of each row.
    + fn write_field(text: String) void !Error
    // Writes a single byte-slice field into the current streaming row without allocating a `String`. Call `end_row` after the last field of each row.
    + fn write_field_bytes(data: local &[u8]) void !Error
    // Writes the column names of the fields of `T` as a row: the header for `write_object`.
    + fn write_header_of[T]() void !Error
    // Writes one map row using `columns` for column order; missing keys are written as empty fields. Does not allocate an intermediate row array.
    + fn write_map(row: Map[String], columns: Array[String]) void !Error
    // Writes multiple map rows using `columns` for column order.
    + fn write_maps(rows: Array[Map[String]], columns: Array[String]) void !Error
    // Writes the fields of a class or struct as one row, in the order they are declared.
    + fn write_object(item: $T) void !Error
    // Writes every object in `items` as a row.
    + fn write_objects(items: Array[$T]) void !Error
    // Writes one row.
    + fn write_row(fields: Array[String]) void !Error
    // Writes one row from byte slices without allocating `String`s.
    + fn write_row_bytes(fields: local &[&[u8]]) void !Error
    // Writes rows one after the other.
    + fn write_rows(rows: Array[Array[String]]) void !Error
    // Writes a single typed value (`String`, integer, float, `bool`, `enum`, or nullable) into the current streaming row without intermediate string allocations. Respects `QuoteStyle.non_numeric` based on the value's static type. Call `end_row` after the last field of each row.
    + fn write_value(value: $V) void !Error
}
```

### Writer

Writes CSV rows to any `io.Writer`: a `fs.FileStream`, a socket or a `ByteBuffer`.

Rows are collected and passed on in large writes, so call `flush` (or `close` for `Writer.open`)
after the last one. A `ByteBuffer` is written into directly and needs no flush.

A field is quoted only when it has to be: when it holds the delimiter, the quote, `\r` or
`\n`, an active `escape` byte, or starts or ends with a space or a tab, which a reader that
trims would lose. A quote inside a quoted field is written twice (or escaped with `escape`).
A row of one empty field is written as `""`, so it does not become an empty line, and a row
whose first field starts with the `comment` byte has that field quoted.

```valk
let writer = csv.Writer.open("out.csv") ! panic("%{E.message}")
writer.write_row(.{ "name", "age" }) ! panic("%{E.message}")
writer.write_row(.{ "ada", 36 }) ! panic("%{E.message}")
writer.close() ! panic("%{E.message}")
```

#### rows_written

Number of complete rows written since creation or the last `reset`.

#### bytes_written

Total bytes emitted since creation or the last `reset` (including buffered bytes not yet flushed).

#### close

Flushes any buffered rows and closes the file that `open` opened.

A writer created with `new` flushes its buffer and leaves closing the underlying `io.Writer`
to its owner. Calling `close` again does nothing.

#### end_row

Finishes the current streaming row started with `write_field` / `write_field_bytes` /
`write_value` and writes the line ending.

#### flush

Writes the rows that are waiting to the destination.

#### new

Creates a writer that writes to `out`.

Buffered writers flush automatically once `buffer_size` bytes have collected (at least 1).
A `ByteBuffer` is written into directly.

#### open

Opens (creating or truncating) a file for writing CSV rows.

Call `close` when finished to flush buffered rows and release the file descriptor.

#### reset

Resets this writer to write to a new `io.Writer`, reusing its internal buffer when possible.

Closes any file previously opened with `open` without flushing (call `flush` or `close`
first to commit pending rows). When `options` is `null`, the existing options are preserved.

#### write_field

Writes a single field into the current streaming row. Call `end_row` after the last field
of each row.

#### write_field_bytes

Writes a single byte-slice field into the current streaming row without allocating a
`String`. Call `end_row` after the last field of each row.

#### write_header_of

Writes the column names of the fields of `T` as a row: the header for `write_object`.

Respects `$tag(csv: "Header Name")` to rename a column and `$tag(csv: "-")` to skip a field.

#### write_map

Writes one map row using `columns` for column order; missing keys are written as empty
fields. Does not allocate an intermediate row array.

#### write_maps

Writes multiple map rows using `columns` for column order.

#### write_object

Writes the fields of a class or struct as one row, in the order they are declared.

Formats values directly into the writer buffer without allocating an intermediate row
array or temporary strings for numbers, bools, or enums. Fields tagged with `$tag(csv: "-")`
are skipped.

#### write_objects

Writes every object in `items` as a row.

#### write_row

Writes one row.

Throws `io` when the destination fails, which may happen on a later row than the one that
did not arrive, because rows are collected before they are written.

#### write_row_bytes

Writes one row from byte slices without allocating `String`s.

#### write_rows

Writes rows one after the other.

#### write_value

Writes a single typed value (`String`, integer, float, `bool`, `enum`, or nullable) into
the current streaming row without intermediate string allocations. Respects
`QuoteStyle.non_numeric` based on the value's static type. Call `end_row` after the last
field of each row.
