# Spectre and the cache

In *Spectre Attacks: Exploiting Speculative Execution*, Paul Kocher and colleagues showed how work a processor later discards can still leave evidence in its cache. [IEEE Symposium on Security and Privacy (2019)](https://doi.org/10.1109/SP.2019.00002).

A processor can predict which way a branch will go and start work before it knows the answer. When the prediction is wrong, the program resumes on the correct path. The values computed along the discarded path never become part of the program’s official result. A memory read along that path, however, may already have brought a line into the cache.

## What survives a wrong prediction?

Imagine running the same program twice. Both runs finish with identical output. In one run, speculative work brought a particular line into the cache. A later read of that line may finish sooner. The program’s output tells you what it computed. The timing can reveal something about work the processor discarded.

<figure class="cq-figure cq-fork">
<div class="cq-origin">Processor detects a wrong prediction</div>
<div class="cq-outcomes"><div><span>Speculative result</span><strong>Discarded</strong></div><div><span>Cache trace</span><strong>May persist</strong></div></div>
<figcaption>Rollback restores the correct program path. A line fetched along the discarded path may still be cached.</figcaption>
</figure>

## Where the cache side channel fits

Spectre and FLUSH+RELOAD answer different parts of the same question. In a cache-based Spectre example, a transient computation can use a private value in a way that affects which memory line becomes cached. Even after the processor discards the computation, the choice of line can still carry information about that value. A cache side channel makes that lingering difference observable through the time a later read takes.

That distinction shaped Cache Quest. The simulator starts with an ordinary victim read so you can study how a cache trace becomes a timing observation. Spectre explains why the same observation can matter even when the program’s visible output gives no sign that the read took place.

[Revisit the FLUSH+RELOAD example](flush-reload.md#step-through-a-cache-reload) · [Research overview](index.md)
