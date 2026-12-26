# E1_OS — Requirements Specification

> **Status:** Draft v0.0.4
>
> **Document Principle:** This specification defines what E1_OS must achieve and the quality constraints it must satisfy. Technology choices are recorded as project constraints, not implementation designs.

## 1. What is E1_OS?

E1_OS is a minimalistic, monolithic operating system developed from scratch using Rust.

Designed without a graphical user interface (GUI), E1_OS provides a command-line environment focused on fundamental operating system capabilities.

Its scope includes kernel development, bare-metal hardware management, memory management, multitasking, process scheduling, file system operations, and command-line interaction.

The project aims to provide a functional operating system while serving as a practical exploration of operating system architecture and low-level systems engineering.

## 2. Project Scope

### 2.1 Primary Focus

The primary focus of E1_OS is the development of its **kernel**, which serves as the core component of the operating system.

Development efforts will prioritize memory management, interrupt handling, process scheduling, multitasking, hardware interaction, and kernel-level system services.

### 2.2 In-Scope Components

| Component | Scope |
|---|---|
| Kernel | Primary development focus |
| Memory Management | Included |
| Interrupt Handling | Included |
| Process Scheduling | Included |
| Multitasking | Included |
| Hardware Interaction | Included |
| File System | Included |
| CLI | Included |
| User Space | Included |

### 2.3 Out-of-Scope Components

| Component | Decision |
|---|---|
| Custom Bootloader | Deferred |
| Graphical User Interface | Excluded |
| SMP / Multi-core Support | Deferred |
| Networking Stack | Deferred |
| USB Support | Deferred |

### 2.4 Project Boundaries

- User interaction is limited to a command-line interface (CLI). No graphical user interface (GUI) is included.
- Components marked as *Deferred* or *Excluded* in Section 2.3 are not required within the current project scope.

## 3. Development Methodology

E1_OS follows an **Incremental Development** approach, supported by **Test-Driven Development (TDD)** wherever applicable.

- **Incremental Development:** The system is developed through small, verifiable increments. Each increment builds upon previously established functionality, maintaining a working and bootable system whenever technically feasible.
- **Test-Driven Development:** Tests are written before implementation whenever practical. Development follows the Red → Green → Refactor cycle.
- **Testing Strategy:** Testing includes unit testing, integration testing, and emulator-based testing. Hardware-dependent functionality is validated in its relevant execution environment.

The development process prioritizes correctness, incremental verification, and maintainability.

## 4. Functional Requirements

 | ID | Functional Requirement |
 |---|---|
 | FR-01 | The kernel shall validate the boot information required for safe system initialization. |
 

## 5. Non-Functional Requirements

| ID | Non-Functional Requirement |
|---|---|
| NFR-01 | The kernel shall reclaim process-owned memory resources after process termination. |
