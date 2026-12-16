# Changelog

All notable changes to the crates in this repository.

- Each crate is versioned and tagged on its own: `proto-vX.Y.Z`,
  `client-vX.Y.Z`. The crate version in `Cargo.toml` must match the tag.
- Any change to `preconfs.proto` bumps the proto crate and the client crate
  that depends on it.
- Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), versions
  follow [SemVer](https://semver.org/). Until 1.0, a minor bump may break
  the API; a patch bump never does.
- The `Unreleased` section is moved under the version at release time.

## Unreleased

## proto-v0.4.0, client-v0.5.0 - 2026-12-16

### Added
- `HARMONIC_REGION_FRA2` (value 8) on `HarmonicRegion`, and the region name
  `fra2`: `Region::parse(Feed::Harmonic, "fra2")` and `harmonic:fra2`.
  Harmonic runs a second block engine in Frankfurt, and the leaders
  attached to it appear only in this region. `fra` is unchanged. A server
  that does not serve `fra2` yet refuses it with the served list.

### Changed
- `HarmonicRegion` gains a variant, so an exhaustive `match` on it needs a
  new arm. No wire change for the existing regions.
- The client depends on proto 0.4.0.

## client-v0.4.1 - 2026-10-19

### Changed
- `MAX_INSTRUCTION_FILTERS` is 32 per stream, up from 16.

## proto-v0.3.0, client-v0.4.0 - 2026-09-25

### Added
- `result` on `BamTransaction` (field 7): the outcome the leader reported to
  the BAM node, success or execution failure. BAM does not separate fees
  only from other failures, so `FEES_ONLY` never appears there. Unset when
  the node does not report it.
- README filter recipes: excluding spam accounts, signer filters, an
  instruction by its discriminator or tag, program invoked versus
  mentioned. The example CLI takes `--exclude`, `--signer`,
  `--exclude-signer`, `--instruction` and `--data-size`, and logs the BAM
  result.

- `HarmonicTransaction::execution_result` and
  `BamTransaction::execution_result`: the outcome as an
  `Option<ExecutionResult>`, `None` when unset or unknown. The generated
  `result()` returns `Success` for both, so prefer these.

### Changed
- `execution_results` filters are accepted on the BAM feed. A BAM
  transaction without a reported outcome never matches them.
- `HarmonicTransaction.result` is `optional` (same field, same wire
  encoding): unset when the upstream reported an outcome this schema does
  not know, instead of passing an unknown number that reads as success.
  In Rust the field is now `Option<i32>`.

### Fixed
- proto comments: the signatures inside `transaction` are not always right
  after a count (v1 carries them after the message); the signature filter
  matches the first signature; `ExecutionResult` covers both feeds and says
  an unknown value is not a success.

### Removed
- `Feed::has_execution_results` and `FilterError::ExecutionResultsUnsupported`:
  both feeds report outcomes.

## proto-v0.2.0, client-v0.3.0 - 2026-09-24

### Added
- `account_exclude` on `TransactionFilter` (field 2) and `Filter::exclude_accounts`:
  drops transactions that reference any of the listed accounts. It narrows
  a positive filter; a filter with only exclusions is refused.
  `TransactionFilter` gains a field, so struct literals need
  `..Default::default()`.
- `signer_include` and `signer_exclude` on `TransactionFilter` (fields 6
  and 7), `Filter::signers` and `Filter::exclude_signers`: match or drop
  transactions by the accounts that signed them. Signer exclusions alone
  are refused like account exclusions.
- `instructions` on `TransactionFilter` (field 8), `InstructionFilter` and
  `Memcmp`, `Filter::instructions`: match transactions by a top-level
  instruction's program, bytes at data offsets and exact data size, the
  getProgramAccounts filters applied to instruction data. New limits:
  `MAX_INSTRUCTION_FILTERS` per stream, `MAX_MEMCMPS_PER_INSTRUCTION`,
  `MAX_MEMCMP_BYTES`, `MAX_INSTRUCTION_DATA_BYTES`, and new
  `FilterError` variants for each.

### Changed
- The client depends on proto 0.2.0 and re-exports it, so the proto's new
  `TransactionFilter` fields reach client users as well.

### Fixed
- proto: the `SubscribeRequest` comment listed only three of the selectors
  and `TransactionFilter` did not say its conditions combine. No wire
  change.

## client-v0.2.0 - 2026-09-22

### Fixed
- parse: v1 transactions (SIMD-0385) parse. Their signatures follow the
  message instead of leading it, and the parser read them at the legacy
  offset, so they came out as malformed. Parsing now goes through the
  Solana sdk, which covers legacy, v0 and v1 alike.

### Changed
- The error enums and `Event` are `#[non_exhaustive]`: a new variant is no
  longer a breaking change. Matches outside the crate need a wildcard arm.
- `Filter` and `Reconnect` are `#[non_exhaustive]` and built through their
  methods; `Reconnect` gains `initial_interval`, `multiplier`,
  `max_interval` and `max_retries`. Struct literals outside the crate no
  longer compile; the fields stay readable.
- `stream::FeedUpdate` is sealed.
- `parse::parse` returns the decoded `VersionedTransaction`;
  `parse_static_parts` returns the static keys as a `Vec<Pubkey>` and the
  `AccountKeys` alias is gone. `parse::ParseError` is
  `Malformed(wincode::ReadError)` or `NoSignature`; `Truncated`, `BadLength`
  and `UnsupportedVersion` are gone. The bytes must be one whole
  transaction: trailing bytes are an error.

## proto-v0.1.0, client-v0.1.0 - 2026-09-17

First release of both crates.

### Fixed
- proto comments: a half sentence left from the removed BAM slot boundaries,
  and a merged line in the stream contract. No wire change.

### Added
- `triton-preconfs-proto`: the `preconfs.proto` definitions with the
  generated tonic clients for the Harmonic and BAM services.
- `triton-preconfs-client`: `Connector` (anycast or pinned dial, `x-token`
  on every request, keepalive and optional compression), typed
  `HarmonicStream` and `BamStream` with reconnect, `Filters` validated
  against the server limits, transaction parsing for legacy, v0 and v1
  messages, per domain errors.

### Changed
- Minimum supported Rust is 1.89, what the dependencies need.

### Fixed
- `Connector::health` sends the `x-token` like every other call; the server
  refuses health checks without one since server 0.2.0.
- The reconnect backoff no longer panics once the delay outgrows a
  `Duration` (attempt 69 with the defaults); the cap applies instead.
- rustls 0.23.45 (RUSTSEC-2026-0285, TLS 1.3 handshake messages accepted
  across encryption level boundaries).
