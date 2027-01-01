---
slug: "embedded-linux-journey"
title: "My relationship with embedded Linux"
language: "en"
translationKey: "embedded-linux-journey"
publishedAt: "2026-12-17"
summary: "My journey from childhood electronics to embedded Linux products, Yocto, Buildroot, my home lab and advice for getting started."
tags: ["linux", "embedded-linux", "yocto", "buildroot"]
category: "Linux"
colorToken: "#1793d1"
---

In [[2026-11-linux-desktop-journey.en|From Windows to Omarchy]], I described how Linux became my daily operating system. At work, my relationship with Linux has developed through embedded systems.

Working with embedded systems taught me to build the operating system alongside the product. That changes the way I think about software, especially when I need to understand the hardware's limitations and keep the system running in the field for years.

## Before Linux, there was engineering

When I was about ten, I used to take apart almost anything I was given that had electronics inside. Toy cars, speakers, whatever I could get my hands on.

One of my favorite inventions from that time was a remote-controlled car with built-in sound. I had a small speaker that played music from a USB drive, so I took it apart and fitted its components into the car with the few resources I had.

That's how my interest in engineering began. I wanted to understand how devices worked and what I could build by combining the parts I had.

## My first professional experience

My first professional experience with embedded Linux came from working on industrial products. I learned a great deal there.

At the time, I worked with **i.MX 6** processors, specifically the i.MX 6Solo and i.MX 6DualLite, on Toradex modules. We built the Linux image with the **Yocto Project**, and for a long time our work consisted of maintaining an existing image.

When we started a new product line with container support, I had to build a new image with the team. Toradex was launching Torizon around that time, and we worked on adapting the system to the product's requirements.

Some of the topics I worked with included:

- The *BSP* (Board Support Package), the components and configuration needed to support the hardware.
- Kernel configuration and customization, including preemption and modules.
- *Device trees*, which describe the hardware to the kernel.
- OTA (Over-the-Air) software updates.
- Support for running applications in containers.

The [kernel documentation on Device Tree](https://docs.kernel.org/devicetree/usage-model.html) is a good reference for understanding how Linux gets information about a board's peripherals.

In another role, I worked on software for switches running a Linux image built with **Buildroot**. Although I worked mainly on the application, I needed to understand the system it ran on.

Today I work with embedded Linux and RTOS (real-time operating systems) across different applications.

## Desktop and embedded Linux

System startup helps illustrate the difference. Compare the boot process of an x86 PC using UEFI with an ARM device using U-Boot.

```mermaid
flowchart TB
    subgraph desktop["x86 desktop"]
        A["UEFI"] --> B["Bootloader"]
        B --> C["Linux kernel"]
        C --> D["Rootfs and init"]
        D --> E["Services and graphical session"]
    end
    subgraph embedded["Embedded ARM"]
        F["SoC boot ROM"] --> G["U-Boot"]
        G --> H["Linux kernel + Device Tree"]
        H --> I["Rootfs and init"]
        I --> J["Services and product application"]
    end
```

Both paths converge at the kernel and the initialization of userspace. The exact sequence depends on the platform and configuration.

When developing an embedded device, these decisions are part of the project from the beginning.

| Aspect | Desktop | Embedded product |
| --- | --- | --- |
| Hardware | Various models and peripherals | Hardware platform defined for the product |
| Resources | General-purpose use | CPU, memory and storage budgets |
| Boot | User session | Application availability |
| Updates | Distribution and packages | Field update and recovery strategy |
| Lifecycle | Evolution of the distribution | Product support period |
| Security | Protection of the user's environment | Protection of the device, interfaces and update process |

This compares typical cases. An industrial application, for example, may have very different requirements from a multimedia device.

I consider maintenance in the field one of the most important parts of this work. Before releasing an update, it's worth considering what happens if power fails during installation. How do you recover the device? How do you deliver security fixes throughout the product's lifetime?

## The tools

The **Yocto Project** and **Buildroot** are two tools worth learning. With Yocto, you organize configurations, recipes and layers to produce custom Linux images. [Buildroot](https://buildroot.org/downloads/manual/manual.html) automates the generation of the root filesystem, kernel, bootloader and cross-compilation toolchain, depending on your configuration.

I would start with the fundamentals that appear in both environments:

- *Cross-compilation*, generating executables for the device's architecture on the development machine.
- How the bootloader works and passes parameters to the kernel.
- Kernel configuration and driver loading.
- The structure of the *rootfs* (root filesystem), libraries and initialization process.
- Debugging interfaces such as the serial console and kernel logs.

[QEMU](https://www.qemu.org/) is also an option for studying part of this process before moving to a physical board. I have a public tool called [qemulab](https://github.com/JonathanTSilva/qemulab), which I mentioned in the desktop post.

## My lab at home

On the right side of my desk is the embedded lab I mentioned in [[2026-11-low-cost-homelab-setup.en|My 'almost' low-cost setup]].

I use a separate network card in my PC, connected to a five-port switch, to access the equipment on the bench. There are PLCs, industrial switches, development boards and kits, depending on what I'm working on at the time.

## Where to start

I recommend starting by building a small image with Buildroot. Choose a supported board or a virtual machine in QEMU and try these steps.

1. Generate the image and follow the boot process through the console.
2. Write a simple program, compile it for the target architecture and run it.
3. Include the program in the image and configure it to start automatically.
4. Change a kernel configuration setting and compare the result.
5. Repeat the process with Yocto and understand how recipes and layers organize the system build.

I also recommend the fourth edition of [[mastering-embedded-linux-development.en|Mastering Embedded Linux Development]] by Frank Vasquez and Chris Simmonds. It's a practical reference for anyone who wants to learn how to build, debug and deploy embedded Linux systems.

## Conclusion

My interest began with taking toys apart and trying to understand how they worked. Today, much of that interest lies in understanding how the components of a Linux system fit together so an application can run on its intended hardware.

If you want to get into the field, building an image and following the system from boot to the execution of your own application is a great place to start.
