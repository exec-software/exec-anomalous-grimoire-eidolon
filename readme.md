# Eidolon

Eidolon records a sequence of framebuffer images as a lossless trace.
Use it to compare guest output frame by frame or check that the Python
and Ny codecs recover identical pixels. Draft 1 uses tile prediction and CRC32C to
store changes between frames and detect damaged records. The current
profile accepts up to 1 MiB of decoded pixels across the whole trace.

[Source package](docs/source-unit.md) · [Anomalous](https://github.com/exec-software/exec-anomalous) ·
[Support Execute Software on Ko-fi](https://ko-fi.com/execsoftware)

## Runtime compatibility

The Python codec runs with the standard library alone. Djinn prefers an
installed NIL SDK for the Ny implementation and also recognizes older Ny
tool names. See [shared runtime selection](#shared-ny-runtime).

## Try the reference codec

From this repository root, use Python 3.11 or newer on Linux. No compiler,
external SDK or desktop session is required. The example creates two P6
PPM frames, encodes a trace, decodes both frames and checks the bytes.

```sh
python3 -B -m unittest tests.test_codec
frames=$(mktemp -d)
printf 'P6\n2 1\n255\n\377\000\000\000\377\000' > "$frames/first.ppm"
printf 'P6\n2 1\n255\n\377\000\000\000\000\377' > "$frames/second.ppm"
python3 -B -m reference.cli encode "$frames/trace.eidolon" "$frames/first.ppm" "$frames/second.ppm"
python3 -B -m reference.cli inspect "$frames/trace.eidolon"
python3 -B -m reference.cli decode "$frames/trace.eidolon" "$frames/decoded"
cmp "$frames/first.ppm" "$frames/decoded/frame-000000.ppm"
cmp "$frames/second.ppm" "$frames/decoded/frame-000001.ppm"
```

The inspector reports two frames. Both `cmp` commands should exit silently.
Use a fresh destination for each decode. To try your own captures, use
equally sized P6 images that fit the total decoded-byte limit. A single
1024 × 768 RGB frame already exceeds the 1 MiB profile.

Encoding is deterministic for identical pixels, geometry, timing, tile size and
keyframe interval. Decoding checks every header, length, mode, CRC,
resource budget, frame index and trailing byte. See the
[draft format](docs/format-draft-1.md)
and [security and privacy contract](docs/security-and-privacy.md).

## Trace and memory limits

The Python reference implementation uses only the standard library.
Ny implements the complete bounded draft-1 data path.
`src/codec.ny` owns tile coding, `src/format.ny` owns file and frame records,
`src/ppm.ny` owns strict P6 parsing and emission, `src/limits.ny` is the shared
acceptance-limit authority, and `src/cli.ny` connects bounded regular-file
reads and atomic output to real process arguments. The sources compile without
`--no-typecheck`. One oracle corpus validates the complete CLI through textual
and binary NIL, LLVM JIT, LLVM AOT and a native executable assembled
from textual NIL.

The current implementation uses checked `i32` values as logical octets
inside the codec, with exact `array<u8>` conversion at file boundaries. The
shared profile caps each frame, payload, container, and total decoded output at
1 MiB. Public codec entry points have guarded early preflights for impossible
geometry, payload capacity, and minimum tile-header claims, and the public PPM
parser rejects an oversized input extent before scanning its octets. Source
order places those guards before later pointer scans and explicit result
allocation. One-element low-allocation inputs exercise the guarded status
paths. These tests do not measure allocations. The experimental API removes the former
public `format::max_*` constants and centralizes their values in `limits.ny`;
the callable `format::maximum_*()` accessors remain. These are logical-byte
acceptance limits. Generic VM values and transient arrays make
current memory use much larger. The profile still accepts one 640-by-480 RGB8
frame with default tiles. Strict P6 parsing
uses the exact raster length to distinguish a CR separator followed by a
raster-leading LF from a genuine CRLF separator. A multi-output atomic
directory transaction, streaming handles, real Anomalous corpus measurements,
and a CPU-gated SIMD/inline-assembly path remain open. The
[feature ledger](docs/ny-feature-ledger.md) records the measurements and the
evidence needed to close those boundaries.

Eidolon is host-side development tooling today. It is not linked into
Threshold or the kernel, and no current Anomalous boot path parses the format.

## Check the Ny implementation

Use a revision of [Anomalous](https://github.com/exec-software/exec-anomalous)
that mounts this source unit. From the **Anomalous root**, follow the
[Djinn setup guide](https://github.com/exec-software/exec-anomalous/blob/main/docs/djinn.md) and run
`git submodule update --init --checkout -- eidolon`. Then
select a complete LLVM-enabled SDK. This example uses the shared `runtime/`
directory. Set `NY_RUNTIME_DIR` to the absolute SDK root for an external install.

```sh
export NY_RUNTIME_DIR="$PWD/runtime"
./djinn run -- eidolon-check-ny
./djinn run -- eidolon-check-ny-native
./djinn run -- eidolon-test
```

The first command selects the Ny tests. The second focuses on JIT, AOT
and the linked CLI. The last runs the entire suite, including the Python
reference. `./djinn run -- eidolon-check` adds explicit Ny checks and
validates Python and runtime-script syntax. Check for skipped tests
before treating a run as evidence of LLVM support.

The [September 2026 checkpoint](docs/ny-feature-ledger.md#complete-toolchain-and-cli-gate-passed-2026-09-13)
recorded 61 full tests, 26 Ny tests and six native tests. During the Djinn
migration, a development NIL SDK with LLVM enabled passed 65 full tests,
including 35 reference and 30 Ny tests. The eight native checks are a
subset of the suite. These observations belong to that development build.

### Run the Ny CLI

From the Anomalous root, keep the same `frames` directory and SDK selection. This example uses
the modern interpreter name. A legacy installation uses `nyinterpreter`.

```sh
./djinn run -- eidolon-ny-cli
"$NY_RUNTIME_DIR/nilinterpreter" --no-ai eidolon/build/ny/eidolon-cli.text.nil -- \
    encode "$frames/ny.eidolon" "$frames/first.ppm" "$frames/second.ppm"
"$NY_RUNTIME_DIR/nilinterpreter" --no-ai eidolon/build/ny/eidolon-cli.binary.nil -- \
    inspect "$frames/ny.eidolon"
"$NY_RUNTIME_DIR/nilinterpreter" --no-ai eidolon/build/ny/eidolon-cli.binary.nil -- \
    decode-frame "$frames/ny.eidolon" 1 "$frames/ny-second.ppm"
cmp "$frames/second.ppm" "$frames/ny-second.ppm"
```

Build the native CLI and inspect the same trace.

```sh
./djinn run -- eidolon-ny-native-cli
eidolon/build/ny/eidolon inspect "$frames/ny.eidolon"
```

Djinn assembles `eidolon/build/ny/eidolon-cli.text.nil` with `nilassembler`
and links the object and SDK runtime with `nillinker`. The interpreter
also accepts binary NIL. The assembler uses the textual form because
binary NIL v1 omits struct and enum schemas needed for native lowering.

`encode` validates every input before atomically replacing one output
container. `inspect` reads the trace without modifying it. `decode-frame`
validates the complete trace before atomically publishing one canonical
P6 file and refuses an existing output entry. The Ny CLI emits one file
per invocation because the current API lacks a directory transaction
for publishing an entire sequence at once.

## Shared Ny runtime

The [SDK selection guide](https://github.com/exec-software/exec-anomalous/blob/main/docs/optional-runtime.md#choose-an-installed-sdk)
lists the executable and library paths used by both Eidolon and standalone
Oculus. The modern layout has `nilcompiler`, `nilinterpreter`, `nilassembler`
and `nillinker` at the SDK root, with `nilstd/` and `nillib/`. Legacy
installations use `nycompiler`, `nyinterpreter`, `nyassembler`, `nylinker`,
`nystd/` and `nylib/`. The native CLI tests check the tool and runtime
digests in `manifest.json`. Keep all paths in the same SDK generation.

To build a replacement for the repository's shared `runtime/`, follow
[the refresh instructions](https://github.com/exec-software/exec-anomalous/blob/main/docs/optional-runtime.md#refresh-the-shared-runtime).
`./djinn run -- eidolon-sdk` runs the selected source checkout's builder
and validator through [the refresh script](https://github.com/exec-software/exec-anomalous/blob/main/scripts/refresh-ny-runtime.sh).
Use `NY_RUNTIME_DIR` instead when testing a second installation alongside
a pinned guest toolchain.

## Milestones

These checkpoints describe the original Ny implementation and SDK.

1. Keep the Python oracle and golden vector deterministic and hostile-input
   tested. **Active and checked.**
2. Implement an in-memory Ny encoder and decoder and cross-check every result
   against the oracle through `nyinterpreter`. **The tile-payload slice now
   passes textual NIL, binary NIL, LLVM JIT, and LLVM AOT against one parsed
   oracle.**
3. Extend the Ny slice through complete file/frame records and a PPM/file CLI.
   **Complete for textual and binary interpreted NIL, LLVM JIT/AOT, and the
   standalone textual NIL assembler/linker route, with bounded no-follow input
   and atomic single-file output. Generated non-void defensive fallthrough is
   explicit in NIL and traps if reached instead of synthesizing a value.**
4. Measure the existing unchanged/XOR temporal modes on Anomalous traces, then
   add predictors only where named-corpus evidence justifies their complexity.
5. Add an optional, CPU-gated optimized CRC or transform only after the portable
   Ny implementation remains the conformance authority.

Draft-1 `.eidolon` files are experimental test artifacts. They are not a stable
compatibility promise and should not contain sensitive framebuffer data.

## Contributing and license

Include the component revision, SDK version and relevant test output with
a proposed change. For a system-level change, follow the
[Anomalous contribution guide](https://github.com/exec-software/exec-anomalous/blob/main/CONTRIBUTING.md).

[Contributors](contributors.md) · [MIT license](license) · [Source notice](notice.md)
