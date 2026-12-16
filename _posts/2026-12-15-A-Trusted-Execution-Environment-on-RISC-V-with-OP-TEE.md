---
title: A Trusted Execution Environment on RISC-V with OP-TEE
tags: [risc-v, tee, tf-rv, cva6]
image: /images/optee-riscv-cva6-architecture-card.png
---

OP-TEE now runs as a Trusted Execution Environment on CVA6, the open-source 64-bit RISC-V application core of the OpenHW Group, next to a standard Linux system on a Digilent Genesys 2 FPGA board. Every layer of the stack is open: the processor RTL, the machine-mode firmware, the trusted OS, the boot loader and the kernel.

<!--more-->

## What a Trusted Execution Environment is

A Trusted Execution Environment (TEE) is a small, isolated execution environment that runs beside the main operating system on the same processor. The operating system is large, networked and frequently updated; the TEE is small, has a narrow interface and holds what must survive a compromise of that operating system.

What a TEE offers to a product:

- **Isolated execution.** Trusted applications run in memory the operating system cannot read or modify, even with kernel privileges.
- **Protected keys and cryptography.** Keys are generated, stored and used inside the TEE; the operating system asks for a signature or a decryption and never sees the key.
- **Secure storage.** Data is encrypted and bound to the device before it is handed to the file system.
- **A standard programming model.** The GlobalPlatform TEE APIs let the same trusted application run on different devices and processors.
- **A foundation for device security services.** Secure boot continuation, device identity and attestation, credential and payment handling, digital rights management, firmware update authorisation.

OP-TEE is the open-source TEE used across the industry, originally on Arm processors.

## What open hardware adds

A TEE is only as trustworthy as what it stands on: the processor's isolation mechanism and the firmware that controls it. On most platforms those are the parts that cannot be inspected.

RISC-V changes that. The instruction set and its privileged architecture are open specifications, and so are the firmware interfaces used here. The isolation primitive, Physical Memory Protection (PMP), is part of the standard and is programmed by firmware that is itself open source.

CVA6 takes it one level further: the processor is open-source RTL. On this platform the claim "Linux cannot read the TEE's memory" can be followed from the trusted application down to the logic that compares an address with a PMP entry. That makes it a reference others can study, reproduce on an FPGA, extend with their own security features, and carry to silicon.

It also means the isolation is built differently. There is no dedicated secure state in the processor: the separation comes from the privilege modes of the architecture and from PMP, under the control of the firmware that runs in machine mode.

I started the RISC-V port of OP-TEE at NXP in 2022 and maintain it in the upstream project. RISC-V Trusted Firmware (TF-RV), the machine-mode firmware used here, is my own open-source project, developed in a personal capacity. This post describes how the pieces fit together on CVA6: the architecture, the software components, the interfaces between them, the boot flow, and the path of a call from a Linux application to a trusted application and back. It ends with a demo on the board.

## OP-TEE on RISC-V: the port I started at NXP in 2022

I wrote the RISC-V architecture port of OP-TEE at NXP, and it first shipped in OP-TEE 3.18.0, in mid-2022. It started from an empty `core/arch/riscv` directory: the build system, the entry code, the MMU and trap handling, thread and context management, the user-mode runtime for trusted applications, and a first platform for the Spike simulator.

I am the listed maintainer of the RISC-V port in the OP-TEE `MAINTAINERS` file, covering the core, the user-space libraries and the trusted application runtime. The port has since received more than 350 commits, from NXP and from engineers at Andes, SiFive, RISCstar, Linaro and others, and is built by the project's continuous integration on every change.

### In upstream OP-TEE today

