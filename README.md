# Count-Min Sketch

Estimating how often each item appears in a data stream, using a small amount of memory that does not grow with the stream.

## The problem

A stream of items arrives one at a time labelled of course and it runs for a very long time. Naturally the number of different items is huge and not known in advance and at any moment we want to answer: *how many times has an item appeared so far?*

## The idea

The Count-Min sketch trades exactness for a fixed memory size. It is a table of counters with $d$ rows and $w$ columns, and each row has its own hash function $h_i$. And we perform 2 operations

- **Update($x$):** for every row $i$, add $1$ to the counter in column $h_i(x)$.
- **Query($x$):** return the minimum of the $d$ counters $h_1(x), \dots, h_d(x)$ point to.

## The guarantee
It is more or less an optimization problem, where one can find and prove the optimal choice of rows and columns to minimize memory.
The proof uses the expected number of collisions in a row ($\le N/w$) using Markov's inequality to turn that into a probability. It is worked out step by step in the report and the slides.

## Run the demo
**[Try the interactive demo](https://YOUR-USERNAME.github.io/count-min-sketch/)** &nbsp;
How to use it:

1. Click an item on the left to add it to the stream, or press *Start* for a random stream. The solid arrows show the counters it increases.
2. Click an item on the right to query it. The dashed arrows point to its counters, and the smallest one is the estimate.
3. Numbers on the left are true counts, and numbers on the right are the sketch's estimates.

Use the sliders to change the width $w$ and the number of rows $d$, and watch how the error shrinks as the sketch grows.

## Limitations

- The error is additive, $\varepsilon N$: small for frequent items, but potentially large relative to rare ones.
- Estimates are one-sided (never too low), but a single answer does not say by how much it is inflated.
- The analysis assumes insertions only.
- It answers "how many?", not "which items are the most frequent?" without extra structures.

## References

- G. Cormode and S. Muthukrishnan, *An improved data stream summary: the count-min sketch and its applications*, Journal of Algorithms 55(1), 58-75, 2005.
- J. L. Carter and M. N. Wegman, *Universal classes of hash functions*, Journal of Computer and System Sciences 18(2), 143-154, 1979.




