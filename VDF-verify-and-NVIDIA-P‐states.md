Most MMX nodes verify VDF streams using GPU compute (OpenCL). Recommended to take less than ~5sec. In some instances, GPU might not run at max performance when executing compute load (VDF verify). One such case, and (not ideal) workaround.

_NOTE: Optimize and overclock at your own risk._

## TLDR;

- Verify VDF calculations runs slow on GPU in low-performance state
- Versus running fast in high-performance state
- No easy way for mmx-node to force high-performance state
- Imperfect [workaround](#workaround) forcing always-on high-performance state
- Does not equal max power usage (W) at idle, but ready at high MHz/V

## Case

**GPU:** Nvidia GT 1030 2GB (GP108)\
**OS:** Windows 10 (22H2)\
**mmx-node:** mmx-node: v0.10.7 (pre-release)

Setup above got double VDF verify times (>5sec) because GPU ran compute job in low-performance/V/MHz state (high P-state number). Not triggering high-performance/V/MHz potential of GPU (low P-state number), with ok VDF verify (<5sec).

Looks to be very specific conditions. Low graphical load on GPU, nearly asleep, and only VDF verify compute job every 10sec (block/height). Does not happen with Linux on same machine (different OS governors/drivers).

## Theory

Nvidia GPUs have something called P-states. Basically, levels of performance capability and power consumption. Goes from P0 to P15 (P0 equals highest performance, P15 lowest).

The P-state of GPU is decided continuously by the OS governors/drivers, depending on GPU load and settings. GPU compute (OpenCL) by mmx-node cannot force GPU to go into high-performance (P0) state each VDF verify. It depends on OS governors/drivers to decide it is advantageous. Usually no problem, but in some edge-cases it might choose to stay in lower-performance (P8) state.

Probably also differences in behavior/abilities of consumer, professional, data center GPUs.

## Workaround

_NOTE: Optimize and overclock at your own risk._\
_NOTE: This is NOT an optimal workaround._

You normally want an mmx-node machine to be as power efficient as possible. This workaround forces P0-state on GPU all the time. Running at max MHz/V continuously. Note though, this does not equal continuous high power usage (W). Still recommended to check temperature, power usage and stability. Would be better to have default behavior working (auto P0-state).

Force locked P0-state on Nvidia driver through registry:
- Path: `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Class\{4d36e968-e325-11ce-bfc1-08002be10318}\0000`\
_NOTE: Need to check `\0000`, `\0001`, `\0002`, `\0003`. Active one usually has highest `DriverVersion` value._\
- Name: `DisableDynamicPstate`
- Value: `1` (REG_DWORD 32-bit)

_NOTE: If updating Nvidia driver, need to recheck entry._

Registry entry usually not present. Needs reboot to become active. Small bonus, even more consistent VDF verify times.

## Thoughts

- Can lower high-performance(P0) V/MHz boost through overclock utilities like MSI Afterburner.
- Tried to disable a Nvidia profile setting `CUDA Force P2 State`. Did not work on my setup.
- Might be possible to have mmx-node perform a quick trigger/spin load before VDF verify.
- Would complicate, should not be needed.
- Best would be an OpenCL API telling GPU to go full performance on job (not found yet).

## References

- [How to Force Your GPU in a P0 State (XbitLabs.com)](https://www.xbitlabs.com/force-gpu-p0-state/)
- [Forcing graphics card to use P0 (overclock.net)](https://www.overclock.net/threads/forcing-graphics-card-to-use-p0-performance-state-using-registry-key.1794931/)
- [GPU Performance State Interface (docs.nvidia.com)](https://docs.nvidia.com/gameworks/content/gameworkslibrary/coresdk/nvapi/group__gpupstate.html)
- [NvAPI_GPU_GetPstates20 (docs.nvidia.com)](https://docs.nvidia.com/gameworks/content/gameworkslibrary/coresdk/nvapi/group__gpupstate.html#gaeffe0838ca9850b9984fa9be117f637e)

## Feedback

Other ideas or findings. Share on [`#vdf-verifications`](https://discord.com/channels/852982773963161650/853417165980827657) channel on Discord.