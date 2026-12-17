# CLI 2.0.0、2.1.1 与 3.0.0 性能对比

测试日期：2026-12-17。

本页比较三个已发布的 CLI 包。
测试固定各版本对应的 Core 和 Parser。
CLI 参数与 Core 规则都可能影响结果。
[前一次 2.0.0 与 2.4.0 测试](CLI-2.0.0-vs-2.4.0-Performance)使用相同 Core，因此不能直接合并两次数据。

## 依赖与环境

| CLI | Core | Parser | 完整安装目录 |
| --- | --- | --- | ---: |
| 2.0.0 | 2.0.0 | 0.0.14 | 127.0 MiB |
| 2.1.1 | 2.1.1 | 0.0.14 | 24.0 MiB |
| 3.0.0 | 2.7.0 | 0.6.0 | 13.3 MiB |

- 系统：WSL2，Linux 6.18.58.1，ext4。
- 处理器：AMD Ryzen 7 8745HS，16 个逻辑处理器。
- 内存：29 GiB RAM，8 GiB swap。
- 运行环境：Node.js 22.24.0，Python 3.12.3。
- 安装环境：Node.js 22.24.0，npm 11.19.1。
- 每版单独安装。顶层依赖固定 CLI、Core 和 Parser 的版本。
- `package-lock.json` 保存这次安装解析出的传递依赖。

## 测试方法

- 每个条件预热一次。正式运行五次。
- 正式运行顺序按固定随机种子打乱。
- 每次计时都启动新的 Node.js 进程。
- Python `perf_counter_ns` 测量端到端耗时。
- GNU `/usr/bin/time` 记录进程最大 RSS。Piscina 使用同一进程内的线程。
- 表中耗时为五次的中位数。RSS 为五次中的最高值。
- 默认并发表示不传 `--threads`。
- 测试不清除文件系统缓存。
- 修复前重建输入。修复后检查全部 100 个文件。
- 180 次正式运行的退出码均为 0。

## 输入文件

- 小文件：`# 标题` 和一段中文正文，每个文件 79 字节。
- 100 文件与 1000 文件场景使用相同小文件。
- 大文件：重复中文段落，长度为 1,048,543 字节。
- 修复输入：`正文English内容。`，每个文件 23 字节。
- 修复结果：`正文 English 内容。`。
- 测试文件放在 WSL 的 `/tmp` 文件系统中。

## 默认并发

每个单元格显示耗时中位数和最大 RSS。

| 场景 | 2.0.0 | 2.1.1 | 3.0.0 |
| --- | ---: | ---: | ---: |
| `--version` | 80.9 ms / 69.4 MiB | 76.3 ms / 64.2 MiB | 65.5 ms / 61.0 MiB |
| 一个 79 字节文件 | 162.3 ms / 93.5 MiB | 261.8 ms / 329.7 MiB | 130.6 ms / 79.8 MiB |
| 100 个文件 | 221.8 ms / 113.5 MiB | 290.0 ms / 347.9 MiB | 182.1 ms / 141.4 MiB |
| 1000 个文件 | 486.5 ms / 121.3 MiB | 480.3 ms / 392.5 MiB | 426.7 ms / 163.0 MiB |
| 一个约 1 MiB 文件 | 1434.5 ms / 295.4 MiB | 1504.7 ms / 402.7 MiB | 753.3 ms / 257.1 MiB |
| 100 个文件 `--fix` | 234.3 ms / 112.6 MiB | 304.2 ms / 335.3 MiB | 393.3 ms / 147.6 MiB |

## 100 文件检查的线程对比

每个单元格显示耗时中位数和最大 RSS。

| CLI | 默认 | 1 线程 | 4 线程 |
| --- | ---: | ---: | ---: |
| 2.0.0 | 221.8 ms / 113.5 MiB | 224.0 ms / 113.6 MiB | 248.2 ms / 186.4 MiB |
| 2.1.1 | 290.0 ms / 347.9 MiB | 202.6 ms / 96.1 MiB | 192.8 ms / 164.4 MiB |
| 3.0.0 | 182.1 ms / 141.4 MiB | 212.5 ms / 87.4 MiB | 171.4 ms / 141.3 MiB |

## 1000 文件检查的线程对比

每个单元格显示耗时中位数和最大 RSS。

| CLI | 默认 | 1 线程 | 4 线程 |
| --- | ---: | ---: | ---: |
| 2.0.0 | 486.5 ms / 121.3 MiB | 469.5 ms / 121.9 MiB | 401.1 ms / 227.3 MiB |
| 2.1.1 | 480.3 ms / 392.5 MiB | 588.0 ms / 111.2 MiB | 370.1 ms / 181.6 MiB |
| 3.0.0 | 426.7 ms / 163.0 MiB | 791.2 ms / 95.0 MiB | 391.8 ms / 162.1 MiB |

