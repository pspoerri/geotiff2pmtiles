# Upgrade dependencies

- `github.com/klauspost/compress` v1.20.0 → v1.20.5
- `github.com/wroge/crs` v0.0.4 → v0.0.5
- `golang.org/x/image` v0.46.0 → v0.48.0

`github.com/HugoSmits86/nativewebp` was already at its latest version (v1.3.0).

## Benchmarks

`go test -run '^$' -bench=. -benchmem -count=5 ./...` before and after, comparing
median ns/op over 82 benchmarks (no significance test): geomean +1.9%. Many
benchmarks vary 5–30% between runs of the same build, so most individual deltas
are noise.

The suite has no benchmark for ZSTD/deflate decode or WebP decode, so it says
little about `klauspost/compress` and `x/image` themselves. The one benchmark that
runs upgraded code, `BenchmarkCRSFallback_FromWGS84`, is about 2% slower
(~277 → ~283 ns) in interleaved old/new runs.

One larger change reproduced in interleaved runs: `detectUniform` on a solid tile
went from ~13.0 µs to ~16.0 µs (+25%), and `BenchmarkNewTileData_Uniform` with it.
The function calls no upgraded dependency and its loop compiles to the same
instructions in both builds. Bumping any one of the three dependencies alone leaves
it at ~13.0 µs; only the combination slows it. The cause was not identified. It
costs ~3 µs per tile against ~400 µs for encoding one, so nothing was changed.
