# Benchmarks

Every number here is produced by the `benchmark` workflow in the repository, on a GitHub-hosted runner, against hev-socks5-tunnel, sing-box and tun2socks over the same SOCKS5 server.

## Machine

| property | value |
|---|---|
| runner image | ubuntu24 20261122.23.1 |
| cpu | AMD EPYC 9V74 80-Core Processor |
| cpu cores | 4 |
| memory | 15.6 GB |
| kernel | Linux 7.0.0-1020-azure |
| zig | 0.17.1 |
| date | 2026-11-29 |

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
| zeptun-userspace | tcp-up-1 | 24.015 Gbit/s | 93 | 3.0 | 1.7 |
| zeptun-userspace | tcp-up-10 | 27.845 Gbit/s | 137 | 10.4 | 2.7 |
| zeptun-userspace | tcp-down-1 | 14.537 Gbit/s | 100 | 3.4 | 3.1 |
| zeptun-userspace | tcp-down-10 | 28.614 Gbit/s | 188 | 6.4 | 3.2 |
| zeptun-userspace | rr | 14491 tps p50=67us p99=90us p99.9=164us  | 36 | 3.3 | 3.3 |
| zeptun-userspace | rr-8x1k | 51226 tps p50=148us p99=300us p99.9=408us  | 101 | 3.4 | 3.3 |
| zeptun-userspace | crr | 2701 tps p50=356us p99=420us p99.9=472us  | 45 | 5.2 | 5.1 |
| zeptun-userspace | udp-100k | 99961 echo pps (100.0% of 99984 sent)  | 48 | 5.8 | 5.2 |
| zeptun-userspace | udp-gso-100k | 99988 echo pps (100.0% of 99992 sent)  | 31 | 6.7 | 5.0 |
| hev | tcp-up-1 | 15.204 Gbit/s | 95 | 8.8 | 8.6 |
| hev | tcp-up-10 | 26.165 Gbit/s | 187 | 10.5 | 8.8 |
| hev | tcp-down-1 | 14.643 Gbit/s | 100 | 8.8 | 8.8 |
| hev | tcp-down-10 | 29.385 Gbit/s | 205 | 9.4 | 8.8 |
| hev | rr | 13569 tps p50=71us p99=96us p99.9=250us  | 44 | 8.8 | 8.8 |
| hev | rr-8x1k | 43367 tps p50=170us p99=400us p99.9=536us  | 138 | 8.9 | 8.8 |
| hev | crr | 2475 tps p50=392us p99=448us p99.9=508us  | 61 | 8.8 | 8.8 |
| hev | udp-100k | 99986 echo pps (100.0% of 99996 sent)  | 58 | 9.0 | 9.0 |
| hev | udp-gso-100k | 99978 echo pps (100.0% of 99992 sent)  | 56 | 9.3 | 9.2 |
| zeptun-hybrid | tcp-up-1 | 14.729 Gbit/s | 100 | 2.3 | 2.0 |
| zeptun-hybrid | tcp-up-10 | 25.846 Gbit/s | 190 | 3.8 | 2.9 |
| zeptun-hybrid | tcp-down-1 | 15.727 Gbit/s | 100 | 3.1 | 2.7 |
| zeptun-hybrid | tcp-down-10 | 28.828 Gbit/s | 225 | 3.9 | 2.9 |
| zeptun-hybrid | rr | 13142 tps p50=74us p99=96us p99.9=110us  | 44 | 2.9 | 2.8 |
| zeptun-hybrid | rr-8x1k | 42808 tps p50=178us p99=368us p99.9=480us  | 137 | 2.9 | 2.6 |
| zeptun-hybrid | crr | 2163 tps p50=452us p99=536us p99.9=704us  | 68 | 6.4 | 6.0 |
| zeptun-hybrid | udp-100k | 99973 echo pps (100.0% of 99988 sent)  | 54 | 6.7 | 6.2 |
| zeptun-hybrid | udp-gso-100k | 99978 echo pps (100.0% of 99996 sent)  | 30 | 6.7 | 6.2 |
| tun2socks | tcp-up-1 | 6.942 Gbit/s | 182 | 17.2 | 17.1 |
| tun2socks | tcp-up-10 | 10.178 Gbit/s | 269 | 35.4 | 34.6 |
| tun2socks | tcp-down-1 | 3.878 Gbit/s | 168 | 37.2 | 20.9 |
| tun2socks | tcp-down-10 | 8.234 Gbit/s | 269 | 139.5 | 139.5 |
| tun2socks | rr | 8571 tps p50=114us p99=148us p99.9=188us  | 71 | 139.7 | 139.7 |
| tun2socks | rr-8x1k | 29566 tps p50=256us p99=544us p99.9=872us  | 165 | 148.9 | 21.8 |
| tun2socks | crr | 1644 tps p50=592us p99=704us p99.9=1984us  | 95 | 38.9 | 38.9 |
| tun2socks | udp-100k | 68846 echo pps (68.9% of 99980 sent)  | 218 | 38.9 | 35.6 |
| tun2socks | udp-gso-100k | 70695 echo pps (70.7% of 99988 sent)  | 228 | 36.6 | 35.5 |

zeptun: startup 3 ms, idle 1192 KB, 5 wakeups in 20 s | tcp 1000: 3096 KB (conns: 1000/1000 established, 0 failed, 2524 conn/s) | udp 1000: 2716 KB (udp flows: 1000/1000 answered, 11121 flows/s)
hev: startup 3 ms, idle 538 KB, 2 wakeups in 20 s | tcp 1000: 9281 KB (conns: 1000/1000 established, 0 failed, 2620 conn/s) | udp 1000: 9125 KB (udp flows: 1000/1000 answered, 10395 flows/s)
singbox-system: startup 40 ms, idle 54280 KB, 6 wakeups in 20 s | tcp 1000: 70019 KB (conns: 1000/1000 established, 0 failed, 1768 conn/s) | udp 1000: 66235 KB (udp flows: 0/1000 answered, 0 flows/s)
singbox-gvisor: startup 41 ms, idle 55452 KB, 126 wakeups in 20 s | tcp 1000: 91211 KB (conns: 1000/1000 established, 0 failed, 1651 conn/s) | udp 1000: 89963 KB (udp flows: 0/1000 answered, 0 flows/s)
tun2socks: startup 5 ms, idle 11124 KB, 247 wakeups in 20 s | tcp 1000: 58732 KB (conns: 1000/1000 established, 0 failed, 1549 conn/s) | udp 1000: 114856 KB (udp flows: 1000/1000 answered, 4622 flows/s)

## Reproducing

```sh
gh workflow run benchmark.yml --repo Noisemux/zeptun -f duration=8 -f repeat=2
```
