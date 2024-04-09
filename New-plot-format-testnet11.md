Summary of new plot format for testnet11, MMX.

_NOTE: My own understanding, not official. Can change on the way to testnet11._

## TLDR;

- New plot format for testnet11 (re-plot)
- Resistant against compression
- Planned plot compatibility with mainnet
- Two types, HDD and SSD-plots
  | | `k29` | `k30` | `k31` | `k32` |
  | :--- | :--- | :--- | :--- | :--- |
  | `HDD` |  37 GiB | 76 GiB | 156 GiB | 320 GiB |
  | `SSD` | _tbd_ |  _tbd_ |  _tbd_ | 128 GiB |
- SSD-plots have missing data, smaller, but require high disk IOPS
- Plotting: GPU required, full RAM, partial RAM, disk mode
- Farming: CPU only (plots), GPU not supported (not worth it)
- Farming: Still iGPU/GPU recommended for VDF-verify (CPU possible)
- Compression: Still supported, practically not worth it (1-4%, C1-C15)
- Bonus: Open source mmx-node builds (except GPU plotter)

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

More numbers and information on SSD-plots as testnet11 nears.

## Plotting

TBW if not full RAM mode plotting:
| | partial RAM | disk mode | plot size |
| :--- | :--- | :--- | :--- |
| `HDD-k29` | 0.08 TBW | 0.35 TBW | 37 GiB |
| `HDD-k30` | 0.18 TBW | 0.70 TBW | 76 GiB |
| `HDD-k31` | 0.35 TBW | 1.40 TBW | 156 GiB |
| `HDD-k32` | 0.70 TBW | 2.80 TBW | 320 GiB |

More information and recommendations about plotting as testnet11 nears. Follow [`#mmx-general`](https://discord.com/channels/852982773963161650/925017012235817042) channel on Discord.

## Farming

More information and recommendations about farming as testnet11 nears. Follow [`#mmx-farming`](https://discord.com/channels/852982773963161650/853417165980827657) channel on Discord.