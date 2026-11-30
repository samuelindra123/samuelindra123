<div align="center">

# SAMUEL INDRA BASTIAN

**EMBEDDED FIRMWARE / ELECTRONICS / SYSTEMS PROGRAMMING**

<img src="https://img.shields.io/badge/FOCUS-C%2B%2B%20%2F%20FIRMWARE-DC3654?style=for-the-badge&labelColor=161b22" alt="Firmware focus"/>
<img src="https://img.shields.io/badge/SYSTEMS-RUST%20%2F%20LINUX-30363d?style=for-the-badge&logo=linux&logoColor=white" alt="Linux systems"/>
<img src="https://img.shields.io/badge/RESEARCH-NATIVE%20AI-30363d?style=for-the-badge" alt="Native AI research"/>

*Engineering across the boundary between hardware and software.*

[Portfolio](https://samuelindrabastian.my.id) · [LinkedIn](https://www.linkedin.com/in/samuelindrabastian) · [Email](mailto:mesakzitumpul@gmail.com)

</div>

---

## 01 / Engineering profile

I am an Indonesian industrial electronics student and independent developer pursuing the intersection of **embedded firmware, electronic hardware, operating systems and native compute infrastructure**.

My current priority is modern C++ for microcontrollers: understanding what code does at the electrical, peripheral and memory levels, rather than treating hardware as an abstraction. Alongside that, I develop experimental Rust systems software and investigate resource-efficient machine learning infrastructure through the XYNOOS projects.

I am interested in building systems that remain understandable under failure, operate within real hardware constraints and can be evaluated through reproducible experiments.

> **Understand the hardware. Make behavior explicit. Measure before optimizing.**

## 02 / Technical direction

| Domain | Focus |
| :--- | :--- |
| **Embedded firmware** | C++17, microcontroller peripherals, state machines, timing, communication protocols |
| **Electronics engineering** | Schematic interpretation, PCB design, component selection, power electronics, fault diagnosis |
| **Linux systems** | Userspace resource management, memory pressure, compression, observability, process behavior |
| **Native AI infrastructure** | Tensor computation, automatic differentiation, Transformer architecture, numerical validation |
| **Long-term research** | Kernel internals, device drivers, computer architecture and hardware-aware computing |

## 03 / Current learning and research

**Primary track — C++ for embedded systems**

- Working through functions, scope, object lifetime, arrays, pointers, references and memory semantics after completing core control flow and loops.
- Progressing toward modern C++ abstractions, fixed-width integers, bit manipulation and predictable resource management.
- Target platforms: ESP32, STM32 and AVR/ATmega, including the Arduino ecosystem.
- Planned hardware exercises: GPIO, PWM, ADC, UART, I²C, SPI, timers, interrupts and board bring-up.

**Parallel track — Electronics**

- Circuit analysis, reading datasheets, PCB assembly, soldering and systematic troubleshooting.
- Power conversion, MOSFET switching, protection circuits and schematic-to-PCB workflows.
- Connecting electrical measurements to firmware behavior.

**Future specialization — Systems programming**

- Dedicated C study for kernel and driver development after the embedded C++ foundation.
- Linux memory management, scheduling, synchronization, device interfaces and low-level debugging.

## 04 / Selected engineering projects

### [XYNOOS HyperCore](https://github.com/samuelindra123/xynoos-hypercore)
**Rust · Linux · Resource management · Experimental developer preview**

An experimental Linux-native systems project exploring resource telemetry, cooperative memory management, policy simulation and resource efficiency on constrained hardware.

- Resource-aware architecture with bounded experiments and recorded evidence.
- Emphasis on safety, observability, reproducible qualification, packaging and rollback.
- Long-term direction: adaptive userspace optimization with hardware-aware policies.

**Status:** Implemented experimental software, not a production optimizer. Desktop-wide performance gains and universal compatibility are not established.

[Source & architecture](https://github.com/samuelindra123/xynoos-hypercore) · [Releases](https://github.com/samuelindra123/xynoos-hypercore/releases)

### [XYNOOS Cyber-Model](https://github.com/samuelindra123/xynoos-cyber-model)
**Rust · Python · Native ML infrastructure · Research**

An independent CPU-first research project investigating native language-model engineering for Linux, operating systems, defensive cybersecurity and low-level computing.

- Safe Rust tensor computation and reverse-mode automatic differentiation.
- Reference decoder-only Transformer and tokenizer implementation.
- Independent numerical checks and reproducible research workflows.

**Status:** Early-stage research infrastructure. No trained language model or validated domain capability is claimed.

[Source & research roadmap](https://github.com/samuelindra123/xynoos-cyber-model)

### Embedded LED Panel Controller
**ESP32 · P5 LED matrix · Embedded networking**

An embedded electronics project integrating display control with a local configuration interface, wireless connectivity and offline operation. The engineering focus is firmware behavior, hardware integration and recovery paths. Full hardware qualification remains pending.

### [Hardware Recovery Suite](https://github.com/samuelindra123/hardware-recovery-suite)
**Embedded diagnostics · Mobile hardware · Technical documentation**

A collection of hardware troubleshooting and device recovery case studies, including mobile SoC diagnostics and headless device repurposing. Documented investigations and proposed repairs are distinguished from completed physical verification.

### Additional software engineering

| Project | Engineering area |
| :--- | :--- |
| [XYNOOS Relay](https://github.com/samuelindra123/xynoosrelay) | Messaging architecture, Go API, PostgreSQL, Next.js |
| [XYNOOS Finance](https://github.com/samuelindra123/xynoosfinance) | Personal finance application development |
| [XYNOOS IoT](https://github.com/samuelindra123/xynoosiot) | IoT application exploration |

## 05 / From silicon to software

```mermaid
flowchart TD
    A["Electronic hardware / Power / Signals"] --> B["MCU / Registers / Peripherals"]
    B --> C["C++ firmware / State machines / Protocols"]
    C --> D["Device interfaces / Telemetry"]
    D --> E["Linux userspace / Rust systems"]
    E --> F["Resource policy / Native computation"]
    F --> G["Measurement / Testing / Qualification"]
    G -. Feedback .-> A
    classDef base fill:#161b22,stroke:#57606a,color:#ffffff
    classDef accent fill:#491b2a,stroke:#dc3654,color:#ffffff
    class A,B,D,E,F base
    class C,G accent
```

<sub>A map of my engineering interests, not a claim that every layer has already been implemented in one product.</sub>

## 06 / Technical toolkit

<div align="center">

**Primary development**

<img src="https://skillicons.dev/icons?i=cpp,rust,linux,git,github,githubactions,vscode&theme=dark" alt="C++, Rust, Linux, Git, GitHub, GitHub Actions, VS Code"/>

**Embedded platforms and supporting software**

<img src="https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32"/>
<img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&logo=stmicroelectronics&logoColor=white" alt="STM32"/>
<img src="https://img.shields.io/badge/AVR%20%2F%20ATmega-30363d?style=flat-square" alt="AVR"/>
<img src="https://img.shields.io/badge/EasyEDA-1765F6?style=flat-square" alt="EasyEDA"/>
<img src="https://img.shields.io/badge/GCC%20%2F%20GDB-30363d?style=flat-square" alt="GCC and GDB"/>

<img src="https://skillicons.dev/icons?i=c,arduino,python,go,ts,nodejs,postgres&theme=dark" alt="C, Arduino, Python, Go, TypeScript, Node.js, PostgreSQL"/>

</div>

<sub>Includes technologies used in projects and technologies under active study; not a claim of equal proficiency.</sub>

## 07 / Engineering principles

| Principle | Practice |
| :--- | :--- |
| **Correctness first** | Explicit contracts, bounded behavior, validation and independent checks |
| **Hardware awareness** | Respect memory, timing, electrical and thermal constraints |
| **Evidence over assumptions** | Benchmark, inspect logs and separate hypotheses from verified results |
| **Safe integration** | Prefer reversible changes, least privilege and clear failure paths |
| **Reproducibility** | Version control, automated CI, documented experiments and traceable changes |
| **Maintainability** | Modular architecture, understandable code and disciplined releases |

## 08 / GitHub activity

<div align="center">
<img src="https://github-readme-stats.vercel.app/api?username=samuelindra123&show_icons=true&hide_border=true&bg_color=0d1117&title_color=ff526c&icon_color=ff526c&text_color=c9d1d9" height="160" alt="GitHub activity"/>
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=samuelindra123&layout=compact&hide_border=true&bg_color=0d1117&title_color=ff526c&text_color=c9d1d9" height="160" alt="Public repository language distribution"/>
</div>

<sub>External activity cards may be temporarily unavailable. Language distribution is not a measure of proficiency.</sub>

---

<div align="center">

**Build close to the hardware. Think across the system. Validate with evidence.**

[Website](https://samuelindrabastian.my.id) · [GitHub](https://github.com/samuelindra123) · [LinkedIn](https://www.linkedin.com/in/samuelindrabastian)

</div>
