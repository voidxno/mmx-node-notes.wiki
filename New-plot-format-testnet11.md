Summary of new plot format for testnet11, MMX ([rollout plan](#rollout)).

_**IMPORTANT:** Tentative info. My own understanding, reading comments from Max. Can change, wrong interpretation, or adjustments on the way to testnet11. Max will probably publish official numbers at some point. Limsandy will have a spreadsheet with facts, and numbers by users with different hardware. Will link to these at that point._

## TLDR;

- New plot format for testnet11 (re-plot)
- Resistant against compression
- Planned plot compatibility with mainnet
- Two types, HDD and SSD-plots (min k29, max k32):
  | | `k29` | `k30` | `k31` | `k32` |
  | :--- | :--- | :--- | :--- | :--- |
  | `HDD` | 36.2 GiB | 75.3 GiB | 155.4 GiB | 320.3 GiB |
  | `SSD` | 14.7 GiB | 30.3 GiB |  62.3 GiB | 128.3 GiB |
- SSD-plots have missing data, smaller, but require high disk IOPS
- Plotting: GPU required, full RAM, partial RAM, disk mode
- Plotting: Any old 4GB VRAM (Pascal), `k32` needs 6GB VRAM
- Farming: CPU only (plots), GPU not supported (not worth it)
- Farming: Still iGPU/GPU recommended for VDF-verify (CPU possible)
- Compression: Still supported, practically not worth it (1-4%, C1-C15)
- Bonus: Open source mmx-node builds (except GPU plotter, for now)

## Compression

### Today

Plot compression is not really traditional compression. It is information left out of plot file, reducing its size. Reconstructed on-the-fly when farming.

Data in plot files are several nested tables that takes a certain amount of time to create (plotting). If passing plot filter, this data is used to create potential proofs. That again could be the winning proof for a block.

What is done today is cleverly rework plot files to smaller sizes, with missing information. When farming, that information is reconstructed on-the-fly when needed. Branded as plot compression.

### Testnet11

Testnet11 will introduce a new plot format that are orders of magnitude more resistant to these kind of compression techniques. Reworked by Max to make it practically worthless. Not possible to be 100% compression resistant. It's math. But reworked algorithms, required proof time, will limit it greatly.

As a principle, compression will still be an option. The higher compression chosen (C1-C15), longer plot times, more CPU compute when farming. Gaining only 1-4% compression, compared to +200% with todays format.

New HDD-plots will probably have C4 as default compression (1%). Still easily calculated by CPU when farming. Going further up, too much load/time on CPU when farming.

## SSD-plots

SSD-plots are a new type of pre-compressed plots, missing hashes. Reconstructed on-the-fly when farming, but requires very high disk IOPS. Storing them on HDD will not work, not enough IOPS on spinning platters. Goal is to balance cost/reward potential between SSD and HDD storage (2.5x SSD advantage, but more expensive media).

Basically: Given identical k-size, SSD-plots has same effective space on network as HDD-plots.
Takes less space to store (2.5x advantage), but more expensive media (SSD).

## Plotting

**RAM requirements** for plotter, in [memory GB](https://en.wikipedia.org/wiki/Byte#Multiple-byte_units "Memory GB units, 1024^3") (identical for HDD and SSD-plots):
| | full RAM | partial RAM | disk mode |
| :--- | :--- | :--- | :--- |
| `HDD`/`SSD-k29` | 60 GB | 32 GB | 8 GB |
| `HDD`/`SSD-k30` | 110 GB | 64 GB | 8 GB |
| `HDD`/`SSD-k31` | 216 GB | _tbd_ | 8 GB |
| `HDD`/`SSD-k32` | ~480 GB | 232 GB | 8 GB |

_NOTE: Disk mode usually less than 8 GB, depends on `-S` streams option._\
_NOTE: If close to 32 GB, 32 GB system RAM not enough. 48/64 GB needed._

**Temp disk space** needed when plotting:
| | full RAM | partial RAM | disk mode | plot size | effective |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `HDD-k29` | 0.0 GiB | 24 GiB | _tbd_ | 36.2 GiB | 36.4 GiB |
| `HDD-k30` | 0.0 GiB | _tbd_ | _tbd_ | 75.3 GiB | 75.3 GiB |
| `HDD-k31` | 0.0 GiB | ~100 GiB | _tbd_ | 155.4 GiB | 155.4 GiB |
| `HDD-k32` | 0.0 GiB | ~150 GiB | _tbd_ | 320.3 GiB | 320.7 GiB |

**Total disk writes** when plotting, in [TiB](https://en.wikipedia.org/wiki/Byte#Multiple-byte_units "TebiByte units, 1024^4") written:
| | full RAM | partial RAM | disk mode | plot size | effective |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `HDD-k29` | 0.04 TiBW | 0.08 TiBW | 0.33 TiBW | 36.2 GiB | 36.4 GiB |
| `HDD-k30` | 0.08 TiBW | 0.16 TiBW | 0.68 TiBW | 75.3 GiB | 75.3 GiB |
| `HDD-k31` | 0.16 TiBW | 0.33 TiBW | 1.40 TiBW | 155.4 GiB | 155.4 GiB |
| `HDD-k32` | 0.32 TiBW | 0.67 TiBW | 2.88 TiBW | 320.3 GiB | 320.7 GiB |

| | full RAM | partial RAM | disk mode | plot size | effective |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `SDD-k29` | _tbd_ | _tbd_ | _tbd_ | 14.7 GiB | 36.4 GiB |
| `SDD-k30` | _tbd_ | _tbd_ | _tbd_ | 30.3 GiB | 75.3 GiB |
| `SDD-k31` | _tbd_ | _tbd_ | _tbd_ | 62.3 GiB | 155.4 GiB |
| `SDD-k32` | 0.13 TiBW | 0.50 TiBW | _tbd_ | 128.3 GiB | 320.7 GiB |

- Testnet11 introduces a new farmer key, 33 bytes ECDSA vs old 48 BLS (`-f`, 66 chars vs old 96).
- Existing `wallet.dat` and 24 word seed will work, just generates new farmer key in testnet11.
- No new farmer key before testnet11, so new plotter will be released at that point.
- Open source of GPU plotter will be delayed. Elements that can help NoSSD. Depends on new format by NoSSD.
- Farming new testnet11 plot format with mmx-node, even compressed (1-4%, C1-C15), will all be open source.

More information as testnet11 nears. Follow [`#mmx-general`](https://discord.com/channels/852982773963161650/925017012235817042) channel on Discord.

## Farming

**Disk seeks** per plot (independent of k-size or C-compression):
| | pass filter | full proof
| :--- | :--- | :--- |
| `HDD` | ~2 | ~256 |
| `SSD` | ~4096 | 0 |

More information as testnet11 nears. Follow [`#mmx-farming`](https://discord.com/channels/852982773963161650/853417165980827657) channel on Discord.

## Rollout

- Testnet10 will stop being incentivized at height 3200000, around 30apr2024.
- New plotter will be released when testnet11 starts (new farmer key needed).
- Will be a grace period, to replot, before incentive starts in testnet11 (height _tbd_).
- Exact start of testnet11 not defined, but soon. Follow [`#mmx-news`](https://discord.com/channels/852982773963161650/926566475249106974) on Discord.
