# valk-csv

Fast, streaming RFC 4180 CSV for Valk — parse files of any size directly into typed classes, auto-detect dialects, and scan fields with zero per-row allocations.

**[Example](example/) · [API Reference](docs/api.md) · [Full API](docs/api-full.md)**

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-csv
```

## Quick start

```rust
use csv
use valk.fs

class Product {
    sku: String `csv: "SKU"`
    name: String `csv: "Product Name"`
    price: f64
    stock: uint (0)
    note: ?String
    internal_id: uint (0) `csv: "-"`
}

let text = fs.read("products.csv") ! panic("Cannot read file")

// Parse rows, or decode straight into a typed class by header name
let rows = csv.parse(text) ! panic("%{E.message} at line %{E.line}")
let products = csv.decode_to[Product](text) ! panic("%{E.message} at line %{E.line}")

// Encode back out with headers (zero intermediate strings for numbers/bools/enums)
fs.write("products.csv", csv.encode_of(products)) ! panic("Cannot write file")
```

Stream files of any size with constant memory using a `Reader` and `RowDecoder[T]` (resolving columns once):

```rust
let reader = csv.Reader.open("orders.csv", csv.Options { header: true }) ! panic(E.message)
let dec = reader.decoder[Order]() ! panic(E.message)
while true {
    let order = dec.next() ! panic("%{E.message} at line %{E.line}")
    if !isset(order) : break
    println(order.id)
}
```

## Highlights

- **Typed classes, structs & enums** — Map columns by header name, position (`decode_positional`), or `csv` field tags into strings, integers, floats, bools, nullables, defaults, and integer/string enums.
- **Constant-memory streaming** — Read files, strings, byte slices, or any `io.Reader` chunk by chunk with `Reader`, `RowDecoder[T]`, or zero-allocation `each_row` callbacks.
- **Zero-copy field scanning** — `next_row()` parses spans lazily; read only what you need via `field_bytes`, `field_as[T]`, `field_into`, `row()`, or `*_by_name` without allocating strings.
- **Dialects & auto-sniffing** — Presets (`tsv`, `tsv_raw`, `excel`, `semicolon`, `unix`), custom delimiters/quotes/escapes/comments/BOM, four `QuoteStyle` modes, and zero-copy `csv.sniff` / `sniff_file`.
- **Flexible buffered writing** — Stream arrays, maps, or typed objects to `String`, files, or any `io.Writer` with reusable `Writer.reset()` and direct field writers (`write_field_bytes`, `write_value`).
- **Hardened & precise errors** — Pure Valk with zero external dependencies, configurable DoS limits (`max_row_size`, `max_fields`, `max_rows`), and character-accurate `line`/`column` diagnostics.

<details>
<summary><strong>Ergonomic vs. high-performance APIs</strong></summary>

| Task | Ergonomic API | High-Performance API |
| :--- | :--- | :--- |
| Parse rows | `csv.parse(text)`, `parse_bytes(slice)`, `parse_file(path)` | `Reader.next_row()` + `row()`, `field_bytes(i)`, `field_into(i, buf)`, `field_as[T](i)` |
| Callback stream | `csv.each_row(data, cb)`, `each_row_file(path, cb)` | `Reader.each_row(cb)` (zero-copy `Row` view, `local fn` callback, no closure alloc) |
| Reuse handles | `Reader.next()`, `Reader.next_map()` | `next_into(row)`, `next_map_into(map)`, `reset*()`, `Writer.reset()` |
| Decode structs | `csv.decode_to[T](text)`, `decode_file[T](path)` | `Reader.decoder[T]()` (`RowDecoder[T]` with `reset()` — resolves columns once) |
| Headerless structs | `decode_positional[T]`, `decode_with_header[T]` | `Reader.decoder_positional[T]()`, `Reader.set_header(cols)` |
| Write rows | `encode(rows)`, `encode_maps`, `write_file`, `write_maps_file` | `encode_into`, `Writer.write_row_bytes`, `write_field_bytes` / `write_value` + `end_row` |
| Write structs | `encode_of(items)`, `write_objects_file(path, items)` | `encode_of_into(items, out)`, `Writer.write_header_of[T]`, `write_object` / `write_objects` |
| Detect dialect | `csv.sniff(sample)`, `csv.sniff_file(path)` | Zero-copy slice sniffer (`delimiter`, `quote`, `line_ending`, `header`, `bom`) |

</details>

<details>
<summary><strong>Options, field tags, parsing rules &amp; errors</strong></summary>

| Option | Default | Description |
| :--- | :--- | :--- |
| `delimiter` / `quote` / `escape` | `,` / `"` / `0` | Field delimiter, quote byte, and optional escape byte (e.g. `'\\'`). |
| `quoting` / `strict` / `trim` | `true` / `false` / `false` | Enable quoting; enforce equal row widths & RFC 4180 quotes; trim spaces/tabs. |
| `header` / `case_insensitive_headers` | `false` / `false` | First row is header; ASCII case-insensitive column lookup. |
| `skip_rows` / `skip_empty_lines` / `comment` | `0` / `true` / `0` | Skip raw leading lines, empty lines, or lines starting with `comment` (e.g. `#`). |
| `max_row_size` / `max_fields` / `max_rows` | `16 MiB` / `100k` / `1M` | Safety limits (`0` = unlimited). |
| `line_ending` / `quote_style` / `quote_all` / `bom` | `"\r\n"` / `.minimal` / `false` / `false` | Output line ending, `QuoteStyle` (`.minimal`, `.always`, `.non_numeric`, `.never`), and UTF-8 BOM. |

- **Field tags**: `` `csv: "Header Name"` `` / `$tag(csv: "Header Name")` maps to a custom column on read & write; `` `csv: "-"` `` omits on write and fills default on decode.
- **Types**: `bool` accepts `true`/`false`, `yes`/`no`, `1`/`0` (any case); enums decode by variant name, string value, or integer; empty fields map to `null` (nullable) or field defaults.
- **Parsing**: Handles mixed `\r\n`/`\n`/`\r`, multi-line quoted fields across chunks, UTF-8 BOMs, and lenient Python-compatible quoting when `strict: false`. Multi-byte delimiters are not supported.
- **Errors**: `.syntax`, `.fields`, `.header`, `.type`, `.io`, and `.limit`, each carrying `E.message`, `E.line`, and character-based `E.column`.

</details>

## Development

```sh
make test                    # Run the test suite
make example                 # Run the included example
make lint                    # Lint with --deny-warnings
make docs                    # Regenerate docs/api.md and docs/api-full.md
python3 tests/crosscheck.py  # Regenerate Python csv interop samples
```

## License

[MIT](LICENSE).
