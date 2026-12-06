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
| date | 2026-12-06 |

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
| zeptun-userspace | tcp-up-1 | 28.019 Gbit/s | 75 | 3.2 | 1.7 |
| zeptun-userspace | tcp-up-10 | 33.614 Gbit/s | 140 | 10.3 | 2.7 |
| zeptun-userspace | tcp-down-1 | 19.144 Gbit/s | 100 | 2.9 | 2.8 |
| zeptun-userspace | tcp-down-10 | 32.457 Gbit/s | 187 | 6.4 | 2.8 |
| zeptun-userspace | rr | 15082 tps p50=65us p99=82us p99.9=280us  | 34 | 2.9 | 2.8 |
| zeptun-userspace | rr-8x1k | 54778 tps p50=136us p99=304us p99.9=476us  | 84 | 2.9 | 2.8 |
| zeptun-userspace | crr | 3447 tps p50=276us p99=444us p99.9=768us  | 40 | 3.8 | 3.7 |
| zeptun-userspace | udp-100k | 99978 echo pps (100.0% of 99992 sent)  | 40 | 4.4 | 3.8 |
| zeptun-userspace | udp-gso-100k | 99974 echo pps (100.0% of 99988 sent)  | 25 | 4.6 | 3.7 |
| hev | tcp-up-1 | 19.262 Gbit/s | 96 | 8.8 | 8.6 |
| hev | tcp-up-10 | 32.909 Gbit/s | 179 | 10.6 | 8.8 |
| hev | tcp-down-1 | 21.739 Gbit/s | 99 | 8.9 | 8.8 |
| hev | tcp-down-10 | 39.019 Gbit/s | 204 | 9.5 | 8.8 |
| hev | rr | 14627 tps p50=67us p99=83us p99.9=308us  | 40 | 8.9 | 8.8 |
| hev | rr-8x1k | 51880 tps p50=144us p99=344us p99.9=468us  | 124 | 8.9 | 8.8 |
| hev | crr | 3042 tps p50=316us p99=468us p99.9=728us  | 58 | 8.9 | 8.8 |
| hev | udp-100k | 99984 echo pps (100.0% of 99992 sent)  | 49 | 9.1 | 9.1 |
| hev | udp-gso-100k | 99963 echo pps (100.0% of 99984 sent)  | 47 | 9.3 | 9.3 |
| zeptun-hybrid | tcp-up-1 | 18.267 Gbit/s | 100 | 2.3 | 2.0 |
| zeptun-hybrid | tcp-up-10 | 30.729 Gbit/s | 180 | 3.8 | 2.9 |
| zeptun-hybrid | tcp-down-1 | 18.495 Gbit/s | 100 | 3.1 | 2.7 |
| zeptun-hybrid | tcp-down-10 | 35.086 Gbit/s | 225 | 3.9 | 3.0 |
| zeptun-hybrid | rr | 13610 tps p50=72us p99=88us p99.9=268us  | 42 | 3.0 | 2.7 |
| zeptun-hybrid | rr-8x1k | 50859 tps p50=142us p99=352us p99.9=500us  | 139 | 2.7 | 2.4 |
| zeptun-hybrid | crr | 2655 tps p50=364us p99=512us p99.9=736us  | 67 | 6.8 | 6.6 |
| zeptun-hybrid | udp-100k | 99986 echo pps (100.0% of 100000 sent)  | 46 | 7.4 | 6.8 |
| zeptun-hybrid | udp-gso-100k | 99962 echo pps (100.0% of 99988 sent)  | 25 | 7.2 | 6.8 |
| tun2socks | tcp-up-1 | 9.050 Gbit/s | 168 | 17.5 | 17.3 |
| tun2socks | tcp-up-10 | 12.793 Gbit/s | 260 | 37.2 | 36.8 |
| tun2socks | tcp-down-1 | 5.568 Gbit/s | 154 | 42.6 | 24.6 |
| tun2socks | tcp-down-10 | 10.419 Gbit/s | 256 | 147.1 | 147.1 |
| tun2socks | rr | 10911 tps p50=89us p99=110us p99.9=200us  | 62 | 149.7 | 149.7 |
| tun2socks | rr-8x1k | 36966 tps p50=200us p99=504us p99.9=1072us  | 139 | 149.8 | 22.4 |
| tun2socks | crr | 1977 tps p50=488us p99=656us p99.9=1952us  | 87 | 40.6 | 40.6 |
| tun2socks | udp-100k | 84006 echo pps (84.0% of 99996 sent)  | 192 | 35.4 | 34.2 |
| tun2socks | udp-gso-100k | 88029 echo pps (88.0% of 99988 sent)  | 199 | 34.1 | 31.8 |

zeptun: startup 2 ms, idle 1192 KB, 5 wakeups in 20 s | tcp 1000: 3088 KB (conns: 1000/1000 established, 0 failed, 2952 conn/s) | udp 1000: 2704 KB (udp flows: 1000/1000 answered, 12820 flows/s)
hev: startup 3 ms, idle 502 KB, 2 wakeups in 20 s | tcp 1000: 9125 KB (conns: 1000/1000 established, 0 failed, 3250 conn/s) | udp 1000: 8997 KB (udp flows: 1000/1000 answered, 11929 flows/s)
singbox-system: startup 39 ms, idle 53824 KB, 6 wakeups in 20 s | tcp 1000: 69959 KB (conns: 1000/1000 established, 0 failed, 2215 conn/s) | udp 1000: 70267 KB (udp flows: 0/1000 answered, 0 flows/s)
singbox-gvisor: startup 39 ms, idle 55924 KB, 127 wakeups in 20 s | tcp 1000: 91531 KB (conns: 1000/1000 established, 0 failed, 2059 conn/s) | udp 1000: 96015 KB (udp flows: 0/1000 answered, 0 flows/s)
tun2socks: startup 4 ms, idle 11036 KB, 285 wakeups in 20 s | tcp 1000: 58368 KB (conns: 1000/1000 established, 0 failed, 1913 conn/s) | udp 1000: 116268 KB (udp flows: 1000/1000 answered, 5349 flows/s)

## Reproducing

```sh
gh workflow run benchmark.yml --repo Noisemux/zeptun -f duration=8 -f repeat=2
```
