---
title: "How many VM exits does it take to print Hello World on Apple silicon?"
description: "I gave my guest a serial port, one byte led to another and now it’s sitting at EL2 telling me it hasn’t got one."
date: 2026-12-18T23:37:11+05:30
draft: false
tags: ["hypervisor", "low-level", "systems-programming"]
---

**27.**

Well, it took me 27. I could have just printed `Hello World`, but then how would you know I was saying hello from inside the VM?

If you remember [Part 1](/series/hvf/01-first-vm/), the syndrome we got last time was `0x000000005a000007`.

Well, let's do something with it.

```text
syndrome    : 0x000000005a000007
  EC        : 0x16 (0x16 = HVC from AArch64)
  imm16     : 7
guest x0    : 42
guest pc    : 0x1000c
```

The `7` is the very same `7` we typed in `hvc #7`. Now then, where is our answer to the universe? In `x0`, of course. To print it I had to go snooping around in the guest's registers. Now suppose I want to print a string. How do I do a `printf` from inside the VM? We don't even have a C library in there.

## Let's give our VM a serial port

We are talking about serial ports, NVMe disks, displays and whatnot. There is a technique called memory-mapped I/O or MMIO for short. We assign addresses to the registers of a device. As far as the code in the guest is concerned, writing to one of these registers is a store to a memory address.

In QEMU's `virt` machine, [`qemu/hw/arm/virt.c`](https://github.com/qemu/qemu/blob/v11.1.2/hw/arm/virt.c#L202) defines the location for UART0.

```c {title="qemu/hw/arm/virt.c" hl_lines="1" linenos=true}
[VIRT_UART0] = { 0x09000000, 0x00001000 },
```

The first number is the base address and the second is the size in bytes. UART stands for Universal Asynchronous Receiver/Transmitter. For now I am quite happy with just the transmitter. We will borrow the address of its data register and use `putchar` on the Mac for the actual transmission.

So this time we will have our guest write a byte to the serial port instead of adding 1 to 41.

### The guest

Keep the [Makefile and entitlement from Part 1](/series/hvf/01-first-vm/#makefile-and-entitlement). You can also get them from the [Part 1 code](https://github.com/ixxard/AppleHypervizorExperiments/tree/part1). Leave `hello_hvf.c` alone. We will add three files in the same folder, `uart.c`, `vm.h` and, a little later, `el2.c`. Append the blocks with the same filename in the order they appear.

```c {title="uart.c" hl_lines="10-14"}
#include "vm.h"

extern const unsigned char guest_start[], guest_end[];
__asm__(
    ".text\n"
    ".p2align 2\n"
    ".globl _guest_start\n"
    "_guest_start:\n"
    "    adr  x1, 3f\n"              /* x1 = address of the string at label 3 */
    "    mov  x2, #0x9000000\n"      /* x2 = address of the serial port */
    "1:  ldrb w3, [x1], #1\n"        /* w3 = *x1++ */
    "    cbz  w3, 2f\n"              /* stop at the terminating zero */
    "    strb w3, [x2]\n"            /* write one byte to the serial port */
    "    b    1b\n"
    "2:  hvc  #0\n"                  /* tell the host we are done */
    "3:  .asciz \"Hello from inside the VM!\\n\"\n"
    ".globl _guest_end\n"
    "_guest_end:\n"
);
```

For our fellow devs who work with floating point numbers, that `3f` probably looks a little funny. Well, `3` here is a label. The `f` in `3f` and `2f` means look forward for that numbered label and the `b` in `1b` means look backwards. `adr` works relative to the program counter. This comes in quite handy since we are copying these bytes from our Mac executable to an entirely different address inside the guest.

Let's follow the first character, `H`. `ldrb` loads the byte `0x48` into `w3` and increments `x1`. `w3` is the lower 32 bits of `x3`. `cbz` branches if the value is zero. Our `H` survives that ordeal and we get to `strb`, store byte.

Now when we have the guest touch `0x09000000`, what have we mapped there? Nothing. We only mapped our guest RAM in Part 1.

### The same old mmap

We can move the code common to both programs into `vm.h`. Each program creates one VM and one vCPU. `hv_vm_create` stays in `main` for a reason we'll get to shortly.

```c {title="vm.h"}
#pragma once
#include <Hypervisor/Hypervisor.h>
#include <inttypes.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/mman.h>
#include <unistd.h>

#define CHECK(expr) do { \
    hv_return_t result_ = (expr); \
    if (result_ != HV_SUCCESS) { \
        fprintf(stderr, "%s failed: 0x%08x\n", #expr, (unsigned)result_); \
        exit(1); \
    } \
} while (0)

#define GUEST_RAM_BASE   0x10000
#define CPSR_EL1H_MASKED 0x3c5
#define CPSR_EL2H_MASKED 0x3c9
#define EC_HVC64          0x16
#define EC_DATA_ABORT_LOW 0x24

static void *ram;
static size_t page;
static hv_vcpu_t vcpu;
static hv_vcpu_exit_t *exit_info;

static void setup(const unsigned char *start, size_t size,
                  hv_vcpu_config_t config, uint64_t cpsr)
{
    page = (size_t)getpagesize();
    if (size > page) {
        fprintf(stderr, "Guest does not fit in one page\n");
        exit(1);
    }
    ram = mmap(NULL, page, PROT_READ | PROT_WRITE,
               MAP_ANON | MAP_PRIVATE, -1, 0);
    if (ram == MAP_FAILED) {
        perror("mmap");
        exit(1);
    }
    memcpy(ram, start, size);
    CHECK(hv_vm_map(ram, GUEST_RAM_BASE, page,
                    HV_MEMORY_READ | HV_MEMORY_WRITE | HV_MEMORY_EXEC));
    CHECK(hv_vcpu_create(&vcpu, &exit_info, config));
    CHECK(hv_vcpu_set_reg(vcpu, HV_REG_PC, GUEST_RAM_BASE));
    CHECK(hv_vcpu_set_reg(vcpu, HV_REG_CPSR, cpsr));
}

static uint64_t reg(hv_reg_t id)
{
    uint64_t value;
    CHECK(hv_vcpu_get_reg(vcpu, id, &value));
    return value;
}

static void cleanup(void)
{
    CHECK(hv_vcpu_destroy(vcpu));
    CHECK(hv_vm_unmap(GUEST_RAM_BASE, page));
    CHECK(hv_vm_destroy());
    munmap(ram, page);
}
```

`mmap` will get us a page in our process. `hv_vm_map` tells the hypervisor which guest address that page backs. In our little VM the guest has its own address translation turned off. The address it gives us is the intermediate physical address, IPA for short. The next translation, called stage 2, is what gets us from that address to the memory backing the guest.

`ldrb` reads from the string we copied into that page. `strb` writes well outside it. The latter faults and `hv_vcpu_run` returns to us. This is where our virtual machine monitor, or VMM, gets to play hardware. In this case the VMM is the little C program we are writing.

## The syndrome, here we go again

First check `exit_info->reason`. If it is `HV_EXIT_REASON_EXCEPTION`, we can look at the [exception information](https://developer.apple.com/documentation/hypervisor/hv_vcpu_exit_exception_t). For this access we want two things, `physical_address` and `syndrome`. On my Mac, for the very first `strb`, I got

```text
[host] first store, ipa=0x9000000, syndrome=0x93030046
```

The high bits 31 to 26 of this 32-bit value are EC (Exception Class). Bit 25 is IL (Instruction Length), where 1 means a 32-bit instruction here. The low 25 bits are the ISS (not that ISS, it's the Instruction Specific Syndrome field of the ESR).

Take `(0x93030046 >> 26) & 0x3f`. We get `0x24`. `EC_DATA_ABORT_LOW` is the exception class of a data access that faulted at a lower exception level, the guest's, from our point of view.

If we used the code from Part 1 as is, it would happily print `imm16 = 70`. Where did we write 70 in our assembly? Nowhere. `0x46` happens to be 70. **We need the exception class before we can make sense of the ISS.**

You can find the [ISS fields for a data abort in the Linux kernel](https://github.com/torvalds/linux/blob/6320ee84a35854bb5d2af67975857ffad33b4b23/arch/arm64/include/asm/esr.h#L147-L161).

{{< reg name="0x93030046" title="The first store" width="32" >}}
31:26 | EC  | `0x24`, data abort from a lower exception level
25    | IL  | `1`, four-byte instruction
24    | ISV | `1`, we can use the access size and register fields
23:22 | SAS | `0`, access size in bytes is `1 << 0`, i.e. one byte
20:16 | SRT | `3`, register number 3
15    | SF  | `0`, the 32-bit view of that register, `w3`
6     | WnR | `1`, a write
5:0   | DFSC | `0x06`, translation fault at level 2
{{< /reg >}}

DFSC is the Data Fault Status Code. That last level 2 is a level in a page table. We are still running our guest at EL1. And while the instruction is four bytes long, the character it writes occupies all of one byte.

Try extracting SRT by hand. Shift `0x93030046` right by 16 and you have `0x9303`. We need those five bits, enough to represent register numbers 0 through 31. AND that with `0x1f` and we are left with 3 already. We can do this because bit 24, the ISV (Instruction Syndrome Valid), is set.

So do we have to fetch and decode the instruction ourselves? For this particular `strb`, the hardware has done enough of it for us. We know where the byte was headed and we know where to get it. We still have to read `x3` to find out that the byte was `H`.

### A serial port in a few lines of C

We also need to make sure that the place our guest is writing to is the address we picked for UART0, because we don't really know what the guest could do. We do just a byte write to that one address. Append this to `uart.c`.

```c {title="uart.c"}
#define UART_DATA 0x09000000

static bool handle_mmio(uint64_t esr, uint64_t ipa)
{
    if (ipa != UART_DATA || !((esr >> 6) & 1)) {
        fprintf(stderr, "Unhandled access at 0x%" PRIx64 "\n", ipa);
        return false;
    }
    if (!((esr >> 24) & 1)) {
        fprintf(stderr, "[host] access at 0x%" PRIx64
                " has ISV=0 (syndrome 0x%" PRIx64 "): can't emulate it\n",
                ipa, esr);
        return false;
    }

    unsigned sas = (esr >> 22) & 3;
    unsigned srt = (esr >> 16) & 0x1f;
    if (sas != 0) {
        fprintf(stderr, "Expected a byte write\n");
        return false;
    }

    /* Register 31 in this store means the zero register. */
    uint64_t value = srt == 31 ? 0 : reg((hv_reg_t)(HV_REG_X0 + srt));
    if (putchar((int)(value & 0xff)) == EOF)
        return false;
    CHECK(hv_vcpu_set_reg(vcpu, HV_REG_PC, reg(HV_REG_PC) + 4));
    return true;
}
```

Why the `+ 4`? In Part 1, `hvc #7` was at `0x10008` and the PC we printed was `0x1000c`. It was already pointing at the next instruction. This time the faulting instruction is at `0x10010`. When the data abort gets to us, the PC still points at that `strb`.

We have printed the character on behalf of the guest. If we go back to the same instruction, we will print `H`, then another `H`, then another `H`. Well, so much for Hello World.

### Back to the guest

We now have to go back and forth between the host and the guest. Our one call to `hv_vcpu_run` has turned into a loop. We create the vCPU once. Every trip around the loop resumes the same vCPU, with `x1` already pointing at the next character. I've picked `hvc #0` to mean we are done. Finish `uart.c` with this.

```c {title="uart.c"}
int main(void)
{
    CHECK(hv_vm_create(NULL));
    setup(guest_start, (size_t)(guest_end - guest_start),
          NULL, CPSR_EL1H_MASKED);

    int status = 1;
    for (unsigned exits = 1; ; ++exits) {
        CHECK(hv_vcpu_run(vcpu));
        if (exit_info->reason != HV_EXIT_REASON_EXCEPTION) {
            fprintf(stderr, "Unexpected exit %u\n", (unsigned)exit_info->reason);
            break;
        }
        uint64_t esr = exit_info->exception.syndrome;
        unsigned ec = (esr >> 26) & 0x3f;
        if (ec == EC_HVC64 && (esr & 0xffff) == 0) {
            printf("[host] guest finished after %u exits\n", exits);
            status = 0;
            break;
        }
        if (ec != EC_DATA_ABORT_LOW) {
            fprintf(stderr, "Unexpected syndrome 0x%" PRIx64 "\n", esr);
            break;
        }
        uint64_t ipa = exit_info->exception.physical_address;
        if (exits == 1)
            fprintf(stderr, "[host] first store, ipa=0x%" PRIx64
                    ", syndrome=0x%" PRIx64 "\n", ipa, esr);
        if (!handle_mmio(esr, ipa))
            break;
    }
    cleanup();
    return status;
}
```

The `%: %.c entitlements.plist` rule in our Makefile comes in handy now. `make uart` compiles `uart.c` and signs the executable. I am using `-B` so it recompiles even if the only file I touched was `vm.h`.

```console
$ make -B uart
$ ./uart
[host] first store, ipa=0x9000000, syndrome=0x93030046
Hello from inside the VM!
[host] guest finished after 27 exits
```

There you go, 27. I had to go about printing all 25 characters of `Hello from inside the VM!` one byte at a time, the newline took another exit and then I had to come out of the VM once more to tell you I was done, `hvc #0`.

What about the terminating zero? Have a look at where `cbz` lands. Now replace just `Hello from inside the VM!` with `Hello World`, leave the newline alone and run it again. I get 13. Apparently I could have saved myself 14 exits by keeping my whereabouts to myself.

## Adding zero and breaking everything

Change just one instruction in `uart.c`.

```diff
-    "    strb w3, [x2]\n"
+    "    strb w3, [x2], #0\n"
```

```console
$ make -B uart
$ ./uart
[host] first store, ipa=0x9000000, syndrome=0x92000046
[host] access at 0x9000000 has ISV=0 (syndrome 0x92000046): can't emulate it
```

The second form writes a byte and updates the base register afterwards. Updates it by how much? Zero. Same character, same address. The encoding, however, has changed.

```text
strb w3, [x2]       0x93030046   ISV=1   SAS=0   SRT=3   WnR=1
strb w3, [x2], #0   0x92000046   ISV=0   SAS=?   SRT=?   WnR=1
```

I can still tell that it was a write. I can't take those zeroes in SRT and go read `x0`. We would need to get the instruction from guest memory and account for what it does to the base register as well. A full-fledged VMM also has to find the instruction when the guest has enabled its own page tables. For this little program we give up and exit with an error. Put the old `strb` back before going ahead.

## Devices and going into EL2

What has all this got to do with nested virtualization? In Part 1 our guest called `hvc` and our Mac program got control. Suppose now that Windows is running under Hyper-V inside our VM. When the Windows kernel makes a hypervisor call, I would much rather have Hyper-V answer it. We need somewhere to run Hyper-V.

Recall that EL stands for Exception Level. The Windows kernel runs at EL1. We want Hyper-V at EL2 so that it can take exceptions from EL1 and manage the memory that Windows sees. Hyper-V can then give a second Windows kernel, the one inside Sandbox, its own view of memory. Both kernels run at EL1. Nesting a VM doesn't mean we keep adding one to the exception level.

Remember this line from Part 1?

> Later on I guess we will need to specify our configuration.

Well, later on is now. The VM we created with `hv_vm_create(NULL)` was good enough to run code at EL1. We want our guest to be able to run its own hypervisor at EL2.

Apple added the [EL2 support query](https://developer.apple.com/documentation/hypervisor/hv_vm_config_get_el2_supported%28_%3A%29) and the [switch to enable it](https://developer.apple.com/documentation/hypervisor/hv_vm_config_set_el2_enabled%28_%3A_%3A%29) in macOS 15. Use an Apple silicon Mac and an SDK with those calls. I'm using my M4 Pro. We will ask the framework what the machine can do.

### O guest, where art thou?

Create `el2.c`. `mrs` reads a system register into a general purpose register. I'll keep the answers in `x1` through `x4` so the host can get at them just like we did with `x0` in Part 1.

```c {title="el2.c"}
#include "vm.h"

extern const unsigned char guest_start[], guest_end[];
__asm__(
    ".text\n"
    ".p2align 2\n"
    ".globl _guest_start\n"
    "_guest_start:\n"
    "    mov  x4, #0\n"
    "    mrs  x1, CurrentEL\n"
    "    mrs  x2, ID_AA64PFR0_EL1\n"
    "    mrs  x3, ID_AA64MMFR1_EL1\n"
    "    cmp  x1, #8\n"
    "    b.ne 1f\n"
    "    mrs  x4, HCR_EL2\n"
    "1:  mov  x9, #0x200000\n"
    "    str  xzr, [x9]\n"
    ".globl _guest_end\n"
    "_guest_end:\n"
);

static unsigned field(uint64_t value, unsigned shift)
{
    return (unsigned)((value >> shift) & 0xf);
}

static void print_pfr0(const char *who, uint64_t value)
{
    printf("%s ID_AA64PFR0_EL1 = 0x%016" PRIx64
           "  EL0=%u EL1=%u EL2=%u EL3=%u GIC=%u\n", who, value,
           field(value, 0), field(value, 4), field(value, 8),
           field(value, 12), field(value, 24));
}
```

Why compare with 8 if we want EL2? `CurrentEL` encodes the exception level in bits 3 and 2. `1 << 2` gives us 4 and `2 << 2` gives us 8. We only attempt to read the Hypervisor Configuration Register, `HCR_EL2`, in the latter case.

Notice the conspicuous absence of our trusty `hvc`. At EL2 a hypervisor call can land in the guest's own exception vector, the address where its exception handler is supposed to be. We have installed precisely zero exception handlers in this guest. So I picked another unmapped address, `0x200000`, and wrote zero to it using `xzr`. The very thing that stopped us printing the first character now gives us a way back to the host. We will check that we got the exit we were expecting.

### Host work

There are two things to set for the host. First, enable EL2 on the VM configuration **before** creating the VM. Then tell the virtual CPU where to start. The low four bits of our initial processor state change from `0101` (EL1h) to `1001` (EL2h). The `h` here means we select the stack pointer belonging to that level. Keeping the interrupt masks from Part 1 gives us `0x3c5` and `0x3c9` respectively.

I also want to know what Hypervisor.framework tells us about this CPU before it has executed a single instruction. For that we have [`hv_vcpu_config_get_feature_reg`](https://developer.apple.com/documentation/hypervisor/hv_vcpu_config_get_feature_reg%28_%3A_%3A_%3A%29). Pass the same vCPU configuration to `setup`. Append the following to `el2.c`.

```c {title="el2.c"}
int main(int argc, char **argv)
{
    bool want_el2 = argc == 1;
    if (!want_el2 && (argc != 2 || strcmp(argv[1], "--el1") != 0)) {
        fprintf(stderr, "Usage: %s [--el1]\n", argv[0]);
        return 2;
    }

    bool supported = false;
    CHECK(hv_vm_config_get_el2_supported(&supported));
    printf("host: EL2 for guests supported = %s\n", supported ? "yes" : "no");
    if (want_el2 && !supported)
        return 1;

    hv_vm_config_t vm = hv_vm_config_create();
    if (want_el2)
        CHECK(hv_vm_config_set_el2_enabled(vm, true));
    CHECK(hv_vm_create(vm));

    hv_vcpu_config_t cpu = hv_vcpu_config_create();
    uint64_t pfr0;
    CHECK(hv_vcpu_config_get_feature_reg(
        cpu, HV_FEATURE_REG_ID_AA64PFR0_EL1, &pfr0));
    setup(guest_start, (size_t)(guest_end - guest_start), cpu,
          want_el2 ? CPSR_EL2H_MASKED : CPSR_EL1H_MASKED);

    CHECK(hv_vcpu_run(vcpu));
    int status = 1;
    if (exit_info->reason == HV_EXIT_REASON_EXCEPTION &&
        ((exit_info->exception.syndrome >> 26) & 0x3f) == EC_DATA_ABORT_LOW &&
        exit_info->exception.physical_address == 0x200000) {
        uint64_t current = reg(HV_REG_X1);
        printf("guest: CurrentEL = 0x%" PRIx64 " -> EL%" PRIu64 "\n",
               current, (current >> 2) & 3);
        print_pfr0("guest:", reg(HV_REG_X2));
        print_pfr0("query:", pfr0);
        uint64_t mmfr1 = reg(HV_REG_X3);
        printf("guest: ID_AA64MMFR1_EL1 = 0x%016" PRIx64 "  VH=%u\n",
               mmfr1, field(mmfr1, 8));
        if (current == 8)
            printf("guest: HCR_EL2 = 0x%016" PRIx64 "\n", reg(HV_REG_X4));
        status = current == (want_el2 ? 8 : 4) ? 0 : 1;
    } else {
        fprintf(stderr, "Expected a data abort at 0x200000\n");
    }
    cleanup();
    os_release(cpu);
    os_release(vm);
    return status;
}
```

`HV_SUCCESS` from the support query means the query succeeded. We still have to look at `supported`. If the answer is `no`, you can run the EL1 half of this experiment.

### I am at EL2. Am I?

Same executable, same guest instructions, two runs.

```console
$ make -B el2
$ ./el2 --el1
host: EL2 for guests supported = yes
guest: CurrentEL = 0x4 -> EL1
guest: ID_AA64PFR0_EL1 = 0x1101000010110011  EL0=1 EL1=1 EL2=0 EL3=0 GIC=0
query: ID_AA64PFR0_EL1 = 0x1101000010110011  EL0=1 EL1=1 EL2=0 EL3=0 GIC=0
guest: ID_AA64MMFR1_EL1 = 0x0000100011312000  VH=0
$ ./el2
host: EL2 for guests supported = yes
guest: CurrentEL = 0x8 -> EL2
guest: ID_AA64PFR0_EL1 = 0x1101000010110011  EL0=1 EL1=1 EL2=0 EL3=0 GIC=0
query: ID_AA64PFR0_EL1 = 0x1101000010110011  EL0=1 EL1=1 EL2=0 EL3=0 GIC=0
guest: ID_AA64MMFR1_EL1 = 0x0000100011312000  VH=0
guest: HCR_EL2 = 0x0000000080000000
```

Have a look at the second run. `CurrentEL` says I am at EL2. I even managed to read `HCR_EL2`. Now look at the line just below `CurrentEL`. `EL2=0`. Oh well.

`ID_AA64PFR0_EL1` is a processor feature register. In its [EL2 field](https://github.com/torvalds/linux/blob/6320ee84a35854bb5d2af67975857ffad33b4b23/arch/arm64/tools/sysreg#L1273-L1286), bits 11 to 8, zero means EL2 is absent. Take the last four hex digits, `0011`. Reading from the right, there is a 1 each for EL0 and EL1, followed by a 0 each for EL2 and EL3. The host-side query agrees with the guest's `mrs`.

Each hexadecimal digit occupies four bits. That's why `field` uses a mask of `0xf` and `print_pfr0` shifts by 0, 4, 8 and 12. The jump to 24 is for the Generic Interrupt Controller (GIC) CPU interface. We haven't set up an interrupt controller in this VM.

`CurrentEL` answers *where am I executing?* The feature register answers *what levels does this virtual processor advertise?* In this experiment I can execute at a level that the CPU description leaves out. Check both on your Mac. These values are observations on mine.

While we are at it, `ID_AA64MMFR1_EL1` has a field called [`VH`](https://github.com/torvalds/linux/blob/6320ee84a35854bb5d2af67975857ffad33b4b23/arch/arm64/tools/sysreg#L2278-L2281), also at bits 11 to 8. It advertises the Virtualization Host Extensions, which allow an OS kernel to run at EL2 with a register layout familiar to a kernel running at EL1. Here `VH` is zero. Bit 34 of `HCR_EL2`, `E2H`, which selects that host behaviour, is clear as well. The lone set bit, 31, is `RW`, selecting AArch64 for EL1.

## Where does QEMU come in?

I started out wanting to run Windows Sandbox on my Mac. So far I have managed to print a string and get a CPU to disagree with itself. I have no intention of writing an NVMe controller next.

Open [`target/arm/hvf/hvf.c` in QEMU](https://github.com/qemu/qemu/blob/v11.1.2/target/arm/hvf/hvf.c#L2595-L2635). Search for `hv_vcpu_run`. Follow the return into `hvf_handle_vmexit`, then [`hvf_handle_exception`](https://github.com/qemu/qemu/blob/v11.1.2/target/arm/hvf/hvf.c#L2389-L2410) and look for `EC_DATAABORT`. There are our old friends `ISV`, `SAS`, `SRT` and `WNR`. Where we had `putchar`, QEMU can look up the device to which the address belongs.

This gives us a much more interesting place to start. Let's get Windows running on that board first. When we ask Windows to start Hyper-V, what will its loader make of `EL2=0`? Let's find out in the next part!
