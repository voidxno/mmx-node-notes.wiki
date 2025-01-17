_**UPDATE (02jan2025):**_ _A new logic for VDF create (TimeLord) was introduced with mainnet-rc (release candidate). VDF stream count was reduced from 3x/2x to 1x. I.e., <ins>**only 1x CPU core needed for TimeLord logic going forward**</ins>. Article will be tuned to reflect this when time._

---

Current state and predictions of TimeLord speeds. Fun reading the future, and [failing](https://discord.com/channels/852982773963161650/1026219599311675493/1307377841070932009) spectacularly.

If needed, read [Optimizations for TimeLord](https://github.com/voidxno/mmx-node-notes/wiki/Optimizations-for-TimeLord) for technical background and elements of timelord logic.

Running a timelord is optional (default is disabled). Not needed to run a fully functional node. Blockchain, as a whole, need at least one active timelord to move forward. A few more, spread around, is preferred for redundancy and security. Do not need to be fastest.

## TLDR;

Fastest timelord predictions (as of **Dec2024**):

- Contenders: Intel/AMD CPUs with SHA extensions
- Observed: ~**69.7** MH/s (continuous)
- Observed: ~**70.0** MH/s (peak)
- Future: ~**70-75** MH/s (2025)
- Extremes: Nvidia GT 1030 can handle a theoretical 83 MH/s timelord

_NOTE: These are guestimates. [Calculate yourself](https://voidxno.github.io/mmx-node-notes/vdf_verify_calc) and evaluate your nodes hardware to [verify VDF](#perspective-verify-vdf) within 5sec._

## Contenders

Current contenders for fastest timelord are Intel/AMD CPUs with SHA extensions. Why not GPU/FPGA/ASIC, [read here](https://github.com/voidxno/mmx-node-notes/wiki/Optimizations-for-TimeLord#why-not-gpufpgaasic). Always a possibility of something hidden out there, not observed yet.

Two elements decide speed of timelord:
- CPU core efficiency (MH/s per 0.1 GHz)
- CPU core clock speed (running GHz)

Leaves us with newest Intel/AMD CPUs that can clock 3x ([or 2x](https://github.com/voidxno/mmx-node-notes/wiki/Optimizations-for-TimeLord#logic)) cores the highest:
- Intel Ultra 200S series (15th-gen, Arrow Lake)
- AMD Ryzen 7000/9000 series (Zen 4/5)

_NOTE: [eBACS](https://bench.cr.yp.to) have [SHA256 efficiency benchmarks](https://bench.cr.yp.to/impl-hashblocks/sha256.html) for different CPU architectures with SHA extensions (dolbeau/amd64-sha)._

## Today (Dec2024)

To illustrate, ignoring overclocking, using max single-core boost from specifications.

Intel (E-core):
| | MH/s/0.1GHz | Max boost | TimeLord | Release |
| :--- | :--- | :--- | :--- | :--- |
| 12900KS (E-core) | ~**0.975** | 4.0 GHz | **39.0** MH/s | Nov2021 |
| 13900KS (E-core) | ~**0.975** | 4.3 GHz | **41.9** MH/s | Sep2022 |
| 14900KS (E-core) | ~**0.975** | 4.5 GHz | **43.9** MH/s | Oct2023 |
| 285K (E-core) | ~**1.320** | 4.6 GHz | **60.7** MH/s | Oct2024 |

Intel (P-core):
| | MH/s/0.1GHz | Max boost | TimeLord | Release |
| :--- | :--- | :--- | :--- | :--- |
| 12900KS (P-core) | ~**0.705** | 5.5 GHz | **38.8** MH/s | Nov2021 |
| 13900KS (P-core) | ~**0.705** | 6.0 GHz | **42.3** MH/s | Sep2022 |
| 14900KS (P-core) | ~**0.705** | 6.2 GHz | **43.7** MH/s | Oct2023 |
| 285K (P-core) | ~**0.905** | 5.7 GHz | **51.5** MH/s | Oct2024 |

AMD (Zen4, Zen5):
| | MH/s/0.1GHz | Max boost | TimeLord | Release |
| :--- | :--- | :--- | :--- | :--- |
| 5950X (Zen4-core) | ~**0.755** | 4.9 GHz | **37.0** MH/s | Nov2020 |
| 7950X (Zen4-core) | ~**0.755** | 5.7 GHz | **43.0** MH/s | Sep2022 |
| 9950X (Zen5-core) | ~**0.715** | 5.7 GHz | **40.8** MH/s | Aug2024 |

In reality, will need to clock 3x ([or 2x](https://github.com/voidxno/mmx-node-notes/wiki/Optimizations-for-TimeLord#logic)) cores as high as possible (GHz). Keep it there, stable, cool it, 100% load, 24/7.

A lot is up to cooling commitment, together with luck of draw on CPU silicon quality. With segmentation and binning done directly by Intel/AMD these days (product SKUs). Top-end SKUs, like Intel KS editions, do not give much headroom. Except if exotic cooling, like LN2 (liquid nitrogen).

Observed: ~**69.7** MH/s (continuous)

## Future (2025)

Next interesting CPU architecture and node developments:
- Intel: Nova Lake (_tbd_, Desktop)
- AMD: Zen 6 (_tbd_, Desktop)

Both Intel and AMD are cagey about real information on future CPU generations, up-to and including release.

Most relevant for timelord:
- CPU core efficiency (MH/s per 0.1 GHz)
- CPU core clock speed (running GHz)

Previous changes in CPU architecture have shown that efficiency for SHA extensions usually change for the better (SHA256 calculations per 0.1 GHz). Intel's 285K E-core (1.320) efficiency increase compared to 14900KS E-core (0.975) was a [surprise](https://discord.com/channels/852982773963161650/1026219599311675493/1307377841070932009). Existing E-core efficiency (0.975) vs P-cores (0.705) was already best in class.

Increase is not a given though. Measurements of Zen5-core (0.715) SHA extensions efficiency are lower than Zen4-core (0.755). Probably an architectural decision.

Digital circuits have physical limits with trade-offs between CPU cycles needed and max clock frequency. There is a reason why P-cores have higher boost clock (5.7 GHz) than E-cores (4.6 GHz). But at the same time SHA extensions efficiency are lower for P-cores (0.905) vs E-cores (1.320).

New desktop CPU architectures are not planned for release by Intel or AMD in 2025. Might get refreshes with somewhat higher clocks, but standstill on IPC and SHA extensions efficiency.

Even when we get new desktop CPU architectures in future (Nova Lake, Zen 6). Efficiency will be a question of physical limits depending on architecture and node. After that, what CPU clock speed is possible.

With a starting point of ~60 MH/s for Intel 285K (E-core, 4.6 GHz). Possible CPU refreshes and overclock cooling. Up to 20% on top of starting point through 2025.

Prediction: ~**70-75** MH/s (continuous)

## Uncertainties (peaks)

It is possible we will get short peaks of someone running a timelord with exotic cooling. Trying to make a record timelord speed until CPU crashes, or empty of LN2 (liquid nitrogen).

One way to guestimate is to browse [HWBOT](https://hwbot.org/hardware/processors) Geekbench6 [single](https://hwbot.org/benchmark/geekbench6_-_single_core/) and [multi-core](https://hwbot.org/benchmark/geekbench6_-_multi_core/) records.

Problem is getting E-core only overclocks for Intel 285K. We have P-core at about 7.0 GHz (single), 7.0 GHz (multi-core). A few internet mentions looks to have E-core overclock limit/wall around 5.3 GHz. These are usually records done with LN2 cooling. Just enough to run the benchmark.

For some reason Intel looks to have left more overclock headroom on E-cores than usual. Observed timelords have probably reached 5.3 GHz. A timelord needs at least 2x cores. With the benefit of doubt, say someone manages to run **Intel 285K P-cores at 7.0 GHz** or **E-cores at 5.5 GHz**. Results: **63.3** and **72.6** MH/s.

Verifying 2x VDF streams, the Nvidia GT 1030 below will handle it. Would need **P-cores at 9.1 GHz**, or **E-cores at 6.3 GHz** (83 MH/s) to make a **GT 1030 go over 5sec** on VDF verify.

More probable with continuous timelord speeds mentioned above. Want to be absolutely safe, use hardware with some headroom.

## Perspective (verify VDF)

Most people are not going to run a timelord. More relevant what timelord speed farming node can handle.

GPU/iGPU is preferred to verify VDF on nodes. Possible to use newer CPUs with SHA extensions, but less energy efficient. Below are samples from some hardware, normalized (is linear) to 5sec verify VDF times (both 3x/2x VDF streams).

Max timelord speed, [VDF Verify Calculator](https://voidxno.github.io/mmx-node-notes/vdf_verify_calc):

| Hardware | 3x VDF streams | 2x VDF streams |
| :--- | :--- | :--- |
| GPU: Nvidia GT 1030 | 55 MH/s | 83 MH/s |
| GPU: Nvidia RTX 3050 | 284 MH/s | 427 MH/s |
| GPU: Intel 265K (iGPU) | 45 MH/s | 68 MH/s |
| GPU: AMD 7840U (iGPU) | 182 MH/s | 273 MH/s |
| CPU: AMD 7840U | 99 MH/s | 148 MH/s |
| CPU: Intel 13900KS | 163 MH/s | 244 MH/s |
| CPU: Intel 265K | 252 MH/s | 379 MH/s |

More user measurements of GPU/iGPUs can be found in TestnetX tabs of [limsandy's spreadsheet](https://docs.google.com/spreadsheets/d/1NlK-dq7vCbX4NHzrOloyy4ylLW-fdXjuT8468__SF64/).

_NOTE: If GPU/iGPU is used for other purposes in parallel (plotting or GPU farming). Check that `Verified VDF` is within 5sec in logs._

## 3x/2x VDF streams (verify VDF)

One way to look at 3x or 2x VDF streams:
- Fastest timelord (VDF create), can choose to create 3x or 2x VDF streams.
- Farming node (VDF verify), can choose to verify 3x or 2x VDF streams.
- Blockchain is fully functional with 2x VDF streams.
- Third VDF stream (optional), is for on-chain timelord rewards.

Default settings have timelord creating 3x VDF streams, and node verifying 3x VDF streams. But both can choose not to, independent of each other.

Result is that if either fastest timelord, or node that wins a block, do not create/verify 3rd VDF stream. No timelord reward (0.01 MMX) is given. Timelord reward do not affect amount of MMX given to node on block win.

Timelord rewards exists to incentivize that fastest possible timelords runs on network (security). No issue if less powerful nodes choose not to verify 3rd VDF stream (5sec verify edge). Beneficial if other systems leave on default, and verify 3x VDF streams.

## Feedback

Other angles on topic above. Share on [`#mmx-timelord`](https://discord.com/channels/852982773963161650/1026219599311675493) or [`#mmx-farming`](https://discord.com/channels/852982773963161650/853417165980827657) channels on Discord.