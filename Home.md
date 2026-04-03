# Progress report x1e-80-100 Dell Latitude 7455 #

__05-07-2025__

**Minimal boot achieved:** 
  - Kernel [ubuntu-qcom-x1e-6.16.0-rc4-jg-0](https://github.com/jglathe/linux_ms_dev_kit/tree/jg/ubuntu-qcom-x1e-6.16.0-rc4-jg-0) rebuild + custom initrd + BOOTAA64 EFI
  - Current state: BusyBox shell loads but can't take TTY control (inert prompt)
- Screenshot: <a href="https://ibb.co/5XRF2QtF" target="_blank" rel="noopener"> see capture</a>


**Key components:**
  - UEFI: Custom GRUB ARM64 (-> lacks grub repo code)
  - Init: Minimal BusyBox 1.37 + diagnostic scripts (-> lacks init repo code)
  - FS: VFAT kernel-builtin 

**Key issues:**
  - /bin/sh: can't access tty; job control turned off
  - USB log capture fails post-device initialization

**Next:**

While working to establish functional shell access and implement persistent USB log storage, we are pursuing the following key strategies:

  - Debug TTY handoff with earlycon parameters
  - Add USB HID modules for keyboard input
  - Implement kmscon as fallback

__Extra task__
  - Step-by-step guide on how to get here! (still working on it)

---- 

_Special thanks to [#aarch64-laptops](https://oftc.irclog.whitequark.org/aarch64-laptops) crew + lots of AI engines, mainly DeepSeek-R1, ChatGPT and Perplexity Ai for assembly-level moral support!_


__23-07-2025__

_Speaking of the #aarch64-laptops channel. Today, right after joining the channel, I got to witness an interesting exchange...  (“la ñata contra el vidrio”)_

## Summary: Devicetree, Bootloaders & Hardware Management on Qualcomm ARM64 / Linux ## 
_an ai-driven synthesis of web searchs from publications, forums, irc, and related public sources_

### The Big Picture  
Discussions covered complex issues around Qualcomm ARM64 device management: DTBs for booting, firmware support, forward/backward compatibility, and interactions with modern boot methods (systemd-boot, efistub, UKI, dtbloader). Power management approaches (PEP, ACPI) also came up.

### Devicetree & Firmware Developments  
- **Fragmented reality:**  
Different SoC/PCB revisions force custom devicetrees per hardware model. A single "one-size-fits-all" devicetree isn’t feasible. 
 
- **PEP stepping up:**  
ACPI alone can’t handle all complexity – PEP brings Windows-like control to Linux (though still maturing).  

- **dtbloader + efivar tricks:**  
Adding a `devicetree-dir` parameter to Boot Loader Spec (BLS) could let tools like dtbloader handle multiple DTBs via EFI variables (`DtbDir`). Distributions could then ship canonical DTBs for easier user selection.  

- **UKI’s rocky road:**  
Mixed feelings about Unified Kernel Images. dtbloader now supports "fixups" without forcing DTB loads (useful for UKI), but UKI isn’t fully baked yet.  

- **Embedded vs. general hardware:**  
Android/ChromeOS/Apple embed DT in-kernel for smooth boots. SBBR-compliant servers work out-of-the-box, but laptops/PCs lack this uniformity.  

- **Overlay headaches:**  
Recent kernel changes broke some DTB overlays (e.g., `status="reserved";` killing NVMe support). Recommendation: Use updated upstream overlays.  

- **Binding chaos:**  
Lack of standardized hardware bindings causes inconsistent vendor implementations, complicating DTB creation/maintenance.  

### Real-World Pain & Opinions  

- **User/developer frustration:**  
End-users still manually tweak DTBs to make things work – this *shouldn’t* be necessary.  

- **"All talk, no action" syndrome:**  
People demand "perfect DTBs" without contributing solutions.  

- **Distro limitations:**  
Why don’t distros ship dtbloader/UKIs with proper hardware-ID matching? Short answer: HWIDs aren’t descriptive enough, and bootloaders (GRUB/systemd-boot) have integration gaps.  

- **Workarounds in progress:**  
  - Build functional reference solutions (e.g., postmarketOS’s approach).  
  - Ideally: Vendors should provide standardized, well-implemented devicetrees.  
  - Meanwhile: Use heuristics and partial fixes.  

- **Forward/backward compatibility:**  
Could BIOS-stored devicetrees help pick compatible DTBs? No solid answers yet.  

- **Windows vs. Linux contrast:**  
Windows leans on vendor-specific ACPI; Linux pushes modular DT for standardization.  

### Bootloader & Overlay Technicalities  

- **ARM64 boot gremlins (e.g., Lenovo X13s):**  
Silent failures with systemd-boot/efistub/GRUB – possibly firmware issues, kernel config mismatches, or efistub compression problems.  

- **Overlay survival tip:**  
Stick to *upstream* overlays to avoid kernel-update breakage.  
---

Just for who wants to dive right in... https://oftc.catirclogs.org/aarch64-laptops/2025-07-23#


Will keep hacking! 💻🔥


[_«My only friend, the end»_](https://github.com/emezeta/linux-x1e80100-dell-l7455/?tab=readme-ov-file#eol-reports-here)