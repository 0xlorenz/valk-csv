# valk-csv

CSV for [Valk](https://valk-lang.dev): reading and writing RFC 4180 (and common dialects), row by
row from a file of any size, and straight into and out of your own classes. Purely written in Valk,
with no os-package dependencies.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-csv
```

## Example

```rust
use csv
use valk.fs

class Product {
    sku: String
    name: String
    price: f64
    stock: uint (0)
    note: ?String
}

let text = fs.read("products.csv") ! panic("Cannot read the file")

// Rows of fields
let rows = csv.parse(text) ! panic("%{E.message} at line %{E.line}")
println(rows[1][0])

// Or straight into a class, by the names in the header row
let products = csv.decode_to[Product](text) ! panic("%{E.message} at line %{E.line}")
println(products[0].price)

// And back out, with a header row
fs.write("products.csv", csv.encode_of(products)) ! panic("Cannot write the file")
```

## Simple vs High-Performance APIs

`valk-csv` provides both ergonomic one-call helpers and safe, low-allocation streaming APIs:

| Task | Simple API | High-Performance API |
|---|---|---|
| Parse rows | `csv.parse(text)` / `csv.parse_bytes(slice)` / `csv.parse_file(path)` | `Reader.next_row()` + `row()` / `field_bytes(i)` / `field_into(i, buf)` / `field_as[T](i)` |
| Stream with callback | `csv.each_row(data, cb)` / `csv.each_row_file(path, cb)` | `Reader.each_row(cb)` (zero-copy `Row` view, `local fn` callback, no closure alloc) |
| Reuse handles | `Reader.next()` / `Reader.next_map()` | `Reader.next_into(row)` / `next_map_into(map)` / `reset*()` / `Writer.reset()` |
| Decode structs | `csv.decode_to[T](text)` / `csv.decode_file[T](path)` | `Reader.decoder[T]()` (`RowDecoder[T]` with `reset()` — resolves columns once) |
| Headerless structs | `csv.decode_positional[T](text)` / `csv.decode_with_header[T](text, cols)` | `Reader.decoder_positional[T]()` / `Reader.set_header(cols)` |
| Write rows | `csv.encode(rows)` / `csv.encode_maps(rows, cols)` / `csv.write_file(path, rows)` | `csv.encode_into(rows, out)` / `Writer.write_row_bytes` / `write_field_bytes` / `write_value` + `end_row` |
| Write structs | `csv.encode_of(items)` / `csv.write_objects_file(path, items)` | `csv.encode_of_into(items, out)` / `Writer.write_object(item)` / `Writer.write_objects(items)` |
| Detect dialect | `csv.sniff(sample)` / `csv.sniff_file(path)` | Zero-copy slice sniffer (`delimiter`, `quote`, `line_ending`, `header`, `bom`) |

Both API sets enforce the same bounds checks, checked buffer-growth arithmetic, and configurable
DoS limits (`max_row_size`, `max_fields`, `max_rows`).

## Big files & Streaming

A `Reader` holds one chunk of the input and the row it is reading, so a file of any size fits.
It reads from a file, from text, from a byte slice, or from any `io.Reader`, such as a socket or
`io.stdin()`:

```rust
let reader = csv.Reader.open("orders.csv", csv.Options { header: true }) ! panic("%{E.message}")
let dec = reader.decoder[Order]() ! panic("%{E.message}")
while true {
    let order = dec.next() ! panic("%{E.message} at line %{E.line}")
    if !isset(order) : break
    println(order.id)
}
```

- `Reader.open(path)` automatically closes its file handle upon reaching EOF; `close()` closes it
  early.
- `next()` returns an `Array[String]`, `next_map()` a `Map[String]`, and `next_to[T]()` an object
  of your class. All three return `null` after the last row.
- `next_into(row)` and `next_map_into(map)` clear and reuse caller-owned containers across rows.
- `next_row()` parses spans lazily without allocating strings; read only what you need with
  `field(i)`, `field_bytes(i)`, `field_into(i, buf)`, `field_as[T](i)`, `row()` (a zero-copy `Row`
  view), or by column name with `field_by_name(name)`, `field_bytes_by_name(name)`, and
  `field_as_by_name[T](name)`.
- `each_row(cb)` (and top-level `csv.each_row` / `csv.each_row_file`) streams rows to a
  `local fn(Row)(bool)` callback without allocating row arrays or closures; return `false` to stop
  early.
- `field_as[T](i)` parses integers, floats, bools, and enums directly from the field bytes without
  allocating a `String`.
- With `header: true` (or `reader.set_header(cols)` for headerless files): `reader.header()`
  returns the header row, `reader.has_column(name)` checks for a column, and `reader.column(name)`
  returns its index. Set `case_insensitive_headers: true` for ASCII case-insensitive column lookup.
- `reader.line` is the 1-based line number the last row started on, and `reader.record` is the
  1-based data record index (excluding the header, comments, and skipped empty lines).
- `csv.Reader.new(source, options, chunk_size)` reads any `io.Reader`, `csv.Reader.from_string(text)`
  reads text without copying, and `csv.Reader.from_bytes(slice)` snapshots any `local &[u8]`.
- Reuse a `Reader` (and `RowDecoder[T]`) across multiple inputs with `reset(source)`,
  `reset_string(text)`, `reset_bytes(slice)`, and `dec.reset()`.

File convenience helpers: `csv.parse_file(path)`, `csv.parse_maps_file(path)`,
`csv.decode_file[T](path)`, `csv.decode_file_positional[T](path)`,
`csv.decode_file_with_header[T](path, cols)`, `csv.write_file(path, rows)`,
`csv.write_maps_file(path, rows, cols)`, and `csv.write_objects_file(path, items)`.

`csv.parse_maps(text)` and `csv.parse_maps_bytes(slice)` read an entire input into maps by header.

## Classes, Structs, and Enums

`decode_to[T]`, `decode_bytes_to[T]`, `next_to[T]`, and `RowDecoder[T]` map each field of a class
or struct from the column with its name (or by position with `decode_positional[T]` /
`decoder_positional[T]()`). Columns without a field are ignored. Supported field types:

- `String`, every integer type (`i8`..`i64`, `int`, `u8`..`u64`, `uint`), and `f32`/`f64`. Numbers
  may have spaces or tabs around them.
- `bool` from `true`/`false`, `yes`/`no`, or `1`/`0`, in any case.
- `enum` (integer-backed or `String`-backed): decoded by variant name, underlying string value, or
  underlying integer; written as the variant name (or string value for `String` enums).
- A nullable one of those: an empty field is `null`.
- A field with an explicit default gets the default when its column is missing or the field is
  empty. Any other field must have a column (validated even on header-only CSVs), and a value that
  does not convert throws `type` with the line and column of the field.

`encode_of(items)`, `encode_of_into(items, out)`, and `Writer.write_header_of[T]()` /
`write_object(item)` / `write_objects(items)` format fields directly into the writer buffer in
declaration order with zero intermediate arrays or strings for numbers, bools, or enums.

### Field tags

Field metadata tags customize column headers and skipping:

```rust
class Product {
    sku: String `csv: "SKU"`
    name: String `csv: "Product Name"`
    price: f64 `csv: "Unit Price"`
    internal_id: uint (0) `csv: "-"`
}
```

- `` `csv: "Header Name"` `` or `$tag(csv: "Header Name")`: maps the field to a custom column header
  on both read and write.
- `` `csv: "-"` `` or `$tag(csv: "-")`: omits the field from headers and written rows, and fills
  its default value on decode.

## Writing

```rust
let writer = csv.Writer.open("out.csv") ! panic("%{E.message}")
writer.write_row(.{ "name", "age" }) ! panic("%{E.message}")
writer.write_row(.{ "ada", 36 }) ! panic("%{E.message}")
writer.close() ! panic("%{E.message}")
```

- `Writer.new(out, options, buffer_size)` writes to any `io.Writer` (flushing automatically at
  `buffer_size` bytes; a `ByteBuffer` is written directly). Call `flush()` after the last row.
  Reuse a writer across outputs with `reset(out, options)`; inspect `rows_written` and
  `bytes_written`.
- `Writer.open(path, options, buffer_size)` opens a file for writing; `close()` flushes and closes
  it.
- `write_field(text)` / `write_field_bytes(slice)` / `write_value(val)` + `end_row()` and
  `write_row_bytes(slices)` stream rows without allocating row arrays or strings.
- `write_map(row, columns)`, `write_maps(rows, columns)`, `encode_maps(rows, columns)`, and
  `encode_maps_into(rows, columns, out)` encode map rows symmetrically with `parse_maps`.
- `encode_into(rows, out)` and `encode_of_into(items, out)` write directly to any `io.Writer` and
  return the number of bytes written.

Quote policies (`quote_style: csv.QuoteStyle`):
- `minimal` (default): quotes a field only when needed (contains delimiter, quote, active `escape`,
  `\r`/`\n`, leading/trailing space or tab, a first field starting with `comment`, a very first
  field starting with a UTF-8 BOM, or a row with one empty field).
- `always`: quotes every field (same as `quote_all: true`).
- `non_numeric`: quotes non-numeric fields while leaving numbers unquoted when safe (typed writers
  use each field's static type).
- `never`: never quotes fields (escaping special bytes only if `escape` is set).

## Options & Dialect Sniffing

```rust
let options = csv.Options { delimiter: ';', header: true, trim: true }
let tsv = csv.Options.tsv(true)         // Presets: tsv(), tsv_raw(), excel(), semicolon(), unix()
let detected = csv.sniff(sample)        // Or csv.sniff_file("data.csv")
```

| Option | Default | |
|---|---|---|
| `delimiter` | `,` | The byte between fields: `;`, `\t`, `\|`, ... |
| `quote` | `"` | The byte that quotes a field. |
| `quoting` | `true` | Enables quoting; set `false` for raw unquoted TSV/CSV with literal quotes. |
| `escape` | `0` | Optional escape byte (e.g. `'\\'`); `0` uses doubled quotes only. |
| `header` | `false` | Reading: the first row is the header. |
| `case_insensitive_headers` | `false` | Reading: match header column names ASCII case-insensitively. |
| `skip_rows` | `0` | Reading: raw physical lines to skip after any BOM and before the header/data. |
| `trim` | `false` | Reading: removes spaces and tabs around unquoted fields, and allows them around quoted ones. |
| `skip_empty_lines` | `true` | Reading: when false, an empty line is a row of one empty field. |
| `comment` | `0` | Reading: skips lines that start with this byte, such as `#`. |
| `strict` | `false` | Reading: every row must have as many fields as the first, and quotes must follow RFC 4180. |
| `max_row_size` | `16 MiB` | Reading: max bytes per row (`0` = unlimited). |
| `max_fields` | `100000` | Reading: max fields per row (`0` = unlimited). |
| `max_rows` | `1000000` | Reading: max data rows (`0` = unlimited; header excluded). |
| `line_ending` | `"\r\n"` | Writing: `"\r\n"`, `"\n"`, or `"\r"`. |
| `quote_all` | `false` | Writing: quotes every field (equivalent to `quote_style: .always`). |
| `quote_style` | `.minimal` | Writing: `QuoteStyle.minimal`, `.always`, `.non_numeric`, or `.never`. |
| `bom` | `false` | Writing: starts with a UTF-8 byte order mark, which Excel needs. |

`csv.sniff(sample, delimiters)` and `csv.sniff_file(path, sample_size, delimiters)` auto-detect
`delimiter`, `quote`, `line_ending`, `header`, and `bom` directly from byte slices without per-field
allocations.

Options that cannot work (such as a delimiter equal to the quote, `quote_all` with `quoting: false`,
conflicting `quote_style`, or an invalid `line_ending`) panic when the reader or writer is made.

## What it reads

Quoted fields with the delimiter, doubled quotes or `escape` sequences, and line breaks inside them;
`\r\n`, `\n` and a lone `\r` as line ends, mixed freely; a last line with or without a line end; a
UTF-8 byte order mark at the start (without blocking on short non-BOM streams); empty fields and
empty lines. A quoted field may span any number of lines and chunk boundaries within `max_row_size`.

Outside strict mode it reads broken quoting the way Python's `csv` module does: a quote inside an
unquoted field is text, and text after a closing quote joins the field. A quoted field that is
never closed is always an error.

Not supported: multi-byte delimiters.

## Errors

`syntax` (quotes that break the rules), `fields` (a row of another length in strict mode, or out-of-range
field index), `header` (a missing header or column), `type` (a field that does not convert), `io`
(the source or destination failed, preserving the underlying I/O error), and `limit` (a configured
`max_row_size`, `max_fields`, or `max_rows` safety limit was exceeded), each with the `line` and
`column` where it happened. Columns count characters, not bytes.

```rust
csv.parse(text, csv.Options { strict: true }) ! {
    println(E.message + " at line " + E.line + ", column " + E.column)
    return
}
// This row has 2 fields, where the first row has 3 at line 4, column 1
```

## Development

`make test` runs the suite, `make example` runs the example, `make lint` checks the sources and
`make docs` regenerates the API documentation. `python3 tests/crosscheck.py` regenerates
`tests/python-samples.valk`, the samples read and written by Python's `csv` module.

## License

[MIT](LICENSE).
