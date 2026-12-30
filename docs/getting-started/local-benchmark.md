---
icon: lucide/laptop
---

# Local benchmark

Run the same tests on your own machine or server and compare them with the [published results](https://fabianwimberger.github.io/cloud-bench/). No cloud credentials are needed.

## Requirements

- Linux with apt, pacman, dnf, yum, zypper or apk
- Root access, to install tools and for direct disk I/O
- `sysbench`, `fio`, `jq` and `bc`. The script installs whichever is missing

## Run it

```bash
git clone https://github.com/fabianwimberger/cloud-bench.git
cd cloud-bench
sudo bash scripts/run-local-bench.sh
```

<video class="only-light" src="../assets/local-bench-light.mp4" poster="../assets/local-bench-light-poster.webp" autoplay muted loop playsinline controls aria-label="Terminal: run-local-bench.sh measures CPU, memory and disk, then prints a table with the six results"></video>
<video class="only-dark" src="../assets/local-bench-dark.mp4" poster="../assets/local-bench-dark-poster.webp" autoplay muted loop playsinline controls aria-label="Terminal: run-local-bench.sh measures CPU, memory and disk, then prints a table with the six results"></video>

<p class="fine">Run in a small virtual machine, waiting times cut.</p>

!!! warning "Stop other workloads first"

    A busy system skews the result.

## What it runs

| Benchmark | Tool | Parameters |
|---|---|---|
| CPU single-thread | sysbench | `--cpu-max-prime=20000 --threads=1` |
| CPU multi-thread | sysbench | `--cpu-max-prime=20000 --threads=<nproc>` |
| Memory read | sysbench | `--memory-oper=read --memory-total-size=1G` |
| Memory write | sysbench | `--memory-oper=write --memory-total-size=1G` |
| Disk IOPS | fio | `randread bs=4k iodepth=32 direct=1 runtime=20s` |

Each test runs 5 times and the median is taken, as in the published results.

## Output

- A summary table in the terminal
- `bench-<hostname>-<date>.json` in the current directory, in the same structure as the published results

Results stay on your machine and are not uploaded.

Disk IOPS depend heavily on the storage type (NVMe, SSD, HDD) and the filesystem. For a fair comparison, check that direct I/O (`direct=1`) is supported on your setup.
