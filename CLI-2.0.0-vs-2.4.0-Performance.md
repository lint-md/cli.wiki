# CLI 2.0.0 vs 2.4.0 Performance

This page compares the published CLI packages for versions 2.0.0 and 2.4.0.

Test date: 2026-09-16.

## Test conditions

- Platform: Linux x64.
- Node.js: v24.15.0.
- Logical CPUs: 16.
- Runtime tool: Hyperfine.
- Memory tool: GNU `/usr/bin/time`.
- CLI 2.0.0 package: `@lint-md/cli@2.0.0`.
- CLI 2.4.0 package: `@lint-md/cli@2.4.0`.
- Core package: `@lint-md/core@2.5.2` for both CLI versions.

The repository has no `v2.0.0` Git tag.
The 2.0.0 package matches commit `e4c7906`.
The `v2.4.0` tag points to commit `0be5692`.

Using the same Core version isolates CLI and file scheduling changes.
An old lockfile can select a different Core version for CLI 2.0.0.

## Input data

The generated input repeats one title and one Chinese paragraph.

| Case | Input |
| --- | ---: |
| Small single file | 8,214 bytes |
| Small batch | 200 files, 8,214 bytes each |
| Large single file | 2,097,160 bytes |

The benchmark redirects CLI output to `/dev/null`.
Each command runs in a new process.

## Wall time

The table shows the arithmetic mean and standard deviation.

| Case | Runs | Warmup | CLI 2.0.0 | CLI 2.4.0 | Time change |
| --- | ---: | ---: | ---: | ---: | ---: |
| `--version` | 30 | 5 | 89.6 ± 2.9 ms | 70.8 ± 4.2 ms | -21.1% |
| One 8 KiB file | 20 | 3 | 175.6 ± 5.6 ms | 166.4 ± 7.2 ms | -5.2% |
| 200 files, default workers | 12 | 2 | 1.182 ± 0.035 s | 0.542 ± 0.013 s | -54.2% |
| 200 files, one worker | 12 | 2 | 1.222 ± 0.046 s | 1.322 ± 0.049 s | +8.2% |
| 200 files, four workers | 12 | 2 | 0.601 ± 0.016 s | 0.529 ± 0.010 s | -12.0% |
| One 2 MiB file | 10 | 2 | 10.534 ± 3.426 s | 10.671 ± 2.821 s | +1.3% |

A negative change means lower wall time.

CLI 2.0.0 uses one worker by default.
CLI 2.4.0 uses up to four workers for small files.
The default batch result is 2.18 times faster in CLI 2.4.0.

The large-file result has high variance.
It does not show a significant version difference.

## Peak RSS

The default-worker cells use five runs.
The fixed-worker cells use three runs.
The table shows median peak RSS.

| Worker mode | CLI 2.0.0 | CLI 2.4.0 | RSS change |
| --- | ---: | ---: | ---: |
| Default | 242,992 KiB | 347,760 KiB | +43.1% |
| One worker | 236,016 KiB | 161,416 KiB | -31.6% |
| Four workers | 458,668 KiB | 366,972 KiB | -20.0% |

Default CLI 2.4.0 uses more memory because it starts more workers.
CLI 2.4.0 uses less memory at equal worker counts.

Raw default-worker RSS values:

- CLI 2.0.0: `183316`, `235888`, `242992`, `248236`, `249096` KiB.
- CLI 2.4.0: `325472`, `341292`, `347760`, `406100`, `417956` KiB.

Raw one-worker RSS values:

- CLI 2.0.0: `217664`, `236016`, `249544` KiB.
- CLI 2.4.0: `161372`, `161416`, `162168` KiB.

Raw four-worker RSS values:

- CLI 2.0.0: `406708`, `458668`, `472720` KiB.
- CLI 2.4.0: `363824`, `366972`, `385688` KiB.

## Installed size

Fresh npm installations produced these `node_modules` sizes:

| Package | Installed size |
| --- | ---: |
| CLI 2.0.0 | 113 MiB |
| CLI 2.4.0 | 11 MiB |

CLI 2.4.0 reduces installed size by approximately 90%.
CLI 2.0.0 installs old lint tooling as runtime dependencies.
Later releases move or remove these dependencies.

The package contents alone increased from 70,073 bytes to 103,526 bytes.
The dependency reduction causes the smaller total installation.

## Findings

