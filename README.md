# cryo-semver

Semantic versions and version requirements for Cryo, in Cryo alone.

- **SemVer 2.0.0, strictly.** `Version::parse` accepts exactly the
  versions the specification allows, with pre-releases (`1.0.0-rc.1`) and
  build metadata (`1.0.0+20240501.sha.5114f85`), and says where and why it
  refuses the rest.
- **Correct ordering.** Versions order by precedence: numbers by value,
  a pre-release below its release, pre-release identifiers one by one,
  numeric ones by value at any size. Build metadata breaks ties last, so a
  list of versions always sorts the same way.
- **Requirements.** `^1.2.3`, `~1.2`, `=1.2.3`, `>1`, `>=1.2`, `<2`,
  `<=1.4`, wildcards (`*`, `1.x`, `1.2.*`), ranges (`1.2 - 1.5`), and
  comparators combined with commas or spaces, or as alternatives with
  `||`.
- **Pre-releases stay out unless asked for.** A requirement accepts a
  pre-release only when it names one of the same `MAJOR.MINOR.PATCH`, so
  `^1.2` never resolves to `2.0.0-alpha` or `1.3.0-rc.1`.
- **Resolution.** `best_match` picks the highest version of a list that
  meets a requirement, and `lowest_match` the lowest.
- **Bumping.** `bump_major`, `bump_minor`, `bump_patch` and
  `bump_prerelease("rc")` compute the next version.
- **One error type.** Every fallible call returns
  `Result<T, SemverError>`.
- **Nothing to link.** No native library and nothing to install.

```cryo
import Semver::{ SemverError, Version, VersionReq };
import std::collections::array::{ Array };
import std::collections::str::{ Str };

// The newest published version that `wanted` accepts.
function resolve(wanted: Str, published: &Array<Version>) -> Result<Option<Version>, SemverError> {
    return Result::Ok(VersionReq::parse(wanted)?.best_match(published.as_slice()));
}
```

## Adding it to a program

Name it in the program's cryoconfig, by the git repository it is published
in or by a `path` on this machine, with the versions accepted:

```ini
[dependencies]
cryo-semver = { git = "https://github.com/jakelequire/cryo-semver", version = "0.1" }
```

and import it by its namespace, `Semver`:

```cryo
import Semver::{ SemverError, Version, VersionReq };
```

The library needs Cryo 1.0.0 or later, on Windows or Linux (x86-64).

## A tour

### Versions

```cryo
const version: Version = Version::parse("1.4.0-rc.2+build.7")?;
version.major;              // 1
version.pre.as_str();       // "rc.2"
version.build.as_str();     // "build.7"
version.is_prerelease();    // true
version.release();          // 1.4.0
```

`Version::parse` takes the whole text as the version: no spaces around it
and no leading `v`, and all three numbers, each without leading zeros and
at most 2^64 - 1. `Version::from_tag` drops one leading `v` or `V` first,
for git tags such as `v1.4.0`. `Version::new(1, 4, 0)` makes a release,
and `with_prerelease` and `with_build` change the labels.

A version prints as it was written, so `String::from(version)` and
`f"{version}"` give back the text it was parsed from.

### Ordering

Versions implement `Ord`, so `<`, `>`, `compare` and `Array.sort` order
them by precedence, as SemVer 2.0.0 defines it:

```
1.0.0-alpha < 1.0.0-alpha.1 < 1.0.0-alpha.beta < 1.0.0-beta < 1.0.0-beta.2
  < 1.0.0-beta.11 < 1.0.0-rc.1 < 1.0.0 < 1.0.1 < 1.10.0 < 2.0.0
```

Build metadata has no precedence: `1.0.0+a` and `1.0.0+b` are the same
release, and `precedence` (or `same_precedence`) says so. They are not
equal, though, and `compare` orders them by their build metadata last
(none first), so that sorting is always the same. Versions also implement
`Hash`, `Clone`, `Display` and `Debug`.

### Requirements

```cryo
const requirement: VersionReq = VersionReq::parse(">=1.2, <1.5 || ^2.1")?;
requirement.matches(&Version::parse("1.4.9")?);   // true
requirement.matches(&Version::parse("2.0.0")?);   // false
```

| Requirement    | Accepts                                              |
| -------------- | ---------------------------------------------------- |
| `1.2.3`        | the same as `^1.2.3`                                 |
| `^1.2.3`       | `>=1.2.3, <2.0.0`                                    |
| `^0.2.3`       | `>=0.2.3, <0.3.0`                                    |
| `^0.0.3`       | `=0.0.3`                                             |
| `^1.2`, `^1`   | `>=1.2.0, <2.0.0`; `>=1.0.0, <2.0.0`                 |
| `^0.0`, `^0`   | `<0.1.0`; `<1.0.0`                                   |
| `~1.2.3`       | `>=1.2.3, <1.3.0`                                    |
| `~1.2`, `~1`   | `>=1.2.0, <1.3.0`; `>=1.0.0, <2.0.0`                 |
| `=1.2.3`       | `1.2.3` only (with any build metadata)               |
| `=1.2`         | `>=1.2.0, <1.3.0`                                    |
| `>1.2.3`       | above `1.2.3`; `>1.2` is `>=1.3.0`                   |
| `>=1.2.3`      | `1.2.3` and above                                    |
| `<1.2.3`       | below `1.2.3`; `<1.2` is `<1.2.0`                    |
| `<=1.2.3`      | `1.2.3` and below; `<=1.2` is `<1.3.0`               |
| `*`, `x`       | every release                                        |
| `1.*`, `1.x`   | `>=1.0.0, <2.0.0`                                    |
| `1.2.*`        | `>=1.2.0, <1.3.0`                                    |
| `1.2 - 1.5.0`  | `>=1.2.0, <=1.5.0`; `1.2 - 1.5` is `>=1.2.0, <1.6.0` |
| `>=1.2, <1.5`  | both: commas and spaces combine comparators          |
| `^1 \|\| ^3`   | either: `\|\|` separates alternatives                |

