# macbook_pro_2015_switch_gpu

A simple Bash script that chooses whether a mid-2015 15" MacBook Pro uses the Intel iGPU or the AMD discrete GPU on the next boot under Linux.

Running on the AMD GPU all the time makes the laptop run hot. This script lets you use the Intel GPU with the AMD chip powered off, and switch back to AMD when you need it.

> **This script writes a variable to your Mac's NVRAM.** The setting is stored in the computer's firmware, not just on the Linux disk. See [What it changes](#what-it-changes).

## Requirements

- MacBookPro11,5 (Intel Iris Pro + AMD R9 M370X). The PCI addresses are hardcoded for this model.
- Linux booted in EFI mode, with systemd and `efivarfs` mounted
- The `amdgpu` and `apple-gmux` drivers, with vga_switcheroo support
- Root access (the script calls `sudo` when needed)
- Optional: `lm_sensors`, to show temperatures in `status`

## Usage

```sh
./switch_gpu status   # show the current setup, GPU power state and temperatures
./switch_gpu intel    # use the Intel GPU and power off the AMD GPU
./switch_gpu amd      # use the AMD GPU
```

Reboot after `intel` or `amd` for the change to take effect.

**External monitors do not work in Intel mode**, because the HDMI and Thunderbolt/Mini DisplayPort video outputs are wired to the AMD GPU.

## What it changes

1. **NVRAM:** both `intel` and `amd` write the EFI variable `gpu-power-prefs`, which the Mac firmware reads at startup to pick the GPU. It is written through:

   ```
   /sys/firmware/efi/efivars/gpu-power-prefs-fa4ce28d-b62f-4c99-9cc3-6815686e30f9
   ```

   The value is `1` for Intel and `0` for AMD. No other NVRAM variable is touched.

2. **systemd:** `intel` installs and enables `switch_gpu-dgpu-off.service`, which powers off the AMD GPU at each boot. `amd` removes it.

## Undoing it

Run `./switch_gpu amd` and reboot. This removes the service and sets the variable to AMD; it does not delete the variable from NVRAM.

Use at your own risk: this modifies firmware settings.
