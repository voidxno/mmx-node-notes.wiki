Current state and predictions of TimeLord speeds. Fun reading the future, and failing spectacularly.

If needed, read [Optimizations for TimeLord](https://github.com/voidxno/mmx-node-notes/wiki/Optimizations-for-TimeLord) for technical background and elements of timelord logic.

Running a timelord is optional (default is disabled). Not needed to run a fully functional node. Blockchain, as a whole, need at least one active timelord to move forward. A few more, spread around, is preferred for redundancy and security. Do not need to be fastest.

## TLDR;

Fastest timelord predictions (as of **Sep2023**):

- Contenders: Intel/AMD CPUs with SHA extensions
- Observed: ~**43.1** MH/s (continuous)
- Observed: ~**43.5** MH/s (peak)
- Today (Q3 2023): ~**43** MH/s
- Tomorrow (Q4 2023): ~**45** MH/s
- Tomorrow + 1 (2H 2024): ~**45-55** MH/s
- Extremes: Nvidia GT 1030 can handle a [theoretical Intel 13th-gen 11.8 GHz](#uncertainties-peaks) (83 MH/s) timelord

_NOTE: These are guestimates. Use [own judgement (calculate)](https://voidxno.github.io/mmx-node-notes/vdf_verify_calc) on hardware needed for your node to [verify VDF](#perspective-verify-vdf) within 5sec._

## Contenders

Current contenders for fastest timelord are Intel/AMD CPUs with SHA extensions. Why not GPU/FPGA/ASIC, [read here](https://github.com/voidxno/mmx-node-notes/wiki/Optimizations-for-TimeLord#why-not-gpufpgaasic). Always a possibility of something hidden out there, not observed yet.

Two elements decide speed of timelord:
- CPU core efficiency (MH/s per 0.1 GHz)
- CPU core clock speed (running GHz)

Leaves us with newest Intel/AMD CPUs that can clock 3x ([or 2x](https://github.com/voidxno/mmx-node-notes/wiki/Optimizations-for-TimeLord#logic)) cores the highest:
- Intel 13th-gen (Raptor Lake)
- AMD Ryzen 7000 series (Zen 4)

_NOTE: [eBACS](https://bench.cr.yp.to) have [SHA256 efficiency benchmarks](https://bench.cr.yp.to/impl-hashblocks/sha256.html) for different CPU architectures with SHA extensions (dolbeau/amd64-sha)._

## Today

To illustrate, ignoring overclocking, using max single-core boost from specifications:

| CPU | Per Unit | CPU Speed | TimeLord Speed |
| :--- | :--- | :--- | :--- |
| Intel 13th-gen (P-core) | ~**0.705** MH/s/0.1GHz | 6.0 GHz | **42.3** MH/s |
| Intel 13th-gen (E-core) | ~**0.975** MH/s/0.1GHz <sup>[1]</sup> | 4.3 GHz | **41.9** MH/s |
| AMD Ryzen 7000 | ~**0.755** MH/s/0.1GHz <sup>[2]</sup> | 5.7 GHz | **43.0** MH/s |

_<sup>[1]</sup> More efficient, but clocks lower than P-cores. Still relevant._\
_<sup>[2]</sup> Not tested myself. From feedback on Discord._

In reality, will need to clock 3x ([or 2x](https://github.com/voidxno/mmx-node-notes/wiki/Optimizations-for-TimeLord#logic)) cores as high as possible (GHz). Keep it there, stable, cool it, 100% load, 24/7.

A lot is up to cooling commitment, together with luck of draw on CPU silicon quality. With segmentation and binning done directly by Intel/AMD these days (product SKUs). Top-end SKUs, like Intel KS editions, do not give much headroom. Except if exotic cooling, like LN2 (liquid nitrogen).

Observed: ~**43** MH/s (continuous)

## Tomorrow (Q4 2023)

Near future for Intel looks to be 14th-gen Desktop (Raptor Lake refresh). No new CPU architecture, just a refresh of 13th-gen.

All points to minor refinement of existing silicon, with +200 MHz (0.2 GHz) bump on most SKUs. Expected that 14900K will equal 13900KS, with no word on 14900KS (usually comes later, if at all).

Taking the +0.2 GHz bump as a reference, with 0.705 MH/s/0.1GHz (no change in CPU architecture). Potential of +1.4 MH/s on timelord. Rounding up, giving prediction below.

Prediction: ~**45** MH/s (continuous)

## Tomorrow + 1 (2H 2024)

Next interesting development will be new CPU architectures and node changes:
- Intel: Arrow Lake (15th-gen Laptop/Desktop, maybe)
- AMD: Zen 5 (Ryzen 8000)

Both Intel and AMD are cagey about real information on future CPU generations, up-to and including release.

Most relevant for timelord:
- CPU core efficiency (MH/s per 0.1 GHz)
- CPU core clock speed (running GHz)

Previous changes in CPU architecture have shown that efficiency for SHA extensions usually changes for the better (SHA256 calculations per 0.1 GHz). Though, as illustrated by P-core and E-core on Intel 13th-gen (0.705 vs 0.975 MH/s/0.1GHz). Result is a balance between CPU core efficiency, pipeline architecture, resulting max GHz speed.

Intel Arrow Lake (15th-gen) should include [new SHA512 instructions](https://en.wikipedia.org/wiki/Intel_SHA_extensions). Implying that changes are done to silicon logic for SHA extensions. Probably not now, but reworked AVX-512 ([AVX10](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions#AVX10)) are coming to both P-cores and E-cores. Server Xeon CPUs first, uncertain when laptop/desktop CPUs.

Then we have max boost speed (GHz) for new CPUs. Usually takes time to iron out issues in new CPU architectures and node. Deliveries often starts with power efficient CPUs for laptops, not clocked that high. Then delivery of desktop CPUs with higher clocks, after refinement.

Taking possible single-threaded IPC uplift for SHA extensions. Together with any increase in max CPU speed. Looking at previous trends. Cannot see more than 5%-20% (maximum) uplift for timelord speed. In a reverse case we could see standstill at 0%. If Intel concentrates on power efficiency to start with, even on desktop CPUs.

Prediction: ~**45-55** MH/s (continuous)

## Uncertainties (peaks)

It is possible we will get short peaks of someone running a timelord with exotic cooling. Trying to make a record timelord speed until CPU crashes, or empty of LN2 (liquid nitrogen).

Quick math from [HWBOT](https://hwbot.org) Geekbench5 [single](https://hwbot.org/benchmark/geekbench5_-_single_core/) and [multi-core](https://hwbot.org/benchmark/geekbench5_-_multi_core/) records. Intel 13900K/KS at about 8.0 GHz (single), 7.5 GHz (multi-core). Those are usually records done with LN2 cooling. Just enough to run the benchmark.

A timelord needs at least 2x cores.  With the benefit of the doubt, say someone manages to run an **Intel 13th-gen at 8.0 GHz** with 3x cores for a short while. Result: **56.4** MH/s.

Even verifying 3x VDF streams, my Nvidia GT 1030 below will handle it. Set my node to only verify 2x VDF streams. Would need an **Intel 13th-gen at +11.8 GHz (83 MH/s)** to make a **GT 1030 go over 5sec** on VDF verify.

More probable with continuous timelord speeds mentioned above. Want to be absolutely safe, use hardware with some headroom.

## Perspective (verify VDF)

Most people are not going to run a timelord. More relevant what timelord speed farming node can handle.

GPU/iGPU is preferred to verify VDF on nodes. Possible to use newer CPUs with SHA extensions, but less energy efficient. Below are samples from my own hardware, normalized (is linear) to 5sec verify VDF times (both 3x/2x VDF streams).

Max timelord speed, [VDF Verify Calculator](https://voidxno.github.io/mmx-node-notes/vdf_verify_calc):

| Hardware | 3x VDF streams | 2x VDF streams |
| :--- | :--- | :--- |
| GPU: Nvidia GT 1030 | 55 MH/s | 83 MH/s |
| GPU: Nvidia RTX 3050 | 134 MH/s | 202 MH/s |
| GPU: AMD Radeon 780M | 151 MH/s | 227 MH/s
| CPU: AMD 7840U 28W <sup>[1]</sup> | 95 MH/s | 143 MH/s |
| CPU: Intel 13900KS <sup>[1]</sup> | 163 MH/s | 244 MH/s |

_<sup>[1]</sup> With improved SHA extensions in mmx-node v0.10.7 (pre-rel)._

More user measurements of GPU/iGPUs can be found in TestnetX tab of [limsandy's spreadsheet](https://docs.google.com/spreadsheets/d/1NlK-dq7vCbX4NHzrOloyy4ylLW-fdXjuT8468__SF64/).

_NOTE: If GPU/iGPU is used for other purposes in parallel (plotting or GPU farming). Check that `Verified VDF` is within 5sec in your own logs._

## 3x/2x VDF streams (verify VDF)

One way to look at 3x or 2x VDF streams:
- Fastest timelord (VDF create), can choose to create 3x or 2x VDF streams.
- Farming node (VDF verify), can choose to verify 3x or 2x VDF streams.
- Blockchain is fully functional with 2x VDF streams.
- Third VDF stream (optional), is for on-chain timelord rewards.

Default settings have timelord creating 3x VDF streams, and node verifying 3x VDF streams. But both can choose not to, independent of each other.

Result is that if either fastest timelord, or node that wins a block, do not create/verify 3rd VDF stream. No timelord reward (0.0025 MMX) is given. Timelord reward do not affect amount of MMX given to node on block win.

Timelord rewards exists to incentivize that fastest possible timelords runs on network (security). No issue if less powerful nodes choose not to verify 3rd VDF stream (5sec verify edge). Beneficial if other systems leave on default, and verify 3x VDF streams.

## Feedback

Other angles on topic above. Share on [`#mmx-timelord`](https://discord.com/channels/852982773963161650/1026219599311675493) or [`#mmx-farming`](https://discord.com/channels/852982773963161650/853417165980827657) channels on Discord.