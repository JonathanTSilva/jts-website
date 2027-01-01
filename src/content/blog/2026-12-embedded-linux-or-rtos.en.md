---
slug: "embedded-linux-or-rtos"
title: "Embedded Linux or RTOS: A small recipe to help me decide"
language: "en"
translationKey: "embedded-linux-or-rtos"
publishedAt: "2026-12-28"
summary: "A flowchart and a Python script for choosing between bare metal, an RTOS, embedded Linux and Linux with a microcontroller."
tags: ["linux", "embedded-linux"]
category: "Linux"
colorToken: "#1793d1"
---

## The first decision

In [[2026-12-embedded-linux-journey.en|My relationship with embedded Linux]], I wrote about maintaining a Yocto image for industrial products and working on software for switches that ran a Buildroot image. Today I work with both embedded Linux and real-time operating systems (**RTOS**).

At the start of a project, I want to know which architecture is worth prototyping. I use the product's hard requirements to narrow the options. Then I test the architecture I pick on the board I intend to use.

The idea for this recipe came from the first chapter of *Mastering Embedded Linux Programming*, third edition, by Frank Vasquez and Chris Simmonds. [Packt's chapter preview](https://www.packtpub.com/en-gb/product/mastering-embedded-linux-programming-9781789530384)

I also saw a post from a LinkedIn connection that used the MMU, RAM, storage and processor clock speed to guide the hardware choice. I lost the link. I liked the breakdown because it gives me a list of things to check on the board.

I'd add the product requirements before comparing boards. I want to know how quickly the control loop has to respond, which services need to run and what has to keep working when Linux reboots.

## The flowchart

I start with bare metal, then consider RTOS, embedded Linux and Linux with a microcontroller (MCU). When the product needs software that depends on Linux, I start with embedded Linux. If several options meet the requirements, I adjust the order based on what the team can maintain over the life of the product.

```mermaid
flowchart TB
    start["Write down the product requirements"] --> known{"Are the hard requirements defined?"}
    known -->|No| inconclusive["Inconclusive: identify what you still need to verify"]
    known -->|Yes| linux{"Does the product need software that depends on Linux?"}
    linux -->|No| all["Evaluate bare metal, RTOS, Linux, then Linux with an MCU"]
    linux -->|Yes| pair["Evaluate Linux, then Linux with an MCU"]
    linux -->|Unknown| inconclusive
    all --> fit{"Does the next option meet every hard requirement?"}
    pair --> fit
    fit -->|Yes| prototype["Build a prototype and measure on the target board"]
    fit -->|No or unknown| record["Record the reason or what you still need to verify"]
    record --> more{"Any options left?"}
    more -->|Yes| fit
    more -->|No| unknown{"Is any option still unverified?"}
    unknown -->|Yes| inconclusive
    unknown -->|No| redesign["Revisit the hardware or requirements"]
```

A hard requirement has an acceptance criterion. If an existing Linux service must ship unchanged, write down the service and its dependencies. If a control loop has a deadline, define the event that starts the clock, the result that stops it and what happens if the deadline is missed. The team's tools and programming language are preferences unless the product depends on them.

| Input | What I write down |
| --- | --- |
| Response time | Maximum time between the physical input and output, allowable jitter, load and the consequence of a missed deadline |
| Processing | Required throughput or acceptable processing time under the actual product workload |
| RAM and storage | RAM available to the software and space set aside for the image, updates and persistent data |
| Startup and power | Time from power-on or wake to the first useful action, and energy used over a representative duty cycle |
| Connectivity | Interfaces, protocols, throughput and functions that must keep working offline |
| Application | Required runtimes, libraries, drivers and services |
| Board support and lifetime | Board revision, board support package (BSP), update and recovery strategy, and who owns maintenance |

> If a requirement can rule out an option, write down the acceptance criterion before comparing boards.

## What I check for each option

### Response time and control

For a sensor with one job and a simple event loop, I'd start with bare metal. When several tasks need priorities, wait for events and have their own stacks, I'd try an RTOS. Zephyr, for example, has priority scheduling and a network stack with a sockets API. [Zephyr scheduling](https://docs.zephyrproject.org/latest/kernel/services/scheduling/index.html) · [Zephyr network stack](https://docs.zephyrproject.org/latest/services/connectivity/networking/net-stack-architecture.html)

If the product needs Linux and the control loop can run on the same processor, I'd measure with **PREEMPT_RT**. This configuration makes more of the kernel preemptible and moves most interrupt handling into threads. The `rtla timerlat` tool helps investigate latency at the timer interrupt handler and at the thread. To assess the loop, I'd also measure the time from physical input to output under load. [How PREEMPT_RT works](https://docs.kernel.org/core-api/real-time/theory.html) · [Timer latency measurement tool](https://docs.kernel.org/tools/rtla/rtla-timerlat-top.html)

If control has to continue through a Linux reboot, I'd consider moving the loop to an MCU and leaving the interface and networking on Linux. The MCU needs to own its inputs and outputs, handle stale commands and have a defined response when communication drops.

On one project, my team and I used U-Boot to assign different roles to the cores. On supported platforms, U-Boot can start a remote processor during boot, and Linux can also manage a remote core through `remoteproc`. If control has to survive a Linux reboot, I'd check what controls the reset and test what happens to the other core during the reboot. [Remote processors in U-Boot](https://docs.u-boot.org/en/latest/usage/cmd/rproc.html) · [Linux remote processor framework](https://docs.kernel.org/6.2/staging/remoteproc.html) · [AMD OpenAMP configurations](https://docs.amd.com/r/2024.1-English/ug1186-zynq-openamp-gsg/Components-in-OpenAMP)

### Processor, memory and storage

I check the **MMU** (memory management unit) once I know what the application needs. Linux runs on some targets without an MMU, with restrictions on memory mapping and process creation. Before shortlisting Linux on such a board, I'd check whether the application and its libraries work within those limits. [Linux kernel documentation on no-MMU support](https://docs.kernel.org/next/admin-guide/mm/nommu-mmap.html)

When I looked into installing OpenWrt on the [[2026-11-low-cost-homelab-setup.en|Xiaomi routers in my homelab]], one reference was the OpenWrt 21.02.0 announcement. It called for at least **8 MB of flash and 64 MB of RAM** to run that release's default image. [OpenWrt 21.02 release announcement](https://lists.openwrt.org/pipermail/openwrt-announce/2021-September/000021.html)

In a 2013 presentation, Bootlin showed a Buildroot configuration with BusyBox and a Linaro glibc toolchain. Its uncompressed root filesystem took up 3.1 MB. [Bootlin's Buildroot measurements](https://bootlin.com/pub/conferences/2013/elc/buildroot-showcase/buildroot-slides.pdf#page=1)

When sizing the processor, I'd take the clock speed from the datasheet. On the board, I'd measure throughput or response time with the product software under its expected workload. A CPU benchmark like CoreMark helps compare cores under the same test workload. [EEMBC CoreMark](https://www.eembc.org/coremark/)

On a headless gateway, I'd measure RAM with traffic flowing and services running. On a product with a display, I'd account for the display buffers and measure with the interface and the other services running together.

The partition plan sets aside space for each part of the system.

- Boot files and the root filesystem.
- The application, if it has its own partition.
- Logs and persistent data.
- Recovery, both slots for A/B updates and any space needed to stage an update. [RAUC update layouts](https://rauc.readthedocs.io/en/latest/scenarios.html)

### Board support

I also check whether the BSP supports the peripherals the product will use. On a Linux board, I check whether I can build and maintain the bootloader, kernel, device tree and drivers. I want to know who will handle fixes and how to recover the device if an update fails. [Yocto Project BSP guide](https://docs.yoctoproject.org/6.0/bsp-guide/bsp.html)

## Four products through the flowchart

These are prototype choices for hypothetical products.

| Product | First prototype | What could change the choice |
| --- | --- | --- |
| Battery-powered temperature logger with a timer and local storage | Bare metal. Wake, sample, write and return to low power. | Measure energy per cycle and check that a slow write still leaves enough time for the next sample. |
| Bench controller with a periodic control loop and a diagnostics task | RTOS. Give the loop priority and keep diagnostics off its response path. | Measure input to output under interrupt load with diagnostics running. |
| Network gateway that needs to run an existing Linux service | Embedded Linux. Keep the service and its dependencies. | Measure peak RAM and throughput during reconnects and test an interrupted update. |
| Test fixture with a Linux UI and data acquisition that must continue while Linux reboots | Linux with an MCU. The MCU handles acquisition and buffers samples across the outage. | Reboot Linux during acquisition and check sample continuity, buffer capacity and recovery of communication. |

## A Python script

Save this as `recipe.py` and run `python3 recipe.py`.

For each option, I enter whether it meets the requirements and why. The reason might be a measurement or a missing driver. If I still need evidence, I leave the option open. The first option that meets the requirements goes on the bench.

```python
def ask(question):
    while True:
        answer = input(f"{question} [yes/no/unknown] ").strip().lower()
        if answer in {"yes", "no", "unknown"}:
            return answer
        print("Enter yes, no or unknown.")


def choose():
    if ask("Are the hard requirements defined?") != "yes":
        print("Inconclusive. Write down the missing requirements.")
        return

    needs_linux = ask("Does the product need software that depends on Linux?")
    if needs_linux == "unknown":
        print("Inconclusive. Check the application dependencies.")
        return

    options = ["Embedded Linux", "Linux with an MCU"]
    if needs_linux == "no":
        options = ["Bare metal", "RTOS", *options]

    unresolved = []
    for option in options:
        result = ask(f"{option}: does it meet every hard requirement?")
        reason = ""
        while not reason:
            reason = input("What evidence do you have or still need? ").strip()
        print(f"{option}: {result}. {reason}")

        if result == "yes":
            print(f"Prototype {option} and measure it on the target board.")
            return
        if result == "unknown":
            unresolved.append(option)

    if unresolved:
        print("Inconclusive. Still to verify: " + ", ".join(unresolved) + ".")
    else:
        print("No option meets the requirements. Revisit the hardware or requirements.")


if __name__ == "__main__":
    choose()
```

## Conclusion

I measure on the target board when the choice depends on response time, startup time, power, resource headroom or behavior under failure. I use the board revision, image and peripherals planned for the product. In the test, I combine workloads that can overlap in operation. If there's a deadline, I record the longest delay I observed and the conditions that produced it.

To show that the system always meets a hard deadline under the expected conditions, I need a justified upper bound on response time. I also document how the product reacts if those conditions no longer hold. [Timing analysis survey by Wilhelm and coauthors](https://arcb.csc.ncsu.edu/~mueller/ftp/pub/mueller/papers/1257.pdf#page=2)

I write down why I chose the prototype and which result would send me back to the flowchart.
