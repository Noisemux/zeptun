# Benchmarks

Every number here is produced by the `benchmark` workflow in the repository, on a GitHub-hosted runner, against hev-socks5-tunnel, sing-box and tun2socks over the same SOCKS5 server.

## Machine

| property | value |
|---|---|
| runner image | ubuntu24 20261129.29.1 |
| cpu | AMD EPYC 9V45 96-Core Processor |
| cpu cores | 4 |
| memory | 15.6 GB |
| kernel | Linux 7.0.0-1020-azure |
| zig | 0.17.1 |
| date | 2026-12-13 |

## Method

Two network namespaces joined by a veth pair. Traffic enters the tunnel device (MTU 8500), leaves through the same SOCKS5 server (hev-socks5-server) for every engine, and reaches the servers in the second namespace. Engines are interleaved: each round starts every engine once and runs every scenario against it, so background noise spreads evenly. CPU comes from `/proc/<pid>/stat` and memory from `VmRSS`, summed over all processes of an engine.

Duration 8 s per scenario, 2 rounds, 4 queues. Memory is read twice: the highest sample while the scenario runs, and again after 5 s of idle, which shows whether an engine gives the memory back.

## Throughput

![throughput](res/throughput.svg)

## CPU

![cpu](res/cpu.svg)

## Request and response

![transactions](res/transactions.svg)

![latency](res/latency.svg)

## UDP

![udp](res/udp.svg)

## Memory

Memory is read twice per scenario: the highest sample while the load runs, and
again after a few seconds of idle. The second reading is what shows whether an
engine hands the memory back or keeps it for the life of the process.

![memory](res/memory.svg)

## Scenarios

| Scenario | What it measures |
|---|---|
| `tcp-up-1`, `tcp-up-10` | bulk upload over one and ten streams |
| `tcp-down-1`, `tcp-down-10` | the same downstream |
| `rr` | request and response on a held connection, one at a time |
| `rr-8x1k` | eight connections exchanging 1 KB messages |
| `crr` | connect, exchange, close, repeatedly |
| `udp-100k` | 100k datagrams per second, echoed |
| `udp-gso-100k` | the same with segmentation offload on the client |

## Raw results

