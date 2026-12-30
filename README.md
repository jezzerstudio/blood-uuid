# uuid

UUID generation, parsing, and formatting for
[Blood](https://blood-lang.org/) 0.0.28 (pre-alpha; expect breakage as
the language moves). Version 4 only, plus the nil UUID.

## API

```blood
namespace app

pub fn main() needs { std.sys.Stdio, std.sys.Random } fails { std.sys.IoError, std.os.Errno } {
    provide { std.sys.Host } {
        let id = uuid.v4()?
        std.sys.Stdio.write_out("${id.to_string()}\n")?
    }
}
```

- `uuid.v4() -> Uuid` — random UUID; needs `{ std.sys.Random }`, fails
  `{ std.os.Errno }`. Randomness is the OS CSPRNG behind Blood's
  `std.sys.Random` effect, not a seeded PRNG.
- `uuid.nil() -> Uuid`, `u.is_nil() -> bool`.
- `uuid.parse(text) -> Option<Uuid>` and `uuid.is_valid(text) -> bool`.
  Accepts the canonical hyphenated form (any hex case), the 32-hex simple
  form, and either wrapped in `{braces}` or prefixed with `urn:uuid:`.
  Surrounding whitespace is trimmed.
- `u.to_string() -> str` — canonical lowercase `8-4-4-4-12` form.
- `u.version() -> u8` — version nibble (4 for v4, 0 for nil).
- `u.bytes() -> Vec<u8>` / `uuid.from_bytes(bs) -> Option<Uuid>` —
  16 big-endian bytes; `from_bytes` forces no version/variant bits.
- `uuid.v4_from(hi, lo) -> Uuid` — deterministic: forces the RFC 9562
  version-4 and variant bits onto two raw words (what `v4()` applies to
  OS random bytes; handy in tests).

`Uuid` is a `Copy` + `Eq` struct of two `u64`s (`hi`, `lo`).

## Limits

- No v1/v3/v5/v6/v7 generation — time- and name-based UUIDs are out of
  scope; `parse` still accepts them and `version()` reports their nibble.
- `parse` does not check that the variant bits are RFC 9562 `10xx`;
  any hex in the right shape is accepted.
- No ordering/comparison trait beyond equality.

## CLI

Building also produces a small `uuid` binary:

```sh
uuid                                  # print a new random UUID v4
uuid nil                              # 00000000-0000-0000-0000-000000000000
uuid parse "{550E8400-E29B-41D4-A716-446655440000}"
                                      # validate + normalize (exit 1 if invalid)
```

## Build & test

```sh
blood check
blood test
blood build   # produces ./uuid
```

## License

MIT
