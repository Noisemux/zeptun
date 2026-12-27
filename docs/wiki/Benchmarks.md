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
| date | 2026-12-27 |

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
| zeptun-userspace | tcp-up-1 | 28.682 Gbit/s | 74 | 3.2 | 1.7 |
| zeptun-userspace | tcp-up-10 | 33.756 Gbit/s | 137 | 9.1 | 2.7 |
| zeptun-userspace | tcp-down-1 | 19.090 Gbit/s | 100 | 2.9 | 2.7 |
| zeptun-userspace | tcp-down-10 | 33.705 Gbit/s | 189 | 6.3 | 2.8 |
| zeptun-userspace | rr | 14748 tps p50=66us p99=87us p99.9=384us  | 34 | 2.9 | 2.8 |
| zeptun-userspace | rr-8x1k | 69318 tps p50=105us p99=242us p99.9=348us  | 99 | 3.0 | 2.9 |
| zeptun-userspace | crr | 3371 tps p50=284us p99=360us p99.9=640us  | 42 | 4.8 | 4.4 |
| zeptun-userspace | udp-100k | 99965 echo pps (100.0% of 99988 sent)  | 41 | 5.2 | 4.5 |
| zeptun-userspace | udp-gso-100k | 99971 echo pps (100.0% of 99988 sent)  | 26 | 5.3 | 4.4 |
| hev | tcp-up-1 | 18.443 Gbit/s | 96 | 8.8 | 8.6 |
| hev | tcp-up-10 | 30.159 Gbit/s | 168 | 10.8 | 8.8 |
| hev | tcp-down-1 | 20.701 Gbit/s | 100 | 8.9 | 8.8 |
| hev | tcp-down-10 | 36.653 Gbit/s | 209 | 9.5 | 8.8 |
| hev | rr | 14193 tps p50=69us p99=88us p99.9=112us  | 40 | 8.8 | 8.8 |
| hev | rr-8x1k | 48892 tps p50=146us p99=396us p99.9=528us  | 125 | 8.9 | 8.8 |
| hev | crr | 2993 tps p50=320us p99=448us p99.9=904us  | 58 | 8.9 | 8.8 |
| hev | udp-100k | 99990 echo pps (100.0% of 100000 sent)  | 50 | 9.1 | 9.1 |
| hev | udp-gso-100k | 99972 echo pps (100.0% of 99988 sent)  | 47 | 9.4 | 9.3 |
| zeptun-hybrid | tcp-up-1 | 21.278 Gbit/s | 100 | 2.3 | 2.0 |
| zeptun-hybrid | tcp-up-10 | 29.603 Gbit/s | 178 | 3.8 | 2.9 |
| zeptun-hybrid | tcp-down-1 | 18.011 Gbit/s | 100 | 3.1 | 2.6 |
| zeptun-hybrid | tcp-down-10 | 32.460 Gbit/s | 222 | 3.9 | 2.9 |
| zeptun-hybrid | rr | 13264 tps p50=73us p99=98us p99.9=464us  | 42 | 2.9 | 2.9 |
| zeptun-hybrid | rr-8x1k | 50712 tps p50=146us p99=332us p99.9=452us  | 140 | 2.9 | 2.5 |
| zeptun-hybrid | crr | 2682 tps p50=364us p99=444us p99.9=656us  | 68 | 6.9 | 6.8 |
| zeptun-hybrid | udp-100k | 99986 echo pps (100.0% of 99996 sent)  | 47 | 7.5 | 6.9 |
| zeptun-hybrid | udp-gso-100k | 99989 echo pps (100.0% of 99992 sent)  | 26 | 7.4 | 7.1 |
| tun2socks | tcp-up-1 | 8.975 Gbit/s | 168 | 17.3 | 17.1 |
| tun2socks | tcp-up-10 | 12.496 Gbit/s | 261 | 37.2 | 37.2 |
| tun2socks | tcp-down-1 | 5.590 Gbit/s | 153 | 46.4 | 25.4 |
| tun2socks | tcp-down-10 | 10.193 Gbit/s | 258 | 143.8 | 143.8 |
| tun2socks | rr | 10751 tps p50=90us p99=128us p99.9=166us  | 62 | 143.8 | 143.8 |
| tun2socks | rr-8x1k | 36517 tps p50=204us p99=480us p99.9=1072us  | 141 | 151.5 | 22.0 |
| tun2socks | crr | 2013 tps p50=480us p99=616us p99.9=1968us  | 88 | 37.7 | 37.7 |
| tun2socks | udp-100k | 88800 echo pps (88.8% of 99984 sent)  | 193 | 34.1 | 32.9 |
| tun2socks | udp-gso-100k | 91773 echo pps (91.8% of 99984 sent)  | 198 | 33.0 | 32.2 |

zeptun: startup 2 ms, idle 1192 KB, 5 wakeups in 20 s | tcp 1000: 3112 KB (conns: 1000/1000 established, 0 failed, 3012 conn/s) | udp 1000: 2732 KB (udp flows: 1000/1000 answered, 13103 flows/s)
hev: startup 3 ms, idle 546 KB, 2 wakeups in 20 s | tcp 1000: 9129 KB (conns: 1000/1000 established, 0 failed, 3359 conn/s) | udp 1000: 9001 KB (udp flows: 1000/1000 answered, 12509 flows/s)
singbox-system: startup 32 ms, idle 54764 KB, 6 wakeups in 20 s | tcp 1000: 71439 KB (conns: 1000/1000 established, 0 failed, 2276 conn/s) | udp 1000: 67815 KB (udp flows: 0/1000 answered, 0 flows/s)
singbox-gvisor: startup 39 ms, idle 55224 KB, 127 wakeups in 20 s | tcp 1000: 91107 KB (conns: 1000/1000 established, 0 failed, 2217 conn/s) | udp 1000: 105811 KB (udp flows: 0/1000 answered, 0 flows/s)
tun2socks: startup 4 ms, idle 10844 KB, 242 wakeups in 20 s | tcp 1000: 58632 KB (conns: 1000/1000 established, 0 failed, 1962 conn/s) | udp 1000: 113880 KB (udp flows: 1000/1000 answered, 6517 flows/s)

## Reproducing

```sh
gh workflow run benchmark.yml --repo Noisemux/zeptun -f duration=8 -f repeat=2
```
