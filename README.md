# humanize

[![BloodPkg](https://bloodpkg.org/badge/sv1ffff/humanize.svg)](https://bloodpkg.org/pkg/sv1ffff/humanize/)

Turns numbers into the words a person would use, in English and in Arabic.

```
2 minutes ago
1.6 MB
23rd
1,234,567
3 رسائل
11 رسالة
٣ رسائل
```

The Arabic part is the reason this exists. Arabic does not have a singular
and a plural; it has six shapes, and the word for three things is not the word
for eleven things:

| Count | Shape | Example |
| --- | --- | --- |
| 0 | zero | لا رسائل |
| 1 | one | رسالة واحدة |
| 2 | two | رسالتان |
| 3 to 10 | few | 3 رسائل |
| 11 to 99 | many | 11 رسالة |
| 100 and up | other | 100 رسالة |

The rule uses `n % 100`, so 103 takes the few form again and 111 takes the
many form. A `n == 1` check cannot do this.

## Install

```sh
blood pkg add humanize
```

## Use it

This program prints one of each. It runs as written, in a package whose
`entry` is `humanize.main`.

```blood
namespace humanize

pub fn main() -> u8 needs { std.sys.Stdio } fails { std.sys.IoError } {
    let f = ArabicForms {
        zero: "لا رسائل",
        one: "رسالة واحدة",
        two: "رسالتان",
        few: "رسائل",
        many: "رسالة",
        other: "رسالة",
    }
    let out = std.io.StdoutWriter.new()
    out.write_str("${relative(-120)}\n")?
    out.write_str("${bytes(1572864)}\n")?
    out.write_str("${ordinal(23)}\n")?
    out.write_str("${grouped(1234567)}\n")?
    out.write_str("${arabic_count(3, f)}\n")?
    out.write_str("${arabic_count(11, f)}\n")?
    out.write_str("${arabic_count_digits(3, f)}\n")?
    out.flush()?
    0
}
```

That prints:

```
2 minutes ago
1.6 MB
23rd
1,234,567
3 رسائل
11 رسالة
٣ رسائل
```

## Times

```blood
relative(-120)      // "2 minutes ago"
relative(0)         // "just now"
relative(3600)      // "in 1 hour"
relative(-172800)   // "2 days ago"
relative(31536000)  // "in 1 year"
```

The seconds are the difference you already have. Nothing here reads a clock,
so the same number always gives the same words.

## Sizes and numbers

```blood
bytes(999)          // "999 B"
bytes(1500)         // "1.5 kB"
bytes(1572864)      // "1.6 MB"
ordinal(23)         // "23rd"
ordinal(111)        // "111th"
grouped(1234567)    // "1,234,567"
count(3, "file", "files")   // "3 files"
```

## Arabic

```blood
let f = ArabicForms {
    zero: "لا رسائل",
    one: "رسالة واحدة",
    two: "رسالتان",
    few: "رسائل",
    many: "رسالة",
    other: "رسالة",
}
arabic_category(11)        // .Many
arabic_word(3, f)          // "رسائل"
arabic_count(3, f)         // "3 رسائل"
arabic_count_digits(3, f)  // "٣ رسائل"
arabic_digits(2026)        // "٢٠٢٦"
```

Fill the six fields with the word for the thing you are counting, and the
right one is chosen for you.

## Tests

```sh
blood test
```

Twelve tests, offline, no clock. They cover the time boundaries in both
directions, the byte units, the English ordinal exceptions at 11, 12 and 13,
thousands separators, and every Arabic shape including the `n % 100` cases at
103 and 111.

## Limits

- English and Arabic only. The Arabic rule is the one this package exists for.
- No localization of the words themselves: `minutes`, `MB` and the ordinals
  are English. Only the Arabic counting words are supplied by you.
- `bytes` uses 1000, not 1024, because that is what a file manager shows and
  what a disk vendor means. It says kB, not KiB.
- No dates. `relative` takes a difference in seconds, not two timestamps, so
  time zones and calendars stay out of it.
- Rounding is half up to the nearest unit.

## License

MIT. See LICENSE.
