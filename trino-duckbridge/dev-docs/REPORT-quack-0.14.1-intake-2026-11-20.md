# Quack JDBC 0.14.1 intake

Both Trino and Doris source builds adopt `dev.brikk.duckdb:quack-jdbc:0.14.1`.
This is a verification-only release, not an embedded DuckDB upgrade or a new
pushdown/type contract.

## Upstream verification

[Release v0.14.1](https://github.com/brikk/duckdb-quack-jdbc/releases/tag/v0.14.1)
records coverage of released DuckDB **2.0.1** (`8d78114e90`) and signed core Quack
`3bc63c01f8`, using native JDBC **2.0.1.0** as its oracle. The
[source comparison](https://github.com/brikk/duckdb-quack-jdbc/compare/v0.14.0...v0.14.1)
changes tests, CI, documentation and release metadata, not production Java sources.

The producer reports Java17/Java21 × DuckDB1.5.6/2.0.1 and a 2.0.0 regression
run, 787 tests per run, no failures/errors and 17 required integration classes.
Its detailed [compatibility entry](https://github.com/brikk/duckdb-quack-jdbc/blob/v0.14.1/dev-docs/DUCKDB_COMPATIBILITY.md)
records three optional/platform skips per local run. Those are upstream results,
not newly executed Duckbridge tests. The Quack wire format is unchanged.

## Artifact and consumer scope

Maven Central JAR SHA-256:
`011fbe4b36ce1fe47694ce609ef9aad63a18d958c36a41ea0d77e52f1d301474`.
Both the 0.14.0 and 0.14.1 downloads match their published Central SHA-256s.
All **154 runtime classes** retain Java17-compatible bytecode (maximum major 61).
Only the generated version class and its inlined driver/client version strings
differ; the remaining classes are byte-identical. The POM adds no runtime dependencies.

Version assertions and Doris's exact Quack JAR hash guard now select 0.14.1.
The hash check remains mandatory; the embedded-driver hash is unchanged.

Embedded `org.duckdb:duckdb_jdbc` remains **2.0.0.0**. Server fixtures stay on
DuckDB **2.0.0**, and the parity extension remains **0.5.2**. Existing local
function, boundary and API30 runtime receipts retain their actual old inputs.
Driver verification against 2.0.1 is not whole-connector or extension qualification.

## Local verification

Passed with JDK25:

- Main/test Kotlin compilation and Detekt for both connector modules.
- Trino's default 483 source-build assembly and `verifyPluginAssembly`, plus
  Doris `pluginZip`. Both package exactly the Central 0.14.1 driver bytes above.
- The Trino assembly still contains `duckdb_jdbc-2.0.0.0.jar`; the embedded pin
  did not change. No connector production Kotlin, SQL renderer or allowlist changed.
- Four cluster-free Doris smoke-orchestration checks, shell syntax and diff
  whitespace checks.

Artifact identities, the normalized version-string-only class comparison and
the build log are retained under
`trino-duckbridge/build/reports/quack-0.14.1-intake/`.
No Docker/native build, live runtime matrix or semantic requalification was rerun
for this version-only driver intake. The 484 ABI build was not repeated.