- CLI 2.4.0 improves the default small-file batch time by 54.2%.
- CLI 2.4.0 improves four-worker batch time by 12.0%.
- Single-worker batch time regresses by 8.2%.
- Small single-file time improves by 5.2%.
- Large single-file time is unchanged within test variance.
- Equal-worker memory use decreases by 20% to 32%.
- Default memory use increases because default concurrency increases.
- Installed dependency size decreases by approximately 90%.

Use the default `auto` mode for normal batch checks.
Use `--threads 1` when the memory limit is strict.

## Tiny-file batching experiment

This experiment tests multiple file paths in each Piscina task.
It does not change the production worker.

### Test conditions

- Test date: 2026-09-16.
- Platform: Linux x64.
- Node.js: v24.15.0.
- Logical CPUs: 16.
- CLI commit: `0be5692`.
- Core package: `@lint-md/core@2.5.2`.
- Piscina package: `5.2.0`.
- Worker count: 4.
- Batch sizes: 1, 2, 4, 8, and 16.
- Mode: lint only.
- Rules: default empty configuration.
- Fixture shape: one title and one ASCII paragraph.
- Filesystem cache: warm after the warmup runs.

Batch size 1 uses the current production `lint-worker`.
Larger batches use an experimental worker.
The experimental worker processes each batch in sequence.

Each measurement creates and destroys a Piscina pool.
The measured time includes pool startup and shutdown.
It also includes reads, lint work, dispatch, cloning, and result filtering.

The main matrix uses two warmup rounds.
It uses five measured rounds per batch size.
Each round rotates the batch-size execution order.

### Main matrix

The table shows mean wall time.

| Input | Batch 1 | Batch 2 | Batch 4 | Batch 8 | Batch 16 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1,000 x 4 KiB | 878.8 ms | 842.9 ms | 847.8 ms | 846.7 ms | 837.2 ms |
| 1,000 x 8 KiB | 1,417.4 ms | 1,399.8 ms | 1,422.5 ms | 1,384.6 ms | 1,404.3 ms |
| 1,000 x 64 KiB | 11,358.1 ms | 11,619.6 ms | 11,594.6 ms | 11,680.8 ms | 11,728.1 ms |
| 200 x 8 KiB | 389.0 ms | 387.5 ms | 405.9 ms | 397.0 ms | 405.9 ms |

Time changes against batch size 1:

| Input | Batch 2 | Batch 4 | Batch 8 | Batch 16 |
| --- | ---: | ---: | ---: | ---: |
| 1,000 x 4 KiB | -4.1% | -3.5% | -3.7% | -4.7% |
| 1,000 x 8 KiB | -1.2% | +0.4% | -2.3% | -0.9% |
| 1,000 x 64 KiB | +2.3% | +2.1% | +2.8% | +3.3% |
| 200 x 8 KiB | -0.4% | +4.4% | +2.1% | +4.4% |

A negative value means lower wall time.

### Fifteen-run confirmation

The 4 KiB case showed the largest initial improvement.
This case received three warmup rounds and fifteen measured rounds.

| Batch size | Tasks | Mean | Median | Standard deviation | Files per second | Time change |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 1,000 | 882.9 ms | 868.3 ms | 60.6 ms | 1,132.7 | 0.0% |
| 2 | 500 | 853.9 ms | 837.3 ms | 48.4 ms | 1,171.1 | -3.3% |
| 4 | 250 | 858.0 ms | 828.9 ms | 66.5 ms | 1,165.5 | -2.8% |
| 8 | 125 | 835.8 ms | 827.4 ms | 33.5 ms | 1,196.4 | -5.3% |
| 16 | 63 | 866.9 ms | 838.1 ms | 63.1 ms | 1,153.6 | -1.8% |

### Batching findings

- Per-file dispatch has a measurable fixed cost.
- The largest confirmed improvement is 5.3%.
- The experiment does not reach a 10% improvement.
- The 8 KiB cases remain within 2.3% of the baseline.
- Every 64 KiB batch is slower than the baseline.
- Larger batches reduce scheduling flexibility.
- Mixed file sizes can add worker stragglers.
- The measured benefit does not justify production batching.

Do not add tiny-file batching to the production path from these results.

## Limits

- The test uses one Linux host.
- The test uses synthetic Markdown content.
- Filesystem cache remains warm after the warmup runs.
- The large-file sample has high timing variance.
- The test does not measure `--fix` mode.
- The test does not represent old locked Core versions.
