# E1_OS — Requirements Specification

> **Status:** Draft v0.0.1
>
> **Document Principle:** This specification defines what E1_OS must achieve and the quality constraints it must satisfy, not how its components are implemented.

## 1. What is E1_OS?

E1_OS is a minimalistic, lightweight, monolithic operating system developed from scratch using Rust.

Designed without a graphical user interface (GUI), E1_OS provides a command-line-based environment focused on fundamental operating system capabilities.

Its core scope includes bare-metal hardware management, memory management, multitasking and process scheduling, file system operations, and a custom bootloader.

The project aims to provide a functional and extensible operating system while serving as a practical exploration of operating system architecture and low-level systems engineering.

## 2. Project Scope

### 2.1 Primary Focus

The primary focus of E1_OS is the development of its **kernel**, which serves as the core component of the operating system.

Development efforts will prioritize fundamental kernel responsibilities, including memory management, interrupt handling, process scheduling, multitasking, hardware interaction, and kernel-level system services.

### 2.2 Bootloader Strategy

E1_OS will initially rely on an existing bootloader to load and initialize the kernel, allowing development efforts to focus primarily on kernel architecture and functionality.

The specific bootloader has not yet been selected and will be determined during the architecture and technology selection phase.

Developing a custom bootloader is considered a potential future extension rather than a primary project requirement.

### 2.3 Project Boundaries

The project aims to develop a functional educational operating system, with emphasis on understanding and implementing fundamental operating system concepts.

The initial scope prioritizes kernel development and its interaction with hardware, while additional components and capabilities will be introduced incrementally as the project evolves.
