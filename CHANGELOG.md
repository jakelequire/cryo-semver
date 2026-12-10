# Changelog

## 0.1.0

The first release.

- `Version`: SemVer 2.0.0 versions, parsed strictly (`parse`, or
  `from_tag` for a leading `v`), printed back as written, ordered by
  precedence with build metadata as the last tie-breaker (`precedence`,
  `same_precedence`), hashed, and bumped (`bump_major`, `bump_minor`,
  `bump_patch`, `bump_prerelease`).
- `Prerelease` and `BuildMetadata`: a version's labels, parsed and ordered
  on their own, numeric identifiers by value at any size.
- `VersionReq`: requirements with `^`, `~`, `=`, `>`, `>=`, `<`, `<=`,
  wildcards (`*`, `x`, `X`), hyphen ranges, comparators combined with
  commas or spaces, and `||` alternatives; a bare version means `^`.
  Pre-releases match only when named for the same `MAJOR.MINOR.PATCH`
  (`matches`), or by ordering alone (`matches_including_prereleases`).
  `best_match` and `lowest_match` choose from a list of versions, with
  `_index` forms. Requirements print in a normal form that parses back.
- `Comparator`, `ComparatorSet` and `Op`: a parsed requirement's parts.
- `SemverError`, with the byte offset of a parsing error (`position`).
