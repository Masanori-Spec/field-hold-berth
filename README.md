# FieldHoldBerth

[配布ZIPをダウンロード](./FieldHoldBerth-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。

### Exact field-consistent exposure candidates for short lossless animation plates

When a hand-drawn or stop-motion plate has been woven into a field-based clip, a fixed every-two-field pairing can conceal uneven holds. A traditional inverse-telecine filter chooses matches and drops duplicates. FieldHoldBerth instead accepts editor-specified hold lengths and required/forbidden boundaries, finds the **fewest contiguous holds** consistent with every recorded field, counts all equally short plans, and builds a lossless progressive candidate with a native roundtrip witness. It never claims to discover the original photograph or animation exposure.

## Quick start (offline)

Requires Python 3.10+ and local FFmpeg/ffprobe with FFV1 and the separatefields, weave, select and setfield filters. Tested on Linux FFmpeg 7.1.6. No pip dependencies for the tool. Bash is only for the test script, and ReportLab and Pillow are only for recreating the optional PDF.

    python3 native.py examples/cadence-top/source.mkv examples/cadence-top/manifest.json my-output
    python3 native.py examples/ambiguous/source.mkv examples/ambiguous/manifest.json ambiguous-output
    python3 native.py examples/impossible/source.mkv examples/impossible/manifest.json blocked-output

The output path must not exist. Existing input is never changed. Failures return exit code 2 and do not leave a final output folder. A valid but infeasible edit returns exit code 0 with only receipt.json (HOLD). A feasible plan returns CANDIDATE, not a visual approval.

## Input profile

A local Matroska FFV1 video only: one video stream, no audio/subtitle/data, planar 8-bit YUV444, width 2–512, even height 2–512, up to 120 paired frames and 32 MiB of decoded source (256 MiB encoded ceiling). Each frame must be interlaced with uniform explicit TFF or BFF, 25 fps from PTS zero (40 ms per pair, duration exact). No repeat flags, cropping, display side data, mixed scan flags, changing geometry, or known non-default colorimetry. Color-range TV, unspecified matrix/primaries/transfer, nominal square pixels (1:1 or unspecified). YUV sample bytes are preserved including out-of-nominal codes; no RGB or color conversion. It does not preserve descriptive container metadata, compression bytes, or audio. A 50p preview contains one 20 ms slot for every temporal field. It is not a general IVTC tool; 29.97i, 4:2:0, variable rates, mixed tags, and noisy footage are out of scope. Use only trusted local source files.

Manifest is a strict four-key JSON object, for example:

    {"first_field":"top","durations":[2,3,4,5,6],"cut":[8,12],"join":[2,16]}

Fields are numbered 0...N-1 chronologically (top/bottom alternating, beginning with the specified first field). Boundary p lies after p fields, before field p, and is at p*20 ms. 0 and N are mandatory endpoints. All internal cut positions must appear; join positions must not appear. Durations are distinct integers 2–20 in units of fields. A 2-field hold contains one of each parity. Odd durations permit odd boundaries; physical top/bottom is assigned from the absolute field index, not from the position within a hold. Cut and join cannot conflict. Choose limits from editorial evidence rather than a guess.

## Results

- receipt.json: complete input SHA-256, decoded SHA-256, actual PTS, every field hash, requested manifest, result and candidate evidence. min_holds minimizes the number of intervals, not distinct images, storage or playback time. optimal_count is exact; boundaries is lexicographically earliest, alternate_boundaries latest; forced_optimal_boundaries and optional_optimal_boundaries summarize all minima; optimal_edges is the full optimal DAG (every complete 0→N path is an optimum).
- holds.mkv: one progressive image per selected interval, in order, at *index* rate 1 fps. It is not a real-time edit.
- preview-50p.mkv: repeats each full image for its hold length, with original field timeline (one 20 ms slot each).
- roundtrip-25i.mkv: native reweave of preview parity lines in original field order. Every decoded Y/U/V sample, field sequence, frame dominance, frame count, PTS and durations must match the original profile before the output is committed.
- HOLD: impossible constraints or inconsistent samples; reachable_boundaries shows endpoints accessible from zero even if N cannot be reached. No candidate media.

Implementation: for interval [a,b), allowed iff b-a is a permitted duration, no required cut is inside it, neither endpoint is a join, and for every k in it the byte data equals field a+(k-a)%2. This equality condition is necessary and sufficient to build a full image using its two parities. The finite DAG computes minimum number of edges and exact suffix/prefix path counts; selected native images come from the first top/bottom field of each interval. Equality is by full field bytes (hashes are audit witnesses, not the optimization test). Every proposed output is actually decoded and compared. The native chain uses FFmpeg separatefields, weave, and explicit select of one temporal parity per preview frame. Geometry and output profile are checked via ffprobe.

## What it can and cannot establish

An exact roundtrip does not establish progressive origin, visual coherence, scene timing, or lip sync. Two neighboring fields can come from different captured instants. Sample equality of same parity does not prove that the other parity belongs to that exposure. Even an unambiguous minimum is just a conditional mathematical solution. The pair-only fixture illustrates this limitation. Use the candidate preview and your source knowledge before editing. Ambiguity is retained rather than silently interpreting one optimum as history. Exact equality deliberately rejects noisy/changed fields; a HOLD does not prove recovery is impossible using other methods.

Different from earlier CueSpliceBerth (whole-frame PTS and repeated frames), DisplayTurnBerth (display matrix), MatrixPaletteBerth (YUV matrix palette), PixelStride (SAR spatial replication), ChromaWeft (aligned spatial crop): this tool's unit of preservation is the temporally ordered parity field, with exact constrained interval partition and native inverse assembly. Different from FFmpeg fieldmatch/decimate, it does not estimate cadence by combing or similarity and does not remove observed field samples. Scope is deliberately limited.

## Evidence

Nine synthetic clips, no third-party imagery/audio:
- cadence-top and cadence-bottom: 20 fields each, six holds each, unique minimum.
- ambiguous: 10 fields, duration 3 or 4, three minimum plans ([0,3,6,10], [0,3,7,10], [0,4,7,10]).
- odd-cut: odd forced cut at 3, three holds; BFF.
- pair-only: all field labels differ, four 2-field pairs. Exact but not evidence of progressive origin.
- telecine-top/bottom: real FFmpeg telecine of four 20p fictional originals, 2:3 pattern, ten output fields each; selected index frames equal all four original frames. Native telecine initially emitted mixed scan flags. Fixture generation explicitly marked all pairs with known TFF/BFF; original mixed-tag versions are included and rejected. Do not blindly retag real footage.
- impossible: required cut at 1 conflicts with the minimum length.
- parity-conflict: allowed length 3 but unequal same-parity field bytes.

7 candidates, 2 mathematical holds; 30 selected intervals from 88 fields, 84,480 exact YUV samples in 44 reassembled frames. 2 native telecine originals recovered sample-exact. 7 bad-input/existing-path cases refused and 1 intentional changed sample detected. Independent exhaustive mask oracle: 1,447 cases, 1,803,056 masks, 1,536 valid partitions, 814 feasible and 633 infeasible; all min counts and complete optimal DAGs agreed. No physical device, other FFmpeg builds, real archival footage or subjective quality validated. No compression, performance or recovery-rate guarantee.

    bash tests/verify_release.sh /path/to/new-verification-folder

The test regenerates all synthetic inputs and outputs using the same CLI, compares native proof and every packaged example file byte-for-byte on tested build, repeats independent exact enumeration and verifies deliberate negative native media. No network or paid service.

See README.ja.md, SOURCES.md, overview.pdf and MIT LICENSE.