- **Core architecture.** OP-TEE OS in S-mode with trusted applications in U-mode on RV64, started by M-mode firmware through the SBI; an M-mode build option for systems without a supervisor.
- **Boot.** Primary and secondary hart bring-up through the SBI HSM extension, non-contiguous hart IDs, boot synchronisation between harts, and handling of the external device tree, including the reserved-memory nodes OP-TEE adds for the next stage.
- **Memory management.** Sv39, Sv48 and Sv57 address translation for the core and for trusted applications, dynamically allocated translation tables, ASIDs, TLB maintenance with range invalidation through Svinval, device mappings with Svpbmt page-based memory types, data cache maintenance with Zicbom, dynamic shared memory with Linux.
- **Threads, traps and the OP-TEE ABI.** The thread manager, standard and fast calls, remote procedure calls to Linux, system calls from trusted applications, abort handling, native and foreign interrupts.
- **Floating-point and vector state.** Context switching of the F and D registers and of the vector (V) registers, saved and restored lazily per thread.
- **Cryptographic acceleration.** AES in ECB, CBC, CTR and XTS modes, SHA-256 and SHA-512 using the RISC-V vector crypto extensions, with detection of the extensions at boot.
- **Hardening.** Address space layout randomisation of the core, seeded from the device tree or the hardware; stack canaries with random values; no user-memory access from the core unless explicitly opened (the SUM bit); non-executable data; fault-injection mitigations and a guard on the return path of calls.
- **Entropy.** A hardware random number generator driver for the Zkr extension, exposed to Linux through the HWRNG pseudo trusted application.
- **Interrupt controllers.** PLIC, and the Advanced Interrupt Architecture: APLIC in direct and MSI mode, IMSIC.
- **Firmware interface.** SBI with extension probing at boot: console, HSM, RFENCE, and the MPXY extension with the RPMI message layer on top of it.
- **Device tree driven configuration.** The hart list, ISA string, MMU mode, time base, cache block sizes, ASLR seed and interrupt contexts are read from the device tree instead of being fixed at build time.
- **Trusted application runtime.** The RISC-V parts of the user-space libraries and of the ELF loader, including relocation, `setjmp`/`longjmp` and the system call interface.
- **Debug and trace.** Stack unwinding for the core and for trusted applications, function and system call tracing (ftrace), a semihosting console, the address sanitizer for trusted applications.
- **Platforms.** Spike, QEMU `virt` with either interrupt architecture, SiFive Unleashed and Unmatched, and the CVA6 APU on the Genesys 2.
- **Continuous integration.** RISC-V builds and QEMU test runs on every pull request.

### In the pipeline

Open pull requests on the OP-TEE OS repository:

