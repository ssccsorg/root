# Open fronts

What the store already shows, what a workstation can still measure or fix, and
what needs infrastructure. The split is deliberate: a claim is never written
where a measurement belongs, and a measurement on ten cores is never written as
if it were the production number.

## Established

| Claim | Evidence |
| :--- | :--- |
| O(1) addressing, unchanged APIs, byte-exact reads | the tagma gtests |
| The read path beats the compressed baseline on a medium slower than the decompressor, and loses on a resident file | `tagma_block_read.C`: re-taken, three samples a regime: cold, compressed 12.7 s against plain 14.7 s; warm, compressed 12.5 s against plain 1.2 to 2.4 s. The recorded row, 12.4 s at 572 MB/s against 14.6 s and the baseline's 177.4 s, is reproduced. The compression advantage belongs to the medium; the rows and their basis are in `result/reference.json` under `remeasure_2026_12_08.read_path_on_the_collection_store` |
| Compression keeps the read path and shrinks the file | 7,082,290,985 to 2,897,372,849 bytes, 2.444x; the recorded build was 16 bytes smaller and the difference is unattributed (`result/reference.json`, `remeasure_2026_12_08.read_path_on_the_collection_store`) |
| A read serves only the collections a selection enables | the scalar-only harness row, 4.29 s on the plain collection store against 4.2 s recorded (`remeasure_2026_12_08.collection_store_entry_rows`) |
| A columnar store reads through the same leaves | the columnar io and tree gtests |
| The whole state reads in one or two requests whatever the order | `tagma_scatter.C` entry rows: 0.108 s scattered against 0.107 s sequential over 2,000 events, the fields delivered, against the baseline's 204.0 s |
| A coordinate resolves a dataset without a scan | `tagma_dataset_bench.C`: a run resolves to its shard while the chain scans the run branch, 11.1 s over 38 files |

### Scattered, event-selected reads

The regime the work was aimed at, and the one the earlier rows missed: reads in
list order rather than a scan. Measured with `tagma_scatter.C`, 2,000 events in
sequential and shuffled order on the same disk, the store row copying the record
from the mapping or decompressing the block it falls in, the baseline driving
`TTree::GetEntry` with no branch addresses.

| order | row | seconds | requests | requests/event |
| :--- | :--- | ---: | ---: | ---: |
| sequential | store mapped | 0.003 | 2,000 | 1.00 |
| sequential | store block | 0.005 | 2,000 | 1.00 |
| sequential | baseline | 0.445 | 7 | 0.004 |
| scattered | store mapped | 0.000 | 2,000 | 1.00 |
| scattered | store block | 0.030 | 2,000 | 1.00 |
| scattered | baseline | 203.994 | 1,365,153 | 682.6 |
| scattered | baseline+cache | 200.005 | 16 | 0.008 |

The entry rows settle it at the layer the baseline reads at. Reading the whole
event, the index record and the slice with the 1,380 field branches delivered,
costs 0.108 s scattered against 0.107 s sequential over 2,000 events, so the
store's cost does not move with the order. Against the baseline's 204.0 s over
the same events that is about 1,890 times, payload for payload and delivery for
delivery, or about 360 times for the compressed store, whose read decompresses the
8 KB block a record falls in. The win is therefore not in the scan, where the
store is 12 to 14 times ahead on the read path, but in event-selected access,
where it is three orders of magnitude at a measured two reads per event.

The cache is not the answer under scatter. A 64 MB `TTreeCache` per file
collapses the read calls to 16 and leaves the time where it was, 200.0 s against
204.0, so the scattered cost is the traversal and the decode of every event, not
the reads, and a cache cannot hold the working set. The store removes that cost
by addressing, which is the thesis.

The penalty is a basket boundary, not a slope. The first basket of the measured
file covers entries 0 to 999, and a scattered list inside it reads like a scan, 6
requests at 500 and at 1,000 events, 0.076 to 0.093 s; a list that spans a second
basket collapses, 1,365,153 requests at 2,000 events, because a jump between
baskets invalidates the current basket of each of the 1,380 branches. The
store's count is flat across that threshold. Two caveats remain: the baseline
has no branch addresses, so it delivers nothing into analysis variables, and the
entry rows are the fair comparison; and the count is 2,000 because the scattered
baseline does not finish more on a workstation.

The compressed store paid for scatter because a record read decompressed the
whole block it fell in, the block size over the record size, 205 for the default
256 KB against 1,280 bytes. The block size is now a parameter of `Compress` and
the store's descriptor records it, so a reader needs no setting and
`tagma_compress.C` writes a store at a chosen size. At 8 KB the scattered read
falls to 16 microseconds per event against 222, and the file only grows from
2.897 to 2.990 GB, 2.44 to 2.37 times, while the scan gives up a little, 1.5 to
4 microseconds per event. Small blocks are therefore nearly free in ratio and
much better under scatter.

### The dataset level

Step two of ssccs #121: whether a coordinate addresses a dataset rather than a
file. `tagma_shard.C` splits the collection store into one shard per run, each
shard declaring its own lumi and event axes, `tagma_root_shard.C` splits the
ROOT tree into one file per run, and `tagma_dataset_bench.C` holds the same
partition as stores, as a `TChain`, and as the manifest both sides share.
Measured on the M1 file, 38 runs, the largest run 281,515 events, sources
warmed:

| subject | operation | seconds | note |
| :--- | :--- | ---: | :--- |
| store | attach | 0.687 | 18.1 ms per file, descriptor read, parse, map |
| chain | attach | 0.002 | 0.05 ms per file, names only |
| chain | headers forced | 0.355 | 9.3 ms per file, the cost the store's attach pays up front |
| chain | select by run | 11.1 | no run index, the range comes from a scan of the run branch |
| manifest | read | 10.3 | one file, all branches, no branch addresses, 36 microseconds per event |
| store | read path | 1.6 | 942,333,903 bytes at 600 MB/s, no delivery |
| store | entry layer | 29.0 | 78.9 microseconds per grid cell over 368,008 cells, 54.5 over the first 2,000 |

The coordinate resolves a run to its shard with no scan, which is the dataset
level claim. Two costs on the store side are recorded rather than argued. The
descriptor is parsed per file and repeats the field table the shards share:
18.1 ms per file against the chain's forced 9.3 ms. The dense grid the partition
lays out carries 2,862,780 cells for 2,315,223 events, 1.24 times, and the
largest run 368,008 for 281,515, 1.31 times; the cells the events do not occupy,
the padding, are 19.1 percent of the grid, and the walk pays them as well as
the bytes. The entry layer is 2.8 times the chain's per-event read over the same
run, and its per-cell cost rises with the scale of the walk: 54.5 microseconds
over the first 2,000 cells against 78.9 over 368,008.

The dataset's run and lumi axes are slots while the record carries the physical
run, luminosity block, and event number. Over the physical luminosity block
values a dense axis would carry 14,710,139 cells, 84.3 percent of them padding,
5.14 times the grid the slot axes lay out; the alternative is a block table of
2,348 entries, so where the slot-to-physical mapping lives is open.

## Measurable or fixable here

### 1. Thread scaling at workstation width

Measured with `tagma_mt.C`, which gives every worker its own file object and a
disjoint range: the store row reads the whole payload through the byte source,
the baseline rows drive `TTree::GetEntry` over the same events with no branch
addresses, so all rows move the data with no field copy, on the same disk. The
cached row sizes a 32 MB `TTreeCache` per worker, the configuration a production
job uses.

| threads | store_s | store_MB/s | base_s | base+cache_s | base/store |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 1 | 12.81 | 553 | 184.3 | 179.3 | 14.4 |
| 2 | 9.43 | 751 | 90.9 | 92.0 | 9.6 |
| 4 | 5.14 | 1378 | 49.2 | 50.6 | 9.6 |
| 8 | 2.66 | 2661 | 32.6 | 43.9 | 12.3 |

Both scale, and the store scales 4.81 times over eight threads against the
baseline's 5.65, so the store's lead narrows from 14.4 to 12.3 times rather than
widening. That is the expected shape: the store is bandwidth bound, 553 to
2661 MB/s being sublinear on eight cores, while the cache-less baseline is I/O
bound and parallelizes well.

The cache stays within three percent of the cache-less row at one through four
threads, where each worker reads a contiguous range and the cache is redundant
under sequential access, and it departs at eight, 43.9 s against 32.6, a single
run whose condition the record does not establish. The concern that threads
degrade a shared cache is therefore not reproduced here; a shared cache or a
scattered, remote pattern would be needed to test it, and that pairing is open.
The assumption that more threads would widen the store's lead is not supported
either way. This machine has ten cores, so the row ends at eight and O(128) is
an extrapolation. The 128-core row needs a larger system and is not measured,
but it is predicted and not guessed: the per-event request count is
media-independent and settled at the scale measured, one or two for the store
whatever the order against hundreds for the baseline once its entries span a
basket, so the tendency holds at 128 cores and only the wall-time magnitude
needs the machine.

### 2. A column-major physical layout

Today a read decodes the blocks of the selected collections, and within a
collection the whole slice, so the store is column independent: its read path
crosses the RDataFrame ramp near 42 scalar columns and its whole-event row,
delivery included, near 960, so upstream wins on any selection that reads a
small fraction of the event, below those crossovers. The
layout is event major, one index record per event and its packed slice after
it, so a block of the data region holds many events of one collection range and
the selection cannot shrink it.

