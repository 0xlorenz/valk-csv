
# Documentation

Namespaces: [main](#main)

---

# main

## Functions for 'main'

```js
// Reads headerless CSV bytes into objects of class or struct `T` by mapping non-skipped fields in declaration order to columns `0, 1, 2, ...`.
+ fn decode_bytes_positional[T](data: local &[u8], options: ?Options (null)) Array[T] !Error
// Reads CSV bytes whose first row is a header into objects of class or struct `T`.
+ fn decode_bytes_to[T](data: local &[u8], options: ?Options (null)) Array[T] !Error
// Reads headerless CSV bytes into objects of class or struct `T` using caller-supplied `columns` as the column names.
+ fn decode_bytes_with_header[T](data: local &[u8], columns: Array[String], options: ?Options (null)) Array[T] !Error
// Reads headerless CSV text into objects of class or struct `T` by mapping non-skipped fields in declaration order to columns `0, 1, 2, ...`.
+ fn decode_positional[T](text: String, options: ?Options (null)) Array[T] !Error
// Reads CSV text whose first row is a header into objects of your own class or struct.
+ fn decode_to[T](text: String, options: ?Options (null)) Array[T] !Error
// Reads headerless CSV text into objects of class or struct `T` using caller-supplied `columns` as the column names.
+ fn decode_with_header[T](text: String, columns: Array[String], options: ?Options (null)) Array[T] !Error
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
// Reads CSV text whose first row is a header into one map per row, from column name to field.
+ fn parse_maps(text: String, options: ?Options (null)) Array[Map[String]] !Error
// Reads CSV bytes whose first row is a header into one map per row, from column name to field.
+ fn parse_maps_bytes(data: local &[u8], options: ?Options (null)) Array[Map[String]] !Error
```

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

```js
// How CSV is read and written: the dialect.
+ class Options {
    // Writing: starts the output with a UTF-8 byte order mark, which Excel needs to read the text as UTF-8.
    + bom: bool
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
    // Writing: quotes every field, not only the ones that need it.
    + quote_all: bool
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
}
```

```js
// Reads CSV one row at a time, from text in memory, a byte slice, a file, or any `io.Reader`.
+ class Reader {
    // The line the last row that was read starts on, counting from one.
    ~ line: uint

    // Closes the file that `open` opened. Rows that were not read yet are not returned.
    + fn close() void
    // Returns the index of the column with this name in the header, for `row[index]` or `field(index)`.
    + fn column(name: String) uint !Error
    // Creates a reusable `RowDecoder[T]` that resolves every column index once against the reader's header, avoiding hash-map lookups and row-array allocations on every row.
    + fn decoder[T]() RowDecoder[T] !Error
    // Creates a reusable positional `RowDecoder[T]` for headerless CSVs, mapping non-skipped fields of `T` to columns `0, 1, 2, ...` in declaration order.
    + fn decoder_positional[T]() RowDecoder[T]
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
    // Supplies column names manually for a headerless CSV input.
    + fn set_header(names: Array[String]) void
}
```

```js
// Decodes rows from a `Reader` into objects of class or struct `T`.
+ class RowDecoder[T] {
    // Decodes the reader's current row (after `reader.next_row()` returned `true`) into `T`.
    + fn decode_current() T !Error
    // Reads the next row from the underlying `Reader` and decodes it into `T`, or returns `null` after the last row.
    + fn next() ?T !Error
}
```

```js
// Writes CSV rows to any `io.Writer`: a `fs.FileStream`, a socket or a `ByteBuffer`.
+ class Writer {
    // Flushes any buffered rows and closes the file that `open` opened.
    + fn close() void !Error
    // Finishes the current streaming row started with `write_field` / `write_field_bytes` and writes the line ending.
    + fn end_row() void !Error
    // Writes the rows that are waiting to the destination.
    + fn flush() void !Error
    // Creates a writer that writes to `out`.
    + static fn new(out: Writer, options: ?Options (null), buffer_size: uint (FLUSH_SIZE)) Writer
    // Opens (creating or truncating) a file for writing CSV rows.
    + static fn open(path: String, options: ?Options (null), buffer_size: uint (FLUSH_SIZE)) Writer !Error
    // Writes a single field into the current streaming row. Call `end_row` after the last field of each row.
    + fn write_field(text: String) void !Error
    // Writes a single byte-slice field into the current streaming row without allocating a `String`. Call `end_row` after the last field of each row.
    + fn write_field_bytes(data: local &[u8]) void !Error
    // Writes the column names of the fields of `T` as a row: the header for `write_object`.
    + fn write_header_of[T]() void !Error
    // Writes one map row using `columns` for column order; missing keys are written as empty fields. Does not allocate an intermediate row array.
    + fn write_map(row: Map[String], columns: Array[String]) void !Error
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
}
```
