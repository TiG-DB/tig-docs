## Telemetry

Telemetry is data observed at a point in time that does not change the state of an entity, but may be analysed for trends (see the
whitepaper). It is either **live**, written as it is sampled, or [**historical**](#historical-readings), added later.
This document describes how telemetry is laid out, written and verified. It is a draft: the API shown is indicative, and
[Open questions](#open-questions) lists what is still undecided.

### Telemetry or state?

> Telemetry is *observed*; events are *done to* the entity.

A value that is measured, even one that changes slowly, is telemetry. A change made to the entity is an event, which updates state.

| Value | Kind | Why |
| --- | --- | --- |
| Free disk space | Telemetry | Observed |
| Battery health | Telemetry | Observed, even though it wears down slowly |
| Battery replaced | Event | Done to the device |
| Disk capacity | State | Changed only by an event, such as a disk being replaced |

An agent may *detect* a change from telemetry (e.g. a different disk capacity) and then record the matching event (see `EVENTS.md`).

### Streams

Telemetry is grouped into **streams**. A stream is one measured quantity from one source, such as `cpu.temp`, `disk.root.used` or `odometer`.

* Stream names are lowercase letters, digits, `-` and `.`, starting with a letter or digit. Dots separate namespaces.
* Each stream has its own folder under `/telemetry`, named after the stream.
* A stream is described by a `stream.yaml` file in its folder, so the data is self-describing.

```
telemetry/
  cpu.temp/
    stream.yaml
    2026/
      2026-10-22.csv     # sealed
      2026-10-23.csv     # latest chunk, still being appended to
  odometer/
    stream.yaml
    2026.csv                              # live readings
    historical/
      q4n8c2zd.yaml                       # where a batch of older readings came from
      q4n8c2zd.csv                        # the readings
```

#### Stream definition

```yaml
# telemetry/cpu.temp/stream.yaml
description: CPU package temperature
unit: celsius
columns:
  - name: value
    type: decimal
chunk: day
max_lag: 5m
```

| Field | Description | Format |
| --- | --- | --- |
| `description` | What the stream measures (optional) | Text |
| `unit` | The unit of the value columns | Text, e.g. `celsius`, `bytes`, `miles` |
| `columns` | The value columns, after `time` | List of `name` and `type` (`integer`, `decimal` or `text`) |
| `chunk` | How live readings are grouped into files | `hour`, `day`, `month` or `year` |
| `max_lag` | How long after sampling a live reading may still be written | Duration, e.g. `30s`, `5m`, `1h` |

A reading is a value observed at its time. A running figure, such as an odometer or an energy meter, is observed like any other value. An
amount totalled over a period, such as the units sold in a month, is not a reading (see [Open questions](#open-questions)).

`chunk` and `max_lag` go together. A stream with neither, such as a series that ended before the repository was created, takes only
[historical readings](#historical-readings).

A stream definition is written once, in the same commit as the stream's first reading, and never changed afterwards. Changing a unit or
a column would change the meaning of readings already recorded, so a stream that needs a different shape is a new stream.

### Chunks

A stream's live readings are stored in **chunk** files, each covering one period in UTC. The period is chosen to suit how often the stream is
sampled:

| `chunk` | Path | Suits |
| --- | --- | --- |
| `hour` | `YYYY/MM/YYYY-MM-DDTHH.csv` | Several readings a second |
| `day` | `YYYY/YYYY-MM-DD.csv` | A reading every few seconds to every few minutes |
| `month` | `YYYY/YYYY-MM.csv` | A reading every hour or so |
| `year` | `YYYY.csv` | Occasional readings, e.g. an odometer read at each service |

A chunk is **sealed** once the period it covers has ended and its `max_lag` has passed. Readings are only accepted in time order and within
`max_lag` (see [Writing](#writing)), so a sealed chunk can never receive another reading, and each chunk holds exactly the live readings for
its period.

#### Allowed changes

Within `/telemetry`, a commit may only:

* add a new stream (its `stream.yaml` and first chunk or historical batch),
* append rows to the end of a stream's latest chunk,
* add a stream's next chunk, or
* add, correct or delete a batch of [historical readings](#historical-readings).

Live chunks are **append-only**: a row in a chunk is never edited, reordered or deleted, and a chunk is never deleted or renamed. A stream
definition never changes. Historical batches are the exception, as they can be [corrected or deleted](#corrections).

Any other change breaks these rules. Verifiers can check this mechanically across a repository's history.

History is never rewritten, for example to downsample old readings, because that would invalidate signatures. A stream's resolution is
decided when it is written. Aggregates calculated from readings, such as hourly averages, belong in `/summaries`.

### File format

Chunks are [CSV](https://www.rfc-editor.org/rfc/rfc4180) files in UTF-8 with LF line endings. The first row is a header: `time`, then the
stream's columns in the order they are defined.

```
time,value
2026-10-23T10:15:00Z,47.5
2026-10-23T10:16:00Z,48.0
```

* In a chunk, `time` is the time the reading was sampled, in [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) UTC with a `Z` suffix, with
  optional fractional seconds to millisecond precision. Historical readings may be [less precise](#historical-readings).
* Times strictly increase through a stream's chunks.
* Decimals use `.` and no thousands separators. An empty field means no value.

CSV keeps uniform readings compact, diffs line by line and opens in any spreadsheet. As a guide, a reading every minute is about 26 bytes,
or about 37 KB a day and 13 MB a year before Git compresses it.

### Writing

Live readings are written to the repository as soon as they are sampled. When a reading is appended, the writer rejects it unless:

* the stream has a `chunk` and `max_lag`,
* its time is no earlier than *now* − `max_lag`,
* its time is no later than *now*, allowing a small skew,
* its time is later than the stream's previous live reading, and
* no [historical reading](#historical-readings) in the stream has the same time.

*Now* is the TiG clock (see below), not the device's clock alone.

A reading too old to be appended, such as one from before the repository existed or one buffered for longer than `max_lag`, is added as a
historical reading instead.

#### Cadences

Sampling, committing and signing happen at different rates:

| Cadence | Example | Set by |
| --- | --- | --- |
| Sampling | Every 60 seconds | The agent, per stream |
| Committing | Every 15 to 60 minutes, and when a chunk is sealed | The agent; a trade-off between data lost in a crash and the number of commits |
| Signing | Hourly or daily | The agent; one signature covers all earlier history (see `COMMITS.md`) |

Readings are written straight away but committed in batches, so one commit usually holds many readings.

### Historical readings

Historical readings are those added after the fact, such as mileages transcribed from old service records, data imported from another system, or
readings a device buffered while it could not write them. Where they are stored is what marks them: they are never appended to chunks.

They are added in **batches**. A batch is two files in the stream's `historical` folder, with the same name: a YAML file that says where the
readings came from, and a CSV file that holds them. The name is the batch's ID, 6 to 16 lowercase letters and digits, chosen at random and
unique within the stream.

```yaml
# telemetry/odometer/stream.yaml
description: Odometer reading
unit: miles
columns:
  - name: value
    type: integer
chunk: year
max_lag: 24h
```

```yaml
# telemetry/odometer/historical/q4n8c2zd.yaml
source: transcribed from the service book
evidence: [/evidence/1971-service-book.jpg]
notes: The figure for February 1971 is written over an earlier one
```

```
time,value
1969,8450
1970-06,19230
1971-02-17,27801
```

| Field | Description | Format |
| --- | --- | --- |
| `source` | How the readings were obtained (required) | Text, e.g. `transcribed from the service book` |
| `by` | Who recorded them | As for an event (see `EVENTS.md`, "Event format") |
| `evidence` | Files that support the readings | List of paths under `/evidence` |
| `notes` | Anything else | Text |

Readers must keep fields they don't understand and otherwise ignore them.

The CSV file has the same format and header as a chunk, except that:

* `time` takes any of the forms of an event's time (see `EVENTS.md`, "Times"): a year, month, day or instant, including ones before 1970.
  Use the most precise form known, and no more. A reading timed to a year, month or day was observed at some time in it.
* Rows are in the order of their times: by the start of the period each covers, then coarser before finer (`1953` before `1953-01`).

Batches may cover any periods and be added in any order, so older records can be imported after newer ones.

**One reading per time.** A stream never holds two readings with the same time, whether live or historical. Times are the same if they have
the same precision and cover the same period or instant, so a stream may hold a reading for `1970` and another for `1970-06`.

**Reading a stream.** A stream's readings are those in its chunks and its batches together, ordered as the rows of a batch are. A reader
that presents or passes on readings must be able to say which are historical.

#### Corrections

A mistake in a batch is corrected by editing its files, or deleting both, in a new commit, as for an event (see `EVENTS.md`,
"Corrections"). The earlier version stays in Git history. A batch keeps its ID, which is never reused, even after the batch is deleted.

Historical readings can be corrected because they are a record made after the fact, like an event. Live readings can't be, and a batch
can't override one.

#### Writing batches

When a batch is added or corrected, the writer rejects it unless:

* the stream is defined, and the CSV file has its header, at least one reading, and values of the columns' types,
* the files are in the formats above, with a `source`,
* a new batch's ID has never been used in the stream,
* every evidence file it lists is in the same commit or an earlier one,
* no time, or period it names, starts later than *now*, by the TiG clock (allowing a day for dates, which have no timezone), and
* the stream still holds one reading per time.

A merge must leave one reading per time too. If two writers gave the same time, the merge corrects or deletes one side's batch.

### TiG clock

The TiG clock is the device's clock, corrected by an offset measured against TiG Notary. It exists so that an honest device whose clock has
drifted does not have its readings rejected.

* **Baseline.** The operating system's clock, normally kept in step by NTP.
* **Offset.** Every signing request is a round trip to the notary, and the returned tag's `tagger` time is the notary's clock. The offset is
  estimated as the tag time minus the midpoint of the request's send and receive times. Tag times have one-second resolution, which is
  enough for checking `max_lag`.
* **Offline.** The last known offset is used, with the device's monotonic clock measuring time since it was taken. The offset is stored
  locally on the device and never committed.
* **Monotonic.** The clock never goes backwards. If the operating system's clock jumps back, it holds its last value until it catches up.

### Verifying

Notary signatures prove only that a commit existed *no later than* the signature's time (see `COMMITS.md`). For telemetry, a verifier can
check:

1. **Allowed changes.** Every commit makes only [allowed changes](#allowed-changes), so live chunks are only ever appended to.
2. **One reading per time.** At every commit, no stream holds two readings with the same time.

For live readings:

3. **Not future-dated.** Every reading added to a chunk has a time no later than the earliest signature covering that commit, allowing a
   small skew.
4. **Delay.** The gap between a reading's time and the earliest signature covering it. A gap much longer than `max_lag` is not a violation,
   since devices may be offline, but verifiers may flag it.

Signatures do not prove that a live reading was *not backdated*, because nothing shows that a commit was made *after* a given time.
See [Open questions](#open-questions).

For historical readings, which a verifier reports separately from live ones:

5. **Valid.** Every batch is well formed, and the evidence it lists is present.
6. **Not future-dated.** Every version of every batch holds no time, or period, that starts later than the earliest signature covering that
   version, allowing a day for dates.
7. **Delay.** The gap between a reading's time and the earliest signature covering it. Any gap is normal, but verifiers may show it, e.g.
   "recorded 73 years later".
8. **Corrections.** Every commit that corrected or deleted a batch: which key made it, and how long after the earliest signature covering
   the original.

A signature on a historical reading shows when it had been recorded, and nothing about when or how well it was measured.

### Library API

`tig-lib` implements this draft (see `include/tig/tig.h`):

```c
tig_status tig_clock_now(tig_repository* repository, int64_t* unix_ms);

tig_status tig_telemetry_stream_define(tig_repository* repository, const char* stream,
                                       const tig_stream_definition* definition);
tig_status tig_telemetry_append(tig_repository* repository, const char* stream, int64_t unix_ms,
                                const char* const* values, size_t value_count);

tig_status tig_repository_commit(tig_repository* repository, const char* message);
```

* `tig_telemetry_stream_define` writes `stream.yaml`, and succeeds without changing anything if the stream is already defined identically.
* `tig_telemetry_append` applies the checks in [Writing](#writing) and owns chunk paths and the CSV format, so callers never handle
  telemetry files themselves. Each reading is written to the working tree straight away, so it survives a crash before the next commit.
* `tig_repository_commit` commits everything written since the last commit, after checking that it makes only
  [allowed changes](#allowed-changes).
* A test clock can be supplied through `tig_options`.

Not yet implemented: historical readings, streams without a `chunk`, correcting the TiG clock by the notary offset, and signing
commits with the device key.

### Open questions

* **Proving readings weren't backdated.** A commit could carry a trailer quoting the latest signature tag, e.g. `TiG-After: <tag hash>`, which
  would show the commit was made after that time and give readings a lower bound.
* **Period totals.** Amounts totalled over a period, such as a month's sales from a ledger, need a start and an end, which a reading
  doesn't have. Whether TiG needs another kind of record for them is undecided.
* **Correcting live readings.** A faulty sensor's readings stay in the stream for good. Is a way to mark them wrong needed?
* **Several values per sample.** When should related values, such as per-core CPU temperatures, be columns of one stream rather than separate streams?
* **Well-known stream names.** Whether each vertical needs a registry of names (e.g. `odometer` for vehicles), so that tools agree on them.
* **Recording clock offset.** Whether the TiG clock's offset should itself be recorded as a stream, so verifiers can see how far a device's clock drifted.
* **Allowed skew.** The value of the small skew allowed for readings and signatures.
