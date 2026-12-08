# Controlled Linux compiler comparison

The comparison fixes DUB at 1.40.0 for DMD 2.111.0/2.112.1/2.113.0 and LDC
1.41.0/1.42.0/1.43.0. Fast and portability workflows retain their separate
roles. This is not a raised public support floor or a release promotion.

2026-12-08 source base `003fd5d428b5595f01463f875e0efb505513a9c6`: all six compilers pass
actual units, release build, existing public API contracts and external
consumer in both debug and release.
24 command outcomes are recorded under `docs/qualification/compiler-dub-2026-12-08/`
with exact source hashes, compiler/frontend/backend, DUB and logs.
The PM-G4 research matrix now explicitly selects/checks fixed DUB; it is
not silently requalified by the narrower release/consumer receipt above.

Only workflow/toolchain selection and evidence change; production sources
remain unchanged. Hosted checks on the final PR head remain required.
No main/tag/release/Pages promotion is implied.
