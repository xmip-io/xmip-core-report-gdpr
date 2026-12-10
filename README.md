# xmip-core-report-gdpr

GDPR, as the Regulation Quest probes it (ADR-0072). The General Data
Protection Regulation, Regulation (EU) 2016/679, the Regulation Quest's
first regulation: encryption at rest, encryption on each Location's wire and
the audit, probed in what a node's configuration says, the audit through
`xmip-core-report-safeguard`'s probe, and six that ask what a
configuration says nothing of, each a gap saying what Xmip does, its action
what closes it today, outside Xmip. Moved here whole from
`xmip-core-report` on 2026-12-09, its tests with it.

| Item | What it is |
| --- | --- |
| `Gdpr` | The `report::Regulation`, offered on every surface as `GDPR`, its requirements in order |
| `StorageLimitation` | How long data is kept: a gap, a node reading no retention window, closed by the retention schedule and the archive (open problem 463) |
| `EncryptionAtRest` | Encryption of the records Xmip keeps, read from the data domains and `[store]` |
| `tests.rs` | Every state of every probe, and every word the regulation says held to ADR-0072 clause 8 (`report::fixture::held_to_its_words`) |

Each requirement, its citation and what its probe finds is tabled once, in
ADR-0072's; the text read, and when, is in `src/lib.rs`. A finding is
evidence, a gap or not applicable, never a verdict: whether an installation
meets the regulation is its owner's legal judgment.

`xmip-core-operate` composes it among the regulations every surface offers,
the Regulation Report's choices (`reports::regulations()`); nothing else
names it.

`architecture.toml` carries the maturity.

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
