# Changelog

All notable changes to this module are documented here. Format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow
[Semantic Versioning](https://semver.org/spec/v2.0.0.html) as Cargo reads it.

## [0.17.0] - 2027-01-01

### Changed

- Requires backbone-portal 0.17 and backbone-website 0.19, which build on backbone-sapiens 0.24. The
  public API names types of both, hence the minor release; nothing else changed.

## [0.16.0] - 2026-12-31

### Changed

- Requires backbone-portal 0.16 and backbone-website 0.18, which build on backbone-sapiens 0.23. The
  public API names types of both, hence the minor release; nothing else changed.

## [0.15.0] - 2026-12-31

### Changed

- Requires backbone-portal 0.15 and backbone-website 0.17, which build on backbone-sapiens 0.22. The
  public API names types of both, hence the minor release; nothing else changed.

## [0.14.1] - 2026-12-17

### Fixed

- Placing a checkout no longer builds a 32 KiB future. The order mint, the free arm's confirm and
  the gateway transaction insert run in one scoped block whose state held those services' futures
  inline (the gateway insert alone is about 10 KiB), so every handler that placed a checkout carried
  the whole block on its stack. The block is now boxed: the place verbs' future is a few KiB, so
  a deep call chain or a small worker stack no longer risks a stack overflow. The probe suite
  aborted with a stack overflow at the default 2 MiB test-thread stack; it now passes there.

## [0.14.0] - 2026-12-10

### Changed

- Regenerated with metaphor-schema 0.45.1. The generated public API changed, hence the minor
  release:
  - `Entity::new` takes the current time, and builders build with `build_at(now)`.
  - The row mapping and the enums' Postgres types moved out of `domain` into
    `infrastructure::persistence::entity_io`.
  - Generated handlers answer 503 `unavailable` when the database is unreachable, instead of 500.
  - A model's write guard refuses a row it cannot serialise with `row_unreadable`.
- Requires backbone-core and backbone-orm 3.21 (the first release with
  `RepositoryError::Unavailable`), backbone-auditlog 0.9, backbone-selling 0.23,
  backbone-website 0.16, backbone-portal 0.14 and backbone-payment-gateway 0.12.

## [0.13.0] - 2026-12-09

Releases between 0.2.76 and 0.12.0 are described in their release commits.

### Changed

- A sale-settings read whose transaction fails to commit now answers the database error instead of
  the row. A publish-refused audit row that fails to write is logged instead of discarded; the
  refusal still stands.
- Requires backbone-auditlog 0.8, backbone-selling 0.22 and backbone-website 0.15.
- The crate forbids unsafe code.

## [0.2.76] - 2026-10-01

### Changed

- First release published to crates.io. The framework and sibling modules are taken from
  crates.io by semver requirement instead of by git tag.
- The package description is shortened to fit crates.io's 1000-character limit.

### Note

- `v0.2.75` exists as a git tag but was never published: crates.io refused it because the
  package description was longer than 1000 characters. Depend on 0.2.76 or later.
