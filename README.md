# Print Driver Utility Framework

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)
![TUI](https://img.shields.io/badge/Interface-TUI%20(curses)-lightgrey)
![Platform](https://img.shields.io/badge/Platform-Windows%20%2F%20Linux-informational)
![Status](https://img.shields.io/badge/Status-Active%20Development-yellow)

**Author:** Zach Reid | [zforgehub.dev](https://zforgehub.dev)

---

## Overview

The Print Driver Utility Framework is a Python-based suite of tools for discovering, managing, and configuring print drivers and printers at the OS and registry level, all through a clean terminal user interface built with `curses`.

Currently consisting of two standalone modules with a third in active development, the framework is designed to eventually be unified into a single cohesive tool. Each module targets a specific layer of the print driver stack, from discovery, to printer management, to deep driver configuration.

---

## The Problem It Solves

Windows print driver management is fragmented, buried in menus, and unnecessarily slow for technicians who work with printers and drivers daily. Common tasks like identifying installed driver packages, switching default printers, clearing stuck print queues, or submitting a test job require navigating multiple dialogs, opening Device Manager, or digging through settings menus.

This framework surfaces all of that in a single terminal interface that any technician can navigate quickly, no GUI hunting required.

---

## Modules

### Module 1, Driver Discovery *print_driver_discovery*
A TUI-based tool for finding and identifying print driver installation packages on a Windows system.

**Features:**
- Scans for and recognizes print driver installation folders
- Displays driver package metadata including install directory, driver name, and version information
- Shows whether each driver is associated with an active printer
- Clean curses-based TUI for fast navigation and readability

**Use case:** Quickly audit what driver packages are present on a machine, identify orphaned installs, and verify driver associations without manually digging through system directories.

---

### Module 2, Printer Management *print_driver_viewer*
A TUI-based printer management tool for locally installed and networked printers.

**Features:**
- Lists all installed printers, local and networked
- Switch default printer directly from the TUI
- Submit print jobs directly to any printer, **bypassing GDI and application print dialogs**
- Clear local print queues
- Delete installed printers
- Open the Windows **Add Printer** dialogue via CMD bypass, skipping the multi-step Windows settings flow

**Use case:** Manage printers, clear queues, swap defaults, and submit test jobs without touching the Windows UI. Particularly useful for field technicians who need to verify printer behavior quickly and repeatedly.

---

### Module 3, Driver Configuration *print_driver_registry_editor*
A planned module for interacting with print drivers at the **Windows registry level**.

**Planned features:**
- Modify driver settings including account codes, department IDs, color mode, default paper trays, and more
- Changes applied directly via registry interaction, no driver UI required
- Will complete the framework's full vertical coverage of the print driver stack: discovery → management → configuration

---

## Why curses?

Rather than reaching for a GUI framework, these tools are built with Python's `curses` library for a deliberate, lightweight TUI experience. This keeps the tools fast, portable, and usable over SSH or in environments where a full GUI isn't available or practical.

---

## Platform Support

| Platform | Status |
|---|---|
| Windows 10 / 11 | Primary, fully supported |
| Linux | Secondary, largely compatible, some Windows-specific features excluded |
| macOS | Not tested, not targeted |

---

## Roadmap

- [ ] Combine Module 1 and Module 2 into a unified TUI application
- [ ] Complete and integrate Module 3 (registry-level driver configuration)
- [ ] Full Linux parity for non-Windows-specific features
- [ ] Unified framework release as a single installable tool

---

## Status

Module 1 and Module 2 are mostly complete and functional as standalone scripts. Module 3 is in active development. Unification of all three modules into a single framework is the next major milestone.

---

## Links

- [zforgehub.dev](https://zforgehub.dev), Portfolio & DevHub