| engine | scenario | median | cpu % | max rss MB | rss after idle MB |
|---|---|---:|---:|---:|---:|
| zeptun-userspace | tcp-up-1 | 29.173 Gbit/s | 74 | 3.2 | 1.7 |
| zeptun-userspace | tcp-up-10 | 35.635 Gbit/s | 136 | 10.6 | 2.7 |
| zeptun-userspace | tcp-down-1 | 20.353 Gbit/s | 100 | 2.9 | 2.8 |
| zeptun-userspace | tcp-down-10 | 34.658 Gbit/s | 190 | 6.7 | 3.3 |
| zeptun-userspace | rr | 15705 tps p50=62us p99=78us p99.9=104us  | 34 | 3.4 | 3.4 |
| zeptun-userspace | rr-8x1k | 57722 tps p50=130us p99=292us p99.9=688us  | 84 | 3.5 | 3.3 |
| zeptun-userspace | crr | 3647 tps p50=260us p99=312us p99.9=560us  | 40 | 4.3 | 4.2 |
| zeptun-userspace | udp-100k | 99967 echo pps (100.0% of 99988 sent)  | 39 | 4.9 | 4.2 |
| zeptun-userspace | udp-gso-100k | 99974 echo pps (100.0% of 99984 sent)  | 24 | 5.2 | 4.1 |
| hev | tcp-up-1 | 20.451 Gbit/s | 96 | 8.8 | 8.6 |
| hev | tcp-up-10 | 32.428 Gbit/s | 177 | 10.6 | 8.8 |
| hev | tcp-down-1 | 21.606 Gbit/s | 100 | 8.9 | 8.8 |
| hev | tcp-down-10 | 36.620 Gbit/s | 207 | 9.5 | 8.8 |
| hev | rr | 14708 tps p50=66us p99=83us p99.9=448us  | 40 | 8.8 | 8.8 |
| hev | rr-8x1k | 53781 tps p50=136us p99=340us p99.9=492us  | 127 | 8.9 | 8.8 |
| hev | crr | 3131 tps p50=308us p99=364us p99.9=560us  | 58 | 8.9 | 8.8 |
| hev | udp-100k | 99988 echo pps (100.0% of 100000 sent)  | 47 | 9.1 | 9.1 |
| hev | udp-gso-100k | 99978 echo pps (100.0% of 99992 sent)  | 44 | 9.3 | 9.3 |
| zeptun-hybrid | tcp-up-1 | 18.815 Gbit/s | 100 | 2.2 | 2.0 |
| zeptun-hybrid | tcp-up-10 | 31.365 Gbit/s | 178 | 3.8 | 2.9 |
| zeptun-hybrid | tcp-down-1 | 19.276 Gbit/s | 100 | 3.1 | 2.7 |
| zeptun-hybrid | tcp-down-10 | 34.877 Gbit/s | 221 | 3.9 | 2.9 |
| zeptun-hybrid | rr | 14278 tps p50=68us p99=84us p99.9=93us  | 42 | 2.9 | 2.9 |
| zeptun-hybrid | rr-8x1k | 50978 tps p50=148us p99=320us p99.9=512us  | 135 | 2.9 | 2.6 |
| zeptun-hybrid | crr | 2823 tps p50=344us p99=412us p99.9=460us  | 69 | 7.2 | 7.0 |
| zeptun-hybrid | udp-100k | 99975 echo pps (100.0% of 99988 sent)  | 44 | 7.6 | 7.2 |
| zeptun-hybrid | udp-gso-100k | 99972 echo pps (100.0% of 99988 sent)  | 24 | 7.6 | 7.2 |
| tun2socks | tcp-up-1 | 9.078 Gbit/s | 166 | 17.7 | 17.5 |
| tun2socks | tcp-up-10 | 12.912 Gbit/s | 263 | 37.6 | 37.5 |
| tun2socks | tcp-down-1 | 5.641 Gbit/s | 153 | 42.3 | 27.3 |
| tun2socks | tcp-down-10 | 10.215 Gbit/s | 255 | 144.3 | 144.3 |
| tun2socks | rr | 11479 tps p50=84us p99=138us p99.9=156us  | 62 | 144.4 | 144.4 |
| tun2socks | rr-8x1k | 38490 tps p50=192us p99=480us p99.9=1056us  | 139 | 148.7 | 21.7 |
| tun2socks | crr | 2073 tps p50=460us p99=800us p99.9=2304us  | 86 | 34.2 | 33.6 |
| tun2socks | udp-100k | 86487 echo pps (86.5% of 99976 sent)  | 191 | 38.3 | 37.7 |
| tun2socks | udp-gso-100k | 89215 echo pps (89.2% of 99992 sent)  | 196 | 38.8 | 36.2 |

zeptun: startup 3 ms, idle 1192 KB, 5 wakeups in 20 s | tcp 1000: 3104 KB (conns: 1000/1000 established, 0 failed, 3156 conn/s) | udp 1000: 2732 KB (udp flows: 1000/1000 answered, 7890 flows/s)
hev: startup 3 ms, idle 538 KB, 2 wakeups in 20 s | tcp 1000: 9125 KB (conns: 1000/1000 established, 0 failed, 3446 conn/s) | udp 1000: 8997 KB (udp flows: 1000/1000 answered, 11776 flows/s)
singbox-system: startup 32 ms, idle 54368 KB, 6 wakeups in 20 s | tcp 1000: 69971 KB (conns: 1000/1000 established, 0 failed, 2312 conn/s) | udp 1000: 66595 KB (udp flows: 0/1000 answered, 0 flows/s)
singbox-gvisor: startup 39 ms, idle 55388 KB, 122 wakeups in 20 s | tcp 1000: 90391 KB (conns: 1000/1000 established, 0 failed, 2213 conn/s) | udp 1000: 100963 KB (udp flows: 0/1000 answered, 0 flows/s)
tun2socks: startup 4 ms, idle 11040 KB, 287 wakeups in 20 s | tcp 1000: 59016 KB (conns: 1000/1000 established, 0 failed, 2026 conn/s) | udp 1000: 114304 KB (udp flows: 1000/1000 answered, 7020 flows/s)

## Reproducing

```sh
gh workflow run benchmark.yml --repo Noisemux/zeptun -f duration=8 -f repeat=2
```