A bare version means `^`, as it does in a cryoconfig's `version` key.
Below 1.0.0, the first number that is not zero is the one whose change
breaks, so `^0.2.3` stays below `0.3.0`. Spaces and tabs may appear around
operators, commas and `||`. Build metadata in a requirement is accepted
and ignored.

A requirement prints in a normal form: `1.2.3` as `^1.2.3`, `>= 1.2 <1.5`
as `>=1.2, <1.5`, `1.x` as `1.*`, and a range as its two comparators. The
printed form parses back to the same requirement. `alternatives()` gives
the parsed `ComparatorSet`s, and each set's `comparators()` its
`Comparator`s, with their `op`, numbers and pre-release.

### Pre-releases

A pre-release meets a requirement only through an alternative that names a
pre-release of the same `MAJOR.MINOR.PATCH`. Someone who asks for `^1.2`
wants releases; someone who asks for `>=2.0.0-beta.2` has opted into the
2.0.0 pre-releases, and only those:

| Requirement         | `1.3.0-rc.1` | `2.0.0-beta.3` | `2.0.0-rc.1` | `2.1.0-alpha` |
| ------------------- | ------------ | -------------- | ------------ | ------------- |
| `^1.2`              | no           | no             | no           | no            |
| `<2.0.0`            | no           | no             | no           | no            |
| `>=2.0.0-beta.2`    | no           | yes            | yes          | no            |
| `^2.0.0-rc.1`       | no           | no             | yes          | no            |

`matches_including_prereleases` drops the rule and treats a pre-release
like any other version, by where it orders: `<2.0.0` then accepts
`2.0.0-rc.1`, and `^1.2.0` still refuses `1.2.0-rc.1`. A number left out
stands for every version that begins with the numbers written, so `^1.2`
and `1.2.x` accept `1.2.0-rc.1` in this mode.

### Choosing a version

```cryo
const requirement: VersionReq = VersionReq::parse("^1.2")?;
requirement.best_match(published.as_slice());     // the highest that matches
requirement.lowest_match(published.as_slice());   // the lowest that matches
```

Both take the candidates in any order and return `None` when none
matches. `best_match_index` and `lowest_match_index` return the position
in the list instead, for a caller that keeps more than the version for
each candidate. Of versions that differ only in build metadata, the one
that sorts last is the best; of equal versions, the first in the list
wins.

### Bumping

| Version        | `bump_major` | `bump_minor` | `bump_patch` | `bump_prerelease("rc")` |
| -------------- | ------------ | ------------ | ------------ | ----------------------- |
| `1.4.2`        | `2.0.0`      | `1.5.0`      | `1.4.3`      | `1.4.3-rc.0`            |
| `1.4.3-rc.0`   | `2.0.0`      | `1.5.0`      | `1.4.3`      | `1.4.3-rc.1`            |
| `1.5.0-rc.1`   | `2.0.0`      | `1.5.0`      | `1.5.0`      | `1.5.0-rc.2`            |
| `2.0.0-beta.2` | `2.0.0`      | `2.0.0`      | `2.0.0`      | `2.0.0-rc.0`            |

A pre-release bumps to the release it leads up to when that release is of
the level asked for. `bump_prerelease` counts up a pre-release with the
same label, starts another label at `.0`, and with the empty label counts
up the last number (`1.4.3-beta.2` to `1.4.3-beta.3`). Every bump drops
build metadata, and fails rather than wrap a number past 2^64 - 1 or give
a version that does not order above the one bumped (`alpha` after
`beta`).

### Errors

`SemverError` says what went wrong, and for parsing errors where:
`position()` is the byte offset in the text, and printing the error gives
a sentence such as `the minor version at byte 2 has a leading zero`.

| Variant                | Meaning                                               |
| ---------------------- | ----------------------------------------------------- |
| `Empty`                | the text is empty or only spaces                      |
| `UnexpectedEnd`        | the text ends where more was needed                   |
| `UnexpectedCharacter`  | a character that does not belong where it is          |
| `LeadingZero`          | a number such as `01`                                 |
| `NumberTooLarge`       | a number above 2^64 - 1                               |
| `EmptyIdentifier`      | an empty pre-release or build identifier, as in `a..b` |
| `InvalidWildcard`      | a wildcard followed by a number, or `>*` and `<*`     |
| `InvalidBump`          | a bump that would overflow or go backwards            |

## Testing

```
cryo test
```

runs the tests in `tests/`: the valid and invalid versions of the SemVer
2.0.0 test suite, the specification's ordering examples, every
requirement form, pre-release rules, selection and bumping, and every
example in this README and the library's documentation.

## License

MIT; see [LICENSE](LICENSE).