- **RPMI request forward** ([#8368](https://github.com/OP-TEE/optee_os/pull/8368)). An RPMI channel abstraction and the request-forward driver: the generic transport by which OP-TEE takes requests from another domain through the firmware, with a continuous integration build for it.
- **RPMI TEE service group** ([#8144](https://github.com/OP-TEE/optee_os/pull/8144), draft). OP-TEE support for the service group Linux uses to call the TEE, as described in this post.
- **Control-flow integrity for trusted applications** ([#8058](https://github.com/OP-TEE/optee_os/pull/8058), draft). Landing pads and shadow stacks for trusted applications with the Zicfilp and Zicfiss extensions.

Also in review from the community: Sv32 and a 32-bit flavour of the QEMU platform, and distinct PMP permissions for the core's code and data sections.

The same OP-TEE that runs on Arm products runs here: the GlobalPlatform TEE Client and Internal Core APIs, the trusted application format, secure storage and the `xtest` regression suite are unchanged. What differs is everything below them, and that is what the rest of this post is about.

## The platform: CVA6 on a Genesys 2

CVA6 is an open-source, Linux-capable RISC-V core maintained by the OpenHW Group. Its repository includes the CVA6 APU, a small FPGA system-on-chip built around the core, which I run on a Digilent Genesys 2 board from release v5.3.0 of the design.

|  |  |
| --- | --- |
| Core | cv64a6: RV64IMAFDC with bit-manipulation and scalar crypto extensions, Sv39 virtual memory, machine, supervisor and user modes |
| Memory protection | 8 PMP entries |
| Memory | 1 GiB of DDR3 at `0x80000000` |
| Interrupts and timer | PLIC with 30 sources, CLINT with a 25 MHz time base |
| Peripherals | 16550 UART, SPI controller with the SD card slot, GPIO |
{: .no-header}

Two properties of the core shape the design. It has a single hart, so the trusted OS and Linux share it rather than each owning a processor. And it has 8 PMP entries, which is the whole budget for keeping three pieces of software apart: the firmware, the trusted domain and the untrusted domain.

## Architecture: two domains under one firmware

The machine is split into two domains, each a complete supervisor-mode environment, with the machine-mode firmware as the only software that sees both.

![One hart, two domains kept apart by PMP under the M-mode firmware](/images/optee-riscv-cva6-architecture.svg)

The dashed line is the PMP boundary: nothing crosses it except through the firmware.

- **The trusted domain** runs OP-TEE OS in S-mode and the trusted applications in U-mode. It owns 16 MiB of RAM.
- **The untrusted domain** runs U-Boot and then Linux in S-mode, with ordinary applications in U-mode. It has the rest of the memory and the devices.
- **The firmware**, RISC-V Trusted Firmware (TF-RV), runs in M-mode. It provides the SBI to both domains, owns the timer and the PMP, and moves the hart from one domain to the other.

Isolation comes from PMP. For each domain the firmware programs a set of PMP entries that say what S-mode and U-mode may touch, and reprograms them every time the hart changes domain. While Linux runs, OP-TEE's memory and the firmware's are out of reach: a read or a write there is an access fault that Linux receives like any other bad access. While OP-TEE runs, it can reach the untrusted domain's memory, which is how the two sides share buffers.

A domain switch is a full context switch done by the firmware: the general-purpose and floating-point registers, the supervisor CSRs (including the page table root), the pending timer, and the PMP configuration. Neither side can observe the other's state.

With 8 PMP entries the budget is tight but sufficient. The firmware counts the entries at boot, uses four for itself (its own memory and the CLINT registers), and has four left for the running domain: its own memory, the rest of the machine, and two for regions that change at run time.

## Software components

The whole system is built from one Buildroot configuration into a single SD card image.

| Component | Mode | Role |
| --- | --- | --- |
| Boot ROM (in the bitstream) | M | Reads the SD card and starts U-Boot SPL |
| U-Boot SPL | M | Loads the firmware, OP-TEE, U-Boot and the device tree from one FIT image |
| RISC-V Trusted Firmware (TF-RV) | M | SBI implementation, domains and PMP, MPXY channels, the RPMI service groups that connect the two domains |
| OP-TEE OS, platform `cva6` | S | The trusted OS: threads, memory management, crypto, secure storage, loading and running trusted applications |
| Trusted applications | U | The GlobalPlatform applications OP-TEE hosts |
| U-Boot | S | Loads the kernel and its device tree from the SD card |
| Linux with the OP-TEE driver | S | The rich operating system; the TEE subsystem exposes `/dev/tee0` |
| `tee-supplicant`, `libteec`, `xtest`, examples | U | The user-space side of OP-TEE: client library, the helper daemon that serves OP-TEE's requests for files and TA loading, and the tests |

The hardware description is shared: the device tree that U-Boot SPL hands to the firmware describes the two domains, their memory and the channels between them. The firmware configures itself from it, removes what the next stage must not see, and reserves its own memory and OP-TEE's so that neither U-Boot nor Linux ever allocates it.

Support for the board itself is going upstream as well: the CVA6 Genesys 2 device trees and board support have been posted to the Linux and U-Boot mailing lists, and the OP-TEE platform is in the upstream tree.

## Interfaces

On Arm, Linux reaches OP-TEE with a Secure Monitor Call. RISC-V has no such instruction; the equivalent is built from standard firmware interfaces, layered as follows.

| Layer | Interface | Used for |
| --- | --- | --- |
| Applications | GlobalPlatform TEE Client API (`libteec`) and TEE Internal Core API | Opening sessions and invoking commands in trusted applications; identical to OP-TEE on Arm |
| Kernel to OP-TEE | OP-TEE message protocol (`optee_msg`) | Describing a call and its parameters in shared memory |
| Transport | RPMI messages over SBI MPXY | Carrying the call across the domain boundary |
| Supervisor to firmware | SBI v3.0 `ecall` | Timer, console, hart management, MPXY |
| Firmware to hardware | PMP, CLINT, privileged CSRs | Isolation, time, the domain switch |

**SBI MPXY**, the Message Proxy extension, gives supervisor software numbered channels to send messages through the firmware. A channel has a shared memory page per hart; a call writes a message there and makes one `ecall`.

**RPMI**, the RISC-V Platform Management Interface, defines the message format and the service groups carried on those channels. Two of them matter here. Linux sends a `TEE_CALL` message on a channel of the TEE service group. OP-TEE receives it from a channel of the REQUEST\_FORWARD service group, which is the generic way for one domain to serve requests made by another. A bridge in the firmware connects the two: the hart that makes the request carries it into the trusted domain and brings the answer back.

The RPMI TEE service group is not ratified yet, and this work follows the current proposal; the message identifiers may still change. The request-forward transport in OP-TEE is written against the specification rather than against one firmware, and is being contributed upstream.

Because the two domains share one hart, interrupts need care. While the hart is inside OP-TEE, Linux's timer tick cannot fire. The firmware watches the untrusted domain's pending deadline and, when it is due, signals OP-TEE, which treats it as a foreign interrupt: it suspends the trusted thread and returns to Linux, and the call is resumed afterwards. A long cryptographic operation in the TEE does not stall the kernel.

## Boot flow

The trusted domain starts first. Linux only gets the hart once OP-TEE has initialised and the fences are up.

1. **Boot ROM.** The ROM in the bitstream initialises the SD card, reads its partition table, copies the first partition to the start of RAM and jumps to it.
2. **U-Boot SPL (M-mode).** The SPL loads one FIT image, `u-boot.itb`, from the FAT partition. It holds the firmware, OP-TEE OS, U-Boot and the device tree. The SPL places each at its address and enters the firmware, passing the device tree and the address of the next stage.
3. **TF-RV (M-mode).** The firmware probes the hart (PMP entries, available CSRs), reads the domain description from the device tree, sets up the SBI services and the MPXY channels, and programs the PMP. It then enters the trusted domain.
4. **OP-TEE OS (S-mode, trusted domain).** OP-TEE initialises its memory, threads and services, then asks the firmware for its first request on the request-forward channel. There is none yet: that call is where the firmware hands the hart to the untrusted domain.
5. **U-Boot (S-mode, untrusted domain).** U-Boot finds the firmware's and OP-TEE's memory reserved in its device tree, loads the kernel and the kernel's device tree from the SD card, copies the reservations into it and starts Linux.
6. **Linux.** The kernel discovers the SBI extensions, registers the MPXY mailbox, and the OP-TEE driver probes over it: it exchanges capabilities with OP-TEE and creates the TEE devices. In user space, `tee-supplicant` starts and trusted applications can be used.

| Address | Contents |
| --- | --- |
| `0x80000000` | U-Boot SPL |
| `0x80100000` | TF-RV, 1 MiB, one PMP entry |
| `0x80200000` | Linux kernel |
| `0x80400000` | U-Boot, with the device tree behind it |
| `0xbc000000` | OP-TEE OS and trusted applications, 16 MiB |

One practical detail decided OP-TEE's address. U-Boot relocates itself to the top of RAM and keeps about 25 MiB below it for its heap and stack. A reserved region that overlaps that area is refused, so OP-TEE sits 64 MiB below the top of memory rather than at the very end.

## The path of a call

A call from a Linux application to a trusted application is a synchronous round trip through the firmware: the hart that makes the call is the hart that runs the trusted code.

![A call into a trusted application crosses the firmware twice, on the same hart](/images/optee-riscv-cva6-call-sequence.svg)

The two highlighted steps are the domain switches, where the firmware saves one domain's context, reprograms the PMP and restores the other's.

The parameters never travel through the firmware. The kernel driver writes an OP-TEE message into memory it shares with OP-TEE and sends only its address; buffers the application passes are registered the same way, so large data is not copied across the boundary.

The round trip can be interrupted in both directions:

- **OP-TEE needs Linux.** To load a trusted application from the file system or to store an object, OP-TEE returns early with a remote procedure call. The driver passes it to `tee-supplicant`, then re-enters OP-TEE with the result.
- **Linux needs the hart.** When a Linux interrupt becomes due, OP-TEE returns to Linux with the thread suspended; the driver simply calls again to resume it.

From the application's point of view none of this is visible. `TEEC_InvokeCommand()` behaves as it does on any other OP-TEE platform.

## Demo

The demo runs on the Genesys 2 from a single SD card image. The serial console shows each stage in turn.

**1. The firmware sets up the two domains.** After U-Boot SPL, the firmware reports what it found on the core, 8 PMP entries among it, the channels it serves and the memory each domain gets: the trusted domain owns `bc000000-bcffffff`, and the untrusted domain has no access to it.

```
U-Boot SPL 2026.10 (Dec 14 2026 - 02:30:48 +0100)
Trying to boot from MMC1

RISC-V Trusted Firmware 0.1.0
platform: OpenHW Group CVA6 APU v5.3.0, target: rv64imac_zicsr_zifencei lp64 gcc, boot hart: 0, fdt: 80465ff8
mpxy: channel 10, bridge to domain trusted-domain, told by SSIP to yield
mpxy: channel 0, TEE group of domain untrusted-domain (endpoint 3), bridged
mpxy: channel 20, TEE group of domain trusted-domain (endpoint 2, a TEE)
features: pmp menvcfg
pmp: 8 entries, 8-byte grain
timer: aclint-mtimer, ipi: aclint-mswi, reset: none, harts: 1
domain 1: trusted-domain, harts 0*, next bc000000 (S-mode)
  bc000000-bcffffff rwx
  0-ffffffffffffffff rwx
domain 2: untrusted-domain, harts 0, next 80400000 (S-mode), reset, suspend
  bc000000-bcffffff ---
  0-ffffffffffffffff rwx
firmware: next stage at bc000000 (S-mode), arg1: 80465ff8
```

**2. OP-TEE starts in the trusted domain, before anything else in S-mode.**

```
I/TC: SBI v3.0, implementation ID 0xff version 0x100
I/TC: SBI extensions: TIME IPI RFENCE HSM PMU DBCN SUSP SSE FWFT MPXY
I/TC: Non-secure external DT found
I/TC: Primary CPU0 (hart0) initializing
I/TC: Timebase frequency: 25000000 Hz
I/TC: ISA: rv64imafdc_zicntr_zicsr_zifencei_zihpm_zba_zbb_zbc_zbs_zbkb_zbkc_zbkx_zknd
I/TC:     _zkne_zknh
I/TC: Primary CPU0 (hart0) initialized
```

**3. U-Boot and Linux start in the untrusted domain, with the firmware's and OP-TEE's memory reserved.**

```
U-Boot 2026.10 (Dec 14 2026 - 02:30:48 +0100)

CPU:   openhwgroup,cv64a6
Model: OpenHW Group CVA6 cv64a6 on Digilent Genesys 2
DRAM:  1 GiB
...
Starting kernel ...

[    0.000000] Linux version 6.19.0-rc2
[    0.000000] Machine model: OpenHW Group CVA6 cv64a6 on Digilent Genesys 2
[    0.000000] SBI specification v3.0 detected
[    0.000000] OF: reserved mem: 0x0000000080100000..0x00000000801fffff (1024 KiB) nomap non-reusable firmware@80100000
[    0.000000] OF: reserved mem: 0x00000000bc000000..0x00000000bcffffff (16384 KiB) nomap non-reusable optee_core@bc000000
```

**4. The Linux OP-TEE driver finds the TEE through the RPMI TEE service group.** The `I/TC` lines in the middle are OP-TEE answering the driver's first calls.

```
[   33.507098] riscv-sbi-mpxy-mbox sbi-mpxy-mbox: mailbox registered with 1 channels
[   33.583830] optee: probing for conduit method.
[   33.590870] optee: Using 1 RPMI TEE channel(s) of the OP-TEE node
[   33.599408] optee: RPMI TEE_CALL from endpoint 3 to TEE endpoint 2
I/TC: Reserved shared memory is disabled
I/TC: Dynamic shared memory is enabled
I/TC: Asynchronous notifications are disabled
[   33.612377] optee: revision 4.11
[   34.019157] optee: dynamic shared memory is enabled
[   34.674154] optee: initialized driver
...
Starting tee-supplicant: Using device /dev/teepriv0.
OK

Welcome to Buildroot on the CVA6 APU (Genesys 2), TF-RV and OP-TEE
cva6 login: root
```

**5. Linux applications call trusted applications.** The OP-TEE hello world example opens a session with its trusted application and asks it to increment a value:

```
# optee_example_hello_world
D/TA:  TA_CreateEntryPoint:39 has been called
D/TA:  __GP11_TA_OpenSessionEntryPoint:68 has been called
I/TA: Hello World!
Invoking TA to increment 42
D/TA:  inc_value:105 has been called
I/TA: Got value: 42 from NW
I/TA: Increase value to: 43
TA incremented value to 43
I/TA: Goodbye!
D/TA:  TA_DestroyEntryPoint:50 has been called
```

The `TA` lines are printed by the trusted application from inside the trusted domain; the others are printed by the Linux application. The AES example goes further: the key is loaded into the trusted application, which encrypts and then decrypts a buffer for the Linux application.

```
# optee_example_aes
Prepare session with the TA
Prepare encode operation
Load key in TA
D/TA:  set_aes_key:241 Session 0x4007b570: load key material
Reset ciphering operation in TA (provides the initial vector)
Encode buffer from TA
D/TA:  cipher_buffer:341 Session 0x4007b570: cipher buffer
Prepare decode operation
...
Decode buffer from TA
D/TA:  cipher_buffer:341 Session 0x4007b570: cipher buffer
Clear text and decoded text match
```

**6. Linux cannot reach the TEE's memory, or the firmware's.** Reading OP-TEE's memory and then the firmware's from Linux, as root, through `/dev/mem`:

```
# devmem 0xbc000000 32
[  317.133754] devmem[104]: unhandled signal 11 code 0x2 at 0x0000002ad3ca0e08 in busybox[18e08,2ad3c88000+b9000]
...
[  317.265932] status: 0000000200004020 badaddr: 0000000000000000 cause: 0000000000000005
Segmentation fault
# devmem 0x80100000 32
[  337.493831] devmem[106]: unhandled signal 11 code 0x2 at 0x0000002adad6fe08 in busybox[18e08,2adad57000+b9000]
...
[  337.626309] status: 0000000200004020 badaddr: 0000000000000000 cause: 0000000000000005
Segmentation fault
```

Both accesses are stopped by the PMP: the core raises a load access fault (cause 5), the firmware hands it to Linux, and Linux kills the process. The rest of the system keeps running.

## Status and what real hardware taught me

The stack boots on the Genesys 2 from the SD card to a Linux login, the OP-TEE driver probes, the OP-TEE example applications run, and the OP-TEE regression suite, `xtest`, passes.

Bringing the firmware up on the FPGA exposed things an emulator does not show:

- **PMP entries are a budget.** The core has 8 entries where emulators offer 16. The firmware now counts them at boot instead of assuming a number.
- **The time CSR is emulated.** CVA6 traps on reads of `time`; the firmware answers from the CLINT. Every timestamp in Linux and OP-TEE goes through that path.
- **Device registers have their own rules.** The CLINT of the 64-bit design stores the whole bus word on any write to its timer compare register. Programming it as two 32-bit halves, which is correct on other platforms, silently corrupted the deadline and stopped the system's timer about 86 seconds after reset. The registers are now written as the 64-bit registers they are.
- **Consoles are shared.** The firmware, OP-TEE, U-Boot and Linux all print to one UART, and Linux's early console writes through the SBI.

## What is next

- Completing the upstreaming of the RPMI TEE service group support into Linux: the OP-TEE driver transport over the SBI MPXY mailbox.
- Completing the upstreaming of the rest of the stack: the request-forward transport in OP-TEE OS, the CVA6 platform support in TF-RV, and the Linux and U-Boot board support.
- Following the RPMI TEE service group through ratification.
- Using the TEE on CVA6 for what it is for: secure storage, key management and attestation services on an open RISC-V platform.

OP-TEE on RISC-V started at NXP as an architecture port. With an open core, open firmware and a standard path between the two domains, it is now a complete, inspectable TEE stack, and I continue to maintain it upstream.

## Research paper

If you like this work and want to reference it in yours, please cite the research paper:

**[GATOR-V: Accelerating the RISC-V Confidential Computing Ecosystem With a Production-Grade TEE](https://ieeexplore.ieee.org/document/11282953/)**<br>
Marouene Boubakri and Belhassen Zouari<br>
*IEEE Access*, vol. 13, pp. 210892-210916, 2025. DOI: [10.1109/ACCESS.2025.3641293](https://doi.org/10.1109/ACCESS.2025.3641293)

*I work at NXP Semiconductors. This post is written in a personal capacity, and the views in it are my own.*
