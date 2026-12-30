---
icon: lucide/house
hide:
  - navigation
  - toc
  - path
---

<div class="hero" markdown>
<div class="hero__text" markdown>

# What does your money buy in the cloud?

The same CPU, memory and disk tests on 38 instance types from seven providers, with the price next to every result.

[Open the dashboard](https://fabianwimberger.github.io/cloud-bench/){ .md-button .md-button--primary }
[Set up your own runs](getting-started/setup-guide.md){ .md-button }

</div>
<div class="hero__media">
<video src="assets/demo.mp4" poster="assets/poster.webp" autoplay muted loop playsinline controls aria-label="Filtering the dashboard to two providers, sorting by multi-core result, comparing two instances and opening the history of one"></video>
</div>
</div>

<div class="grid cards" markdown>

-   :lucide-ruler: **Same tests everywhere**

    ---

    sysbench for CPU and memory, fio for disk, on Ubuntu 24.04. Five runs each, the median counts.

-   :lucide-coins: **Price per result**

    ---

    A value column divides score by monthly price. Prices show in EUR or USD.

-   :lucide-chart-line: **History per instance**

    ---

    Each run is kept, so you can see how much one instance type varies over time.

-   :lucide-laptop: **Compare your own machine**

    ---

    A standalone script runs the standard tests locally. Results are not uploaded.

</div>

## Quick start

Measure your own Linux machine. No cloud account needed.

```bash
git clone https://github.com/fabianwimberger/cloud-bench.git
cd cloud-bench
sudo bash scripts/run-local-bench.sh
```

Compare the printed numbers with the [dashboard](https://fabianwimberger.github.io/cloud-bench/). Details are on the [Local benchmark](getting-started/local-benchmark.md) page.

!!! warning "Cloud runs cost money"

    Benchmarking a provider creates real servers on your account. If cleanup fails they keep billing. Set a budget alert first, as described in the [Setup guide](getting-started/setup-guide.md).

## A closer look

=== "All instances"

    ![Dashboard with summary tiles, filters and the instance table](assets/dashboard.webp)

=== "Side by side"

    ![Two instances compared by specs, price, raw results, score and value](assets/compare.webp)

=== "History"

    ![Score history of one instance with a table of its runs](assets/history.webp)

<p class="fine">Screenshots and clip show the public dashboard with results generated on 29 December 2026. The dashboard has a dark theme only.</p>
