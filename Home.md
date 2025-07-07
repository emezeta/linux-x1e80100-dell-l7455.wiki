# Progress report x1e-80-100 Dell Latitude 7455 #

__05-07-2025__

**Minimal boot achieved:** 
  - Kernel [ubuntu-qcom-x1e-6.16.0-rc4-jg-0](https://github.com/jglathe/linux_ms_dev_kit/tree/jg/ubuntu-qcom-x1e-6.16.0-rc4-jg-0) rebuild + custom initrd + BOOTAA64 EFI
  - Current state: BusyBox shell loads but can't take TTY control (initerte prompt)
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
  - Step-by-step guide on how to get here!

---- 

_Special thanks to [#aarch64-laptops](https://oftc.irclog.whitequark.org/aarch64-laptops) crew + lots of AI engines, mainly DeepSeek-R1 for assembly-level moral support!_

Will keep hacking! 💻🔥