The structural fix is to lay the data region out by column, so the events of one
field are contiguous and a selection decodes only the columns it reads. That is
a new store layout: the descriptor carries the layout kind and the block length,
and the address arithmetic, the writer, and the reader follow it. The field copy
did not have to change. This is the largest open front, and the arithmetic below
is what decides its shape.

The transposition is per block, not per store. A store-wide transposition needs
every field's total before the first byte is written, which the single-pass
writer cannot know, so a block of B events is buffered, transposed, and
appended. B is the one free parameter.

Addressing one event's field needs two things the event-major layout does not:
where the field's run starts, which is the block's data base plus the runs of the
fields before it, and where the event sits inside that run, which is the prefix
of that collection's counts over the earlier events of the block. Both follow
from the block's object counts, and reading those counts for one event means
reading the block's index region, B records. A block table therefore carries the
run start per field and the prefix count per collection per event,
`8F + 4CB` bytes per block for F collection fields and C collections, which is
`8F/B + 4C` bytes per event.

For a schema of 150 collection fields and 3 collections, a block of 64 events
costs 30.8 bytes per event, 71 MB over the 2,314,223-event fixture, 2.4 percent
of the 2.99 GB store; at 1,024 events the table falls to 13.2 bytes per event,
31 MB. Those field counts are an illustration, not a measurement of the
fixture's schema.

The block length trades against the row that wins today. `tagma_column_probe.C`
measured the data region of a whole-event read at 1.83 times the event-major
order at 64 events per block, against a read path that is 10 to 12 percent of the
120-second whole-event row, so it predicted the row would move by 1.09 to 1.11
times at 64. The prediction is about the data region alone; the reader that now
exists adds a copy the probe did not model, and its measured row moves 1.18 times
at 64, flat in the block length.

On the probe's own terms the order is not monotonic: 16 events costs 2.29 times
where 64 costs 1.83. The block length is therefore a measured point rather than a
trend. Only the rows up to 64 events reproduce: a repeat of the probe on the same
machine gave 14.07 times at 256 events and 10.56 at 1,024 where the recorded rows
carry 9.67 and 5.96, so the two largest blocks are not quoted, and 64 is the
length the reader was measured at.

What the table buys is the scatter claim, the store's strongest. A single-event
read needs the block's table entry, 1,968 bytes at these values, and the field's
run: two reads and about the bytes the event's slice costs today. Without the
table the same read would need the block's index region, 164 KB at 64 events, to
find the prefix. The table is what keeps one to two requests per event under a
scattered order, and that count assumes the reader takes the field's own bytes.
It cannot: the run of a field covers every event of the block, so a scattered
read takes the block's region of that field, and the measured row below is what
that costs.

The reader exists. When the loaded entry falls in another block, the tree reads
that block's table entry and the region the enabled fields occupy, reconstructs
each event of the block into the buffer the field copy already reads, and keeps
them until another block or another selection is asked for. `CopyTagmaField`
does not change, and a scan pays the block reads once per block rather than once
per event. `ReadStore` accepts the kind and derives the table size from the
block division, so a store's own descriptor reaches the read gate; the block
source, which walks the event-major region directly, still refuses it.

That the reader reconstructs what the writer transposed is pinned at two layers:
the io test rebuilds every event of a two-block fixture through the table, and
the tree gate reads a columnar store through the leaves and pins that the events
of a loaded block cost one read each.

The cost is measured on a real run, `run_27_279966`, 7,277 events carrying the
schema of the whole-file store: 974 scalars, 406 array fields in 19 collections,
an index record of 1,280 bytes, a data region of 14,368,199 bytes.
`tagma_make_store.C` writes the same source twice at a chosen block length, so
the rows differ only in the layout, and the whole-event row is the harness's
entry layer with every branch enabled, warmed.

| layout | wall s | reads per event | bytes moved | store bytes |
| :--- | ---: | ---: | ---: | ---: |
| event-major | 0.408 | 2.00 | 23,682,759 | 23,731,774 |
| block 16 | 0.412 | 1.19 | 26,294,999 | 25,762,894 |
| block 64 | 0.416 | 1.05 | 24,752,167 | 24,656,542 |
| block 256 | 0.420 | 1.01 | 24,377,015 | 24,390,190 |
| block 1,024 | 0.419 | 1.00 | 24,340,295 | 24,380,350 |

The block halves the requests and costs two percent of the wall time: 0.416
against 0.408 at 64 events, where the probe predicted 1.09 to 1.11 times. The
difference between the prediction and the result is the reader. The probe
measured the data region in two orders, and the reader reorders the bytes back
into the slice the field copy reads, which is a copy per field per event; that
copy costs about as much as the order saves. The block length does not move the
row, and it cannot: the requests fall to one per event and the copies stay.

A narrower selection changes the picture, and 2,000 events of the same shard
measured through `tagma_scatter.C` show it. Reads, then bytes moved per event:

| selection | layout | scan s | scan reads | scan bytes/event | scatter s | scatter reads |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| all fields | event-major | 0.112 | 4,000 | 3,261 | 0.114 | 4,000 |
| all fields | block 64 | 0.115 | 2,096 | 3,458 | 0.127 | 7,796 |
| `Muon_*`, 55 fields | event-major | 0.026 | 3,953 | 1,607 | 0.026 | 3,953 |
| `Muon_*`, 55 fields | block 64 | 0.023 | 2,096 | 1,765 | 0.031 | 7,796 |
| `Muon_pt` | event-major | 0.009 | 3,953 | 1,289 | 0.009 | 3,953 |
| `Muon_pt` | block 64 | 0.005 | 2,096 | 1,439 | 0.011 | 7,796 |

Three things follow from the rows, and the first is the one that decides the
front. A narrow read does not move fewer bytes under the columnar layout: the
event-major reader already reads only the span the enabled fields fall in, so
both layouts move the same field bytes, and the columnar one adds the block
table and the block's share of the range per event, 150 to 158 bytes at 64
events. Second, a one-field read costs about the index record either way, 1,289
bytes against 1,439, so neither layout can go much below 1,280 bytes per event
while the record stays as wide as the schema makes it. Third, a scan halves its
requests under the columnar layout, 2.00 to 1.05 per event, and takes a quarter
less time on the narrow selections, while a scattered order pays 3.90 requests
per event instead of 2.00 because it changes block almost every event.

The scatter claim does not survive the layout, and the reason is the block span.
A scattered order changes block almost every event, since 2,000 events over 114
blocks rarely land two in a row in the same one, so each event reads the
enabled fields' region of the block: 61 MB against 3.2 MB for the whole `Muon_*`
selection over the same events. The wall time rises by 19 percent only because
the shard fits the page cache; over a store that does not fit, that region is
the read.

So the layout, measured on an uncompressed store, ties on a scan and loses on a
scattered order. What it buys is one request per event on a scan and a smaller
read per field, and what it pays is the block's bytes per scattered event. The
premise of the front, that a narrow selection decodes only its columns, is not
what an uncompressed store shows: the packed slice is already column pruned at
field granularity, so the transposition reorders the same bytes. A compressed
store is where the premise could pay, because a block of one field's run is what
a decompressor can leave out, and that is a store this branch does not write.

The block length does not move a scan past 64 events, so the smallest length
that reaches one request per event is enough, and a smaller length is what a
scattered order wants, since its cost is the block's bytes. Ship beside or
replace is settled for now: a store chooses by workload and the descriptor
carries the kind. What stays open is whether a compressed columnar store turns
the tie into a win, and the same rows on a store the page cache cannot hold.

### 3. The delivery layer

The whole-event row costs 57.6 microseconds per event in the branch
machinery, against 12.5 s of read path in a 138 s row on the plain store. The
read path is won; the delivery is not. Fewer fields copied and a cheaper copy
per field are straight wins, and they matter for an analysis that reads most of
the event. The figure is a single-file figure: over a shard at dataset scale
the same layer costs 2.8 times the chain's per-event read, and its per-cell
cost rises with the walk's scale, 54.5 microseconds over the first 2,000 cells
against 78.9 over 368,008; front 5 is what would settle that rise.

### 4. The claims

The forum thread still carries the projection numbers, the `Legacy` label, and
the read rows that were paired across layers. The corrected read-path result,
the compressed store, the crossover, and the dataset level belong in it, and it
should hear them: the compressed comparison that was asked for favours the
store on the read path, and the honest scope is the read path, wide selections,
and event-selected access.

### 5. The walk's per-cell cost

The entry layer over one shard costs 54.5 microseconds per grid cell over the
first 2,000 cells and 78.9 over 368,008, same shard, same warmed state, and the
rise is not attributed. It is what gives the single-file 57.6 microsecond
delivery figure its scale condition.

## Needs infrastructure

### 1. O(128)

A many-core node, a sponsor cluster, or a rented NVMe instance. The O(10)
measurement gives the trend as a deterministic prediction: the request count per
event is media-independent, one for the store against hundreds for the baseline,
and it is settled at the scale measured, so the tendency holds at 128 cores and
only the wall-time magnitude needs the machine.

### 2. Multi-TB

Local NVMe or EOS access. The workstation holds the 2.15 GB Open Data file and
a 10.86 GB uncompressed control, so multi-GB is covered and multi-TB is not.

### 3. The remote regime end to end

EOS or XRootD, where the per-request cost the work is aimed at actually shows.
The 2,000-event remote row is measured (`result/reference.json`,
`remeasure_2026_12_08.real_remote_2k`): the baseline spends 86 to 130 s of wall
against 1.6 to 2.3 s of cpu, so the medium is the wall. The end-to-end multi-TB
run over EOS remains open.
