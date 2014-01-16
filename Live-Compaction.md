# Sirius Live Compaction with SWAL

## What is SWAL
SWAL stands for the "Sirius Write Ahead Log". This provides atomicity,
durability and isolation. However this solution was designed with the Sirius
In Memory Distributed Data Store and not for a Database.

## Key Attributes
Key attributes that make the Sirius Write Ahead Log (SWAL) unique are :

### SWAL Format 
The entries into the SWAL le are idempotent so by
exposing them in data le along with the keys in the keys le allows us
to do compaction at runtime or "live".

### Live Compact 
Live compaction is a technique that lets any program
that uses the Sirius library be able to compact the data written to its
Write Ahead Log (WAL) during runtime.

### Replay-ability 
Iterating over all of the events in the log, in strict order, should be possible and ecient.
### Compact-ability 
Receiving an unbounded stream of events the write-ahead log may grow without bound. 
With the observation that any event in the log may nullify some set of previous events, there must be a way to transform a log to a format in which those nullied events are removed. This provides a means for bounding log growth.
### Ecient Random Access 
It must be possible to eciently select an arbitrary subrange of events from a log.

## Compaction
Live compact uses a new SWAL implementation. A newly segmented SWAL
le uses the original backend les, but structures them in directories known as
Segments. It splits o new Segments after a congurable number of events. A
newly-split segment has a numerical "name", which is the previous segment's
name + 1.
 
Pseudo Code
`These segments are divided into two parts:
- inactive, which consist of the read-only files from closed segments
- active, which is where new writes are applied
Compaction consists of:
- for each inactive segment S, where S.keys-applied == false:
- gather the keys(S)
- for each inactive segment S', where S'.name < S.name:
- build S'.compacting, which consists of all events in S' whose keys
were not found in keys(S)
- for each inactive segment S', where there exists S'.compacting
- replace S' with S'.compacting
- mark S.keys-applied = true
`
There is no internal compaction of a segment. This may be a future
enhancement.


Figure 1: Compaction in motion with compacting segments and 1 active segment

Compacting
3
Figure 2: The initial state with inactive segments and one active segment
Segment Merging
Merging is the process where adjacent compacted les are combined. When
two adjacent les have an aggregate size less than the maxEventsPerSegment,
and both have had their keys applied in compaction, they can be merged
into one. After a round of compaction has nished, a round of merges will
be triggered. The time to do this will be included in the "compaction time"
metric. It shouldn't be much in the general case.
4
Figure 3: The nal stage that shows compacted segments and with merging
and one active segment
Conguring Live Compaction
Live compaction can be enabled by setting the following parameter;
COMPACTION_SCHEDUKE_MINS(sirius.log.compaction-schedule-mins)
option to and non-zero value. The default vale is set to 0(OFF) and the size
of the segments is determined by the conguration option.
LOG_EVENTS_PER_SEGMENT
.
5
Choosing a Segment Size
The default size per a segment is set to 1 million entries per segment(FILE).
The system should be able to apply the keys of a newly closed "inactive" Seg-
ment in compaction, faster than a new Segment lls up. In other words, you
should choose a segment size so that compaction can keep up with updates."
`
S = maxeventspersegment (1)
N = numberofuniquekeysinWAL (2)
r(w) = rateofwritesintosystem(events=sec) (3)
r(c) = rateofcompactioninsystem (4)
Roughly, speed at which events can be read and then re-written to disk
(events/sec).
You must guarantee..
S > (N  r(w))=r(c) (5)
`