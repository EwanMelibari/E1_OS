# E1_OS: A Bare-Metal Minimalistic Operating System

E1_OS is a simple, lightweight, monolithic operating system built completely from scratch using **Rust**. Designed without a graphical user interface (GUI), it focuses entirely on a robust Command Line Interface (UI/CLI) and implements the core pillars of operating system design, including bare-metal hardware management, memory allocation, multi-tasking process scheduling, and file systems.

---

## 🚀 Project Architecture

The system is designed sequentially, layering abstractions directly over the hardware. The implementation is divided into **6 core subsystems**:

```text
+-----------------------------------------------------------+
|                     User Interface (CLI)                  |
+-----------------------------------------------------------+
|                    File System Manager                    |
+-----------------------------------------------------------+
|                   Input / Output Manager                  |
+-----------------------------------------------------------+
|                       Memory Manager                      |
+-----------------------------------------------------------+
|                      Process Scheduler                    |
+-----------------------------------------------------------+
|                          Kernel                           |
+-----------------------------------------------------------+
|                         Hardware                          |
+-----------------------------------------------------------+
```
---

## 📋 Prerequisites & Toolchain

Will Be determined
