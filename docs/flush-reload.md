---
title: FLUSH+RELOAD
description: An interactive introduction to the FLUSH+RELOAD cache side-channel technique.
---

# FLUSH+RELOAD

Justin Owusu · COMP 495 mentored research

FLUSH+RELOAD is a cache side-channel technique that allows an attacker to infer whether a victim accessed a particular memory location by measuring memory access times.

## Why cached reads are faster

Modern processors use caches to store recently accessed data. Accessing data that is already in the cache is much faster than retrieving the same data from main memory.

FLUSH+RELOAD takes advantage of this timing difference. If an attacker and victim map the same underlying physical memory line, the attacker can monitor a specific memory location and infer whether the victim accessed it.

Two reads can return the same value and still take different amounts of time. The value is part of the program’s visible result. Whether its cache line is already present is an implementation detail. Timing gives an observer a clue about that hidden state.

In *FLUSH+RELOAD: A High Resolution, Low Noise, L3 Cache Side-Channel Attack*, Yuval Yarom and Katrina Falkner showed that this timing difference can reveal activity across protection boundaries. Their experiments used shared physical pages and the last-level cache to observe access patterns even when the programs ran on different cores. Cache Quest borrows one question from that research: during this interval, did someone access the shared line? [Read the original FLUSH+RELOAD paper (USENIX Security 2014).](https://www.usenix.org/conference/usenixsecurity14/technical-sessions/presentation/yarom)

## Four phases of FLUSH+RELOAD

The attack consists of four main steps:

1. **FLUSH** — The attacker removes the cached copy of the shared line so it starts out absent. Otherwise, a fast reload could come from an earlier access, even if the victim never touched the line during this observation.

2. **WAIT** — The attacker allows the victim to execute. If the victim accesses the monitored location, it may be brought back into the cache.

3. **RELOAD** — The attacker accesses the same memory location and measures how long the access takes.

4. **INFER** — The attacker uses the measured access time to infer the victim's behavior.

A fast reload suggests that the memory location was already in the cache, meaning the victim likely accessed it.

A slow reload suggests that the location was not in the cache, meaning the victim likely did not access it.

## What access patterns can reveal

The attacker does not directly read the victim's private data. Instead, the attacker observes how the victim's execution changes the cache.

If a victim's memory accesses depend on secret information, these cache observations can reveal information about that secret.

In simplified form:

**Secret → Victim Memory Access → Cache State → Timing → Attacker Inference**

## What the simulation assumes

The model captures three features of real hardware. Two programs can share the same physical memory line. Removing its cached copy leaves the underlying data intact. Reading that line generally takes less time when a copy is already cached. The state that matters is the one **just before the reload**. After either a hit or a miss, the observer’s read leaves the line cached.

Cache Quest represents the cache hierarchy with a single present-or-absent flag for each line. Only the victim can bring X back between flush and reload. On a real processor, a prefetcher might bring X back early, or another access might evict it. Either event makes timing a less certain guide to what the victim did.

**All timing values are illustrative.** The model assigns 42 cycles to a hit and 186 to a miss and uses 100 cycles as the cutoff. The C example chooses between those constants by checking the flag. It never times a memory access on your processor. In the arena, reload latency is the cost of that one read, while total cycles include the other simulated steps.

<figure class="cq-figure">
<table class="cq-paths"><caption>Two paths through the same reload</caption>
<thead><tr><th scope="col">Before reload</th><th scope="col">Reload time</th><th scope="col">After reload</th></tr></thead>
<tbody><tr><th scope="row">X present</th><td><b>42 cycles</b><span class="cq-bar hit"></span></td><td>X present</td></tr>
<tr><th scope="row">X absent</th><td><b>186 cycles</b><span class="cq-bar miss"></span></td><td>X present</td></tr></tbody></table>
<figcaption>Simulated latency reflects where X was before the read. Both paths end with X in cache.</figcaption>
</figure>

## Step through a cache reload

X is a memory location. Watch the value of `cached` when the program chooses a reload time: 42 simulated cycles for a hit or 186 for a miss.

<div data-quest-experiment></div>

```c { runnable=true title="Cache reload" editable=true }
#include <stdio.h>

int main(void) {
    int cached = 1;
    // Flush the cached copy of X.
    cached = 0;

    // The victim reads X.
    cached = 1;

    // Use the state before reload to choose its latency.
    int latency = cached ? 42 : 186;
    cached = 1;
    puts(latency < 100 ? "Hit" : "Miss");
    return 0;
}
```

[Open Cache Quest](cache-quest.html)

Continue to [Spectre and the cache](spectre.md).
