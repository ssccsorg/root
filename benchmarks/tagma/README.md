# TTree coordinate read-path benchmark (ssccs issue 103, M5)

## What it measures

The benchmark runs the same logical workload, read every event of a
dataset, through two read paths and reports wall-clock time, request
count, bytes moved, and system call count for each.

The baseline replicates the M1 workload: sequential `TTree::GetEntry`
with the TTreeCache disabled, which produces the scattered singular
reads documented as 372,000 requests averaging 4.6 KB. The coordinate
path serves the same number of events as fixed-width records through
`TTagmaStore`: one read per event at the record size, resolved by
closed-form address arithmetic instead of the branch, basket, and cache
machinery. The mapped coordinate path serves the same records from the
mmap'ed store file with no read system call at all, so the byte source
never reaches the medium for mapped data.

Both paths call the same API, `GetEntry`, so the comparison isolates the
interior read path. The coordinate store file holds a deterministic byte
pattern with the same record layout; content correctness is covered by
the unit tests in `io/io/test/tagma_store.cxx` and
`tree/tree/test/tagma_record.cxx`.

The comparison runs three baselines and two coordinate paths. The
`baseline` row reads the compressed source through the ordinary path,
and the `baseline_uncomp` row reads the same tree written with
compression disabled, so the gap between the two rows is the
decompression component of the measured ratio. The coordinate rows serve
raw fixed-width records, so the remaining gap to `baseline_uncomp` is
the addressing component.

## Prerequisites

A fork build with RIO and Tree. The M1 build from the baseline runbook
(`root-build-tagma`, with `treeplayer=ON` for `TTreePerfStats`) also
satisfies the harness; the harness itself does not need treeplayer.

## Synthetic run

The default mode generates a scattered tree with the same per-event
payload as the coordinate store, plus an uncompressed copy of it for the
control row, and needs no network or dataset:

```bash
../root-build-tagma/bin/root -l -b -q 'tagma_bench.C()'
```

The same run is registered in CTest when testing is enabled:

```bash
ctest -R tagma-bench
```

`tagma_bench.C` is the entry point: it forwards this run to `tagma_harness.C`,
which holds the harness and the full measured record, and it names the rest of
the set, `tagma_block_read.C`, `tagma_mt.C`, `tagma_scatter.C`,
`tagma_compress.C`, `tagma_shard.C`, `tagma_root_shard.C`,
`tagma_dataset_bench.C`, `tagma_rdf_columns.C`,
`tagma_make_store.C`, and `tagma_make_uncompressed.C`. The measured record, row
by row, is the master
block at the top of `tagma_harness.C`, and `FRONTS.md` holds the open fronts.

Conclusion: the store's win is structural and it lives in event-selected
access. The entry rows read the whole event, the fields delivered, in 0.108 s
scattered against 0.107 s sequential over 2,000 events, while the cache-disabled
baseline pays 683 requests per event in the scattered order, 204.0 s, which is
about 1,890 times, or about 360 times for the block-compressed store. The
penalty behind the baseline's number is a basket boundary, measured, not a
slope. On a scan the read path is about 14 times ahead, a whole-event read is
1.40 times because the entry layer dominates, and a narrow column selection is
upstream's below the column crossover, near 42 scalar columns for the read path
and near 960 with delivery. O(128), multi-TB, and
the remote medium remain extrapolations, not measurements.

Arguments: `tagma_bench(url, tree_name, max_entries, record_size,
nscatter, disable_cache)`. An empty `url` selects the synthetic source;
`record_size` defaults to 2560 bytes (the documented 2.6 KB average
read); `nscatter` is the number of branches per event in the synthetic
baseline, the number of reads issued per event by the scattered path.

## Real-data run

The M1 workload against the CMS Open Data NanoAOD file, read all
entries with the cache disabled, with the coordinate path at the
measured per-event record size:

```bash
../root-build-tagma/bin/root -l -b -q 'tagma_bench.C("root://eospublic.cern.ch//eos/opendata/cms/Run2016G/DoubleMuon/NANOAOD/UL2016_MiniAODv2_NanoAODv9-v2/2430000/05DD095C-F6C3-9A4F-9FB3-348A5A6403D5.root", "Events", -1, 2560)'
```

The file and tree name match the M1 baseline runbook. The remote run
reads the file once through the network; cap the entry count with the
third argument for a quick check.

## Real-data run against a converted store

The benchmark serves real converted records when the store is built
with the preparation tool first. In its default mode (0) the tool reads
each event (cache on) and writes a fixed-width record holding the first
(record_size / 8) scalar leaf values as doubles, zero-padded, plus a
sidecar checksum file. The conversion cost is reported separately from
the read-path measurement.

```bash
../root-build-tagma/bin/root -l -b -q 'tagma_make_store.C("/path/to/local.root", "Events", "tagma_store.bin", 2560)'
../root-build-tagma/bin/root -l -b -q 'tagma_bench.C("/path/to/local.root", "Events", -1, 2560, 3, 1, "tagma_store.bin")'
```

The benchmark verifies that the store holds exactly the converted
records (size check) and that the bytes the coordinate paths serve
match the sidecar checksum, so the measured rows run against real
event data, not a pattern. Without the store path argument the
benchmark generates a deterministic pattern store.

The tool also has a collection mode, selected by a sixth argument of 1. It
derives a `TTagmaSchema` from the tree, one scalar field per scalar numeric
leaf and one collection per variable-length array leaf bounded by its count
leaf, with the leaf types preserved instead of widened to `double`, and writes
a self-describing store with `ROOT::TTagmaWriter`: an index record per event,
then the packed data region, then the trailing descriptor. Such a store is read
back with `TTree::SetTagmaStore(path)`, which recovers the layout and the
schema from the descriptor, so no sidecar is needed to read it. The harness
reads it the same way: it recovers the layout and the schema from the
descriptor and attaches the schema to the tree, so each entry read serves the
index record and then the event's packed data slice, and the collections come
out through the leaves.

```bash
../root-build-tagma/bin/root -l -b -q 'tagma_make_store.C("/path/to/local.root", "Events", "tagma_store.bin", 2560, -1, 1)'
../root-build-tagma/bin/root -l -b -q 'tagma_bench.C("/path/to/local.root", "Events", -1, 2560, 3, 1, "tagma_store.bin")'
```

A self-describing store needs no sidecar, so the fixed-width size check and the
sidecar checksum are skipped for it; the `analysis_match` row verifies the read
path instead, by reading the selected scalars through the leaves.

### Collection-store measurement (ssccs #121)

On the M1 file the collection store (974 scalars, 19 collections, index record
1,280 bytes, payload 7,082,290,985 bytes) measures:

| row | wall_s | reads | syscalls | bytes_moved | reads/ev |
| :--- | ---: | ---: | ---: | ---: | ---: |
| baseline | 177.2 | 470,131 | 470,131 | 2,149,961,076 | 0.20 |
| coordinate | 120.2 | 4,657,986 | 4,657,986 | 7,117,629,225 | 2.01 |
| coordinate+map | 118.2 | 4,657,986 | 0 | 7,117,629,225 | 2.01 |
| coordinate-scal | 4.2 | 2,315,223 | 2,315,223 | 2,963,485,440 | 1.00 |
| coord+map-scal | 3.3 | 2,315,223 | 0 | 2,963,485,440 | 1.00 |

The `-scal` rows leave the collection branches disabled, so the read is served
from the index record alone: the store moves 2.96 GB in one read per event,
3.3 to 4.2 s against the baseline's 177.2 s, 42 to 54 times. The `coordinate`
rows enable the collection branches, so the read serves the index record and
the event's slice, 7.12 GB in two reads per event, and the delivery of the
whole event dominates: 118 to 120 s, 1.47 to 1.50 times the baseline. The
delivery is the branches a whole-event schema materializes, about 50
microseconds per event, so the read path of the whole store is about 11 s. The
reader reads the collections whose field branches are enabled and no others,
so the store is column-selective at collection granularity: RDataFrame on the
same file with a warm cache, the column sum runs 0.132 s at one column, 1.716 s
at eight, 7.411 s at 32, 16.806 s at 64 and 139.798 s at the whole 974 scalar
columns. Upstream therefore leads on the narrowest selections and the store
leads from about the whole-event read on. The uncompressed control reads 77.2 s.
The one-time conversion is 1,963.3 s against 226.3 s for the mode-0 projection.

Append a positive eighth argument to also measure the baseline with
the TTreeCache enabled on a fresh file open: the cache efficiency and
miss rate (requires treeplayer):

```bash
../root-build-tagma/bin/root -l -b -q 'tagma_bench.C("/path/to/local.root", "Events", -1, 2560, 3, 1, "tagma_store.bin", 10000)'
```

Append a ninth argument of 1 to run the analysis workload: the same
selection (MET_pt above 100 GeV and at least one muon) and the same
MET_pt histogram on both read paths, over the events the store covers.
For a fixed-width store the layout sidecar written by the conversion
tool maps the record fields; for a self-describing store the selected
scalars are read through the leaves. The reported `analysis_match`
verifies that the coordinate path reproduces the baseline analysis
exactly:

```bash
../root-build-tagma/bin/root -l -b -q 'tagma_bench.C("/path/to/local.root", "Events", -1, 2560, 3, 1, "tagma_store.bin", 0, 1)'
```

## Uncompressed control

The compression control needs the same events in a second ROOT file with
compression disabled. `tagma_make_uncompressed.C` writes it: the tree is
cloned without the `fast` option, so every basket is unzipped and
re-streamed at the destination compression level, which is zero. Branch
definitions, entry counts, and basket sizes are preserved, and the
on-disk basket grouping can differ from the source.

```bash
../root-build-tagma/bin/root -l -b -q 'tagma_make_uncompressed.C("/path/to/local.root", "Events", "tagma_uncompressed.root")'
```

The benchmark takes the uncompressed file as its tenth argument and
reports the `baseline_uncomp` row over the same entries:

```bash
../root-build-tagma/bin/root -l -b -q 'tagma_bench.C("/path/to/local.root", "Events", -1, 2560, 3, 1, "tagma_store.bin", 0, 0, "tagma_uncompressed.root")'
```

## Warm sources

The harness reads each local source once through the page cache in an untimed
pass before the timed pass. The eleventh argument, `warm_cache`, controls it
and defaults to on. Every row then measures the read path against resident
data, which is what makes the rows comparable: without the pass the row order
decides the result, because a pass over the uncompressed rewrite evicts the
store. The same comparison measured the coordinate row at 2.79 s, 3.56 s and
4.05 s across unwarmed runs, and at 1.758 s to 1.814 s with the pass on, while
the mapped row moved from 1.06 s to 1.373 s to 1.436 s. Pass 0 to measure the
medium instead, and read the rows as a sequence in that case.

A remote URL is never warmed. Its access cost is what the remote row is about,
and a warm pass would move the whole file over the network.

## What to record

| Quantity | Source |
| :--- | :--- |
| Wall time and CPU time per path | `TStopwatch` in the macro output |
| Request count and coordinate-served count | `TFile::GetReadCalls` and `GetTagmaReadCalls` |
| Bytes moved | `TFile::GetBytesRead` delta |
| System call count | `TFile::GetSysReadCalls` delta, counted in `TFile::SysRead` |
| Derived per-event metrics | `reads/ev`, `bytes/read`, `syscalls/ev`, `MB/s` in the macro output |
| Cache efficiency and miss rate | `TTreePerfStats` pass, enabled with the eighth argument (e.g. `perf_entries = 10000`); requires treeplayer |
| Analysis workload | same selection and MET_pt histogram on both paths, enabled with the ninth argument; `analysis_match` verifies identical results |
| Compression control | the `baseline_uncomp` row: the same workload on the uncompressed rewrite, read through the ordinary path; enabled with the tenth argument, and written by the harness itself in synthetic mode |

The system call count is meaningful for local files, where every
`TFile::ReadBuffer` request is served by one `TFile::SysRead`. Remote
sources (root:// URLs) read through the network plugin instead, so the
syscall column stays zero there; the request count and bytes moved still
apply. The mapped coordinate row serves every covered record from the
mapping with zero read system calls, the syscall column stays zero, and
the mapped pages are demand-paged once by the kernel with sequential
locality.

## Interpretation

- Baseline reads per event near one or above with small bytes per read:
  the scattered singular-read signature, the term M1 attributed to I/O
  wait
- Coordinate reads per event of exactly one at the record size: the
  fixed-width record path collapses the per-event scatter into a single
  aligned read
- A self-describing collection store reads the index record and then the
  event's packed data slice per entry, so its reads per event is the two
  reads that entry read costs (fewer when a slice is empty), and the bytes
  moved are the store's payload rather than a fixed-width projection
- Mapped coordinate reads per event of exactly one with zero read
  system calls: the byte source is the mapped region, and the read path
  never reaches the medium for mapped data, the structural removal the
  plan describes
- Wall time per event scales with the request count when the two paths
  move the same payload bytes: the overhead is per request, the target
  of the coordinate store
- A `baseline_uncomp` row near the coordinate row means decompression
  carried the measured gap; a row near `baseline` means the addressing
  carries it. Both baseline rows move the same leaf payload through the
  same read path, so the difference between them is decompression alone

The real-data run measures the baseline against the remote EOS file and
the coordinate paths against the local store file. The two paths live on
different media by construction; the reported request count and bytes
per read are media-independent, while the wall-clock split reflects the
remote latency of the baseline. The mapped coordinate row requires a
Unix-like platform (mmap), like the canonical CoordSpaceM reference.
