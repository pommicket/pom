# Parsing tests

These tests only check that key-value pairs are parsed correctly.
They do not test merging, number/list parsing, or schema validation.

Each test `x` consists of two files, `x.pom` and `x.flat.pom`. These
files should produce the exact same schema, but `x.flat.pom` is formatted
in a simple way without any section headers, and only using doubly-quoted single-line strings.