## 100 文件修复的线程对比

每个单元格显示耗时中位数和最大 RSS。

| CLI | 默认 | 1 线程 | 4 线程 |
| --- | ---: | ---: | ---: |
| 2.0.0 | 234.3 ms / 112.6 MiB | 232.5 ms / 112.6 MiB | 251.1 ms / 182.9 MiB |
| 2.1.1 | 304.2 ms / 335.3 MiB | 216.5 ms / 95.0 MiB | 194.1 ms / 160.1 MiB |
| 3.0.0 | 393.3 ms / 147.6 MiB | 787.9 ms / 87.5 MiB | 394.4 ms / 147.8 MiB |

## 结果

- 3.0.0 默认检查 1000 文件比 2.1.1 快 11.2%。
- 3.0.0 在该场景的最大 RSS 比 2.1.1 低 58.5%。
- 同设 4 线程时，3.0.0 检查 1000 文件比 2.1.1 慢 5.9%。
- 默认并发设置不同，因此默认结果不能单独说明规则引擎速度。
- 3.0.0 检查大文件比 2.1.1 快 49.9%。
- 3.0.0 默认修复 100 文件比 2.1.1 慢 29.3%。
- 额外十轮修复测试得到 2.1.1 的 297.3 ms 中位数。
- 同组测试得到 3.0.0 的 401.1 ms 中位数。
- 修复测试确认了性能回退。下面的隔离测试定位了主要原因。

## 修复耗时定位

3.0.0 的 `safeWriteFile` 对每个变更文件调用一次 `fsync`。
2.1.1 使用 Node.js `writeFile`，没有显式调用 `fsync`。
本测试的 100 个文件全部发生变更。
`strace` 记录到 3.0.0 在一次测试中调用了 100 次 `fsync`。

在同一台机器上，固定 4 线程并各运行八次，结果如下：

| 实现 | 耗时中位数 |
| --- | ---: |
| 2.1.1 原始实现 | 205.2 ms |
| 3.0.0 原始实现 | 393.8 ms |
| 3.0.0 仅跳过 `fsync` | 222.0 ms |

跳过 `fsync` 后，3.0.0 的耗时减少约 172 ms。
该差值说明同步写入是这组输入的主要额外开销。
剩余约 17 ms 的差值还涉及其他实现差异，不能归因于 `fsync`。
此改动只用于隔离测试。正式 CLI 仍执行 `fsync`。
`fsync` 使 CLI 在报告修复完成前等待文件数据和长度同步到存储设备。
本页保留原始基准数据。隔离测试没有修改上方表格。

## 解释范围

- 这是一台 WSL2 机器上的测量。其他机器和文档可能给出不同结果。
- 新进程启动不等于清除系统文件缓存后的启动。
- 三版使用不同 Core。规则行为变化会影响耗时。
- Core 和 Parser 按各版 CLI 发布时可用的版本固定。
- 其他传递依赖使用 2026-12-17 的 npm 解析结果。
- 锁文件不能代替各版发布当日的原始锁文件。
- 2.0.0 的运行依赖包含旧版 lint 工具。它增加完整安装目录大小。

## 原始数据与复现

- [全部 36 个条件的汇总](https://raw.githubusercontent.com/wiki/lint-md/cli/assets/cli-versions-2026-12-17/summary.csv)。
- [180 次正式运行的原始数据](https://raw.githubusercontent.com/wiki/lint-md/cli/assets/cli-versions-2026-12-17/raw.csv)。
- [20 次额外修复运行](https://raw.githubusercontent.com/wiki/lint-md/cli/assets/cli-versions-2026-12-17/fix-confirmation.csv)。
- [环境信息](https://raw.githubusercontent.com/wiki/lint-md/cli/assets/cli-versions-2026-12-17/environment.json)。
- [脚本、输入文件、依赖锁文件与完整依赖树](https://raw.githubusercontent.com/wiki/lint-md/cli/assets/cli-versions-2026-12-17/benchmark-artifacts.tar.gz)。

归档 SHA-256：`e1252470a3382eccbb14d072fdc29660d278f2a6f895b191a534293e8a018b22`。

在 Node.js 22 和 GNU `time` 可用的 Linux 环境中运行：

```bash
curl -L -o benchmark-artifacts.tar.gz https://raw.githubusercontent.com/wiki/lint-md/cli/assets/cli-versions-2026-12-17/benchmark-artifacts.tar.gz
mkdir lint-md-benchmark
tar -xzf benchmark-artifacts.tar.gz -C lint-md-benchmark
cd lint-md-benchmark
for version in 2.0.0 2.1.1 3.0.0; do
  (cd "$version" && npm ci --no-audit --no-fund)
done
python3 run_benchmark.py --root "$PWD" --node "$(command -v node)" --runs 5
```
