# Technical Documentation: Unlocking MAXN Mode (67 TOPS) on Jetson Orin Nano

- **Platform:** NVIDIA Jetson Orin Nano Developer Kit
- **OS/Environment:** JetPack 7.2 (Linux for Tegra / L4T R39.2.0)
- **Objective:** Resolve missing QSPI updater packages and unlock full 67 TOPS AI compute overhead.

---

## Phase 1: OS Identification and Package Resolution

1. **Symptom:** Running `sudo apt-get install nvidia-l4t-jetson-orin-nano-qspi-updater` returned a "package not found" error.
2. **Investigation:** Querying `/etc/nv_tegra_release` returned the following system info:
   - `R39 Revision 2.0 GCID 45755727`
   - `Board: Generic EABI: aarch64`
   - This confirmed the device is natively running **JetPack 7.2**.
3. **Root Cause:** In JetPack 7.x, NVIDIA deprecated the standalone QSPI updater packages used in JetPack 6.x. Firmware updates are now unified directly into the core OS image layers.
4. **Resolution:** Verified that the core package management stack was up to date by running:
   ```bash
   sudo apt install --only-upgrade nvidia-l4t-core
   ```
   The system returned `nvidia-l4t-core is already the newest version (39.2.0)`. 
5. **Bootloader Slot Verification:** Running `sudo nvbootctrl dump-slots-info` confirmed that the system is running stably on the new JetPack 7 layout:
   - `current bootloader slot: A`
   - `active bootloader slot: A`

---

## Phase 2: Power Management Architecture (nvpmodel)

- **Standard Profiles:** By default, a standard Jetson Orin Nano OS image exposes two basic power profiles: **15W (Mode 0)** and **7W (Mode 1)**, which cap AI performance at 40 TOPS to protect basic thermal envelopes.
- **Super Profiles (67 TOPS):** Accessing the uncapped `MAXN_SUPER` mode (67 TOPS) requires alternative board configurations (`nvpmodel.conf`) and proper Device Tree Blob (DTB) hardware clock mappings.

---

## Phase 3: Steps Executed to Enable MAXN Mode

To clear cached restrictions and force the operating system to map the full hardware limits on-device, the following troubleshooting sequence was executed:

1. **Purged the Default Configuration Cache:**
   The active configuration file was deleted to force a hard hardware-detection probe upon the next initialization.
   ```bash
   sudo rm -f /etc/nvpmodel.conf
   ```

2. **Identified Alternative Super Configuration Profiles:**
   Checking `/etc/nvpmodel/` revealed multiple embedded Super profiles targeting various board variants:
   - `nvpmodel_p3701_0004_super.conf` (Targeting Orin AGX variants)
   - `nvpmodel_p3767_0001.conf` through `nvpmodel_p3767_0004.conf`
   - `nvpmodel_p3767_0000_super.conf` (Targeting the Orin Nano DevKit Super profile)

3. **Copied the Target Super Profile:**
   The specific Orin Nano developer kit Super configuration file was manually copied over to overwrite the core system configuration:
   ```bash
   sudo cp /etc/nvpmodel/nvpmodel_p3767_0000_super.conf /etc/nvpmodel.conf
   ```

4. **Profile Registration Check:**
   Running `sudo nvpmodel --verbose | grep "POWER_MODEL"` successfully verified that the system registered the elevated hardware table mapping:
   - `POWER_MODEL ID=0 NAME=MAXN_SUPER`

5. **System Reboot and Auto-Initialization:**
   The Jetson was restarted (`sudo reboot`). During this boot phase on JetPack 7.2, the operating system evaluated the physical hardware properties against the freshly introduced configuration file and successfully initialized the `MAXN_SUPER` hardware clock tables natively.

---

## Phase 4: Active Validation and Command Cheat Sheet

Now that the profile is active and unlocked via your reboot cycle, you can interact with it using these standard administration commands:

- **Query Active Mode:** Check which power ceiling your system is currently utilizing.
  ```bash
  sudo nvpmodel -q
  ```
  *(Should now return `MAXN_SUPER` or `MAXN` instead of capping at 15W).*

- **Force Lock MAXN Profile:** (If the system ever reverts to a standard lower profile):
  ```bash
  sudo nvpmodel -m 0
  ```

- **Maximize Performance Clocks:** Force your CPU and GPU to lock at their absolute maximum clock frequencies (bypassing dynamic background scaling algorithms):
  ```bash
  sudo jetson_clocks
  ```

*Note: Running at 67 TOPS uncapped draws more power and produces more heat. Ensure a functional cooling fan is attached to your Orin Nano heat sink to prevent thermal throttling under heavy AI workloads.*
