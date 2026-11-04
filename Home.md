# Kynora IDE Wiki

> **Project status: Permanently discontinued (30 October 2026).** This Wiki documents the preserved Kynora IDE codebase as it exists in this repository. It is historical and technical documentation, not a promise of ongoing maintenance or future releases.

Kynora is a Java-focused desktop IDE built with **Tauri 2, React, TypeScript, Rust, and Monaco Editor**. Its implemented workflow centres on editing a Java `Main` class, compiling and running it with a local JDK, viewing terminal output, entering standard input, and asking an OpenRouter-powered AI Tutor to explain Java errors.

## Start here

- [Project Overview](Project-Overview) — purpose, scope, and current limitations.
- [Features](Features) — what the checked-in application implements.
- [Architecture](Architecture) — frontend, native backend, and service boundaries.
- [Installation and Development Setup](Installation-and-Development-Setup) — requirements and build commands.
- [Java Execution](Java-Execution) — how compilation, execution, and terminal input work.
- [Java Language Server](Java-Language-Server) — Eclipse JDT Language Server setup and integration.
- [AI Tutor and Privacy](AI-Tutor-and-Privacy) — OpenRouter configuration and data handling.
- [Troubleshooting](Troubleshooting) — common setup and runtime problems.
- [Project Status and Licensing](Project-Status-and-Licensing) — discontinuation, ownership, and license terms.

## Repository

Source: https://github.com/Aaditya945/Kynora-IDE

The repository is **source-available and proprietary**, not an OSI-approved open-source release. See the repository's [`LICENSE`](https://github.com/Aaditya945/Kynora-IDE/blob/main/LICENSE) before using or redistributing any Kynora material.

## At a glance

| Area | Implementation |
|---|---|
| Desktop shell | Tauri 2 |
| Frontend | React 19 and TypeScript 7 |
| Code editor | Monaco Editor 0.57 |
| Frontend state | Zustand 5 |
| Native backend | Rust |
| Java compiler/runtime | Local `javac` and `java` from a JDK |
| Java language intelligence | External Eclipse JDT Language Server runtime over LSP |
| AI Tutor | OpenRouter Chat Completions API, using `openrouter/free` by default |
| Build target configured in this repository | Windows NSIS installer |

## Important scope note

The current UI is a focused Java editor rather than a complete multi-language IDE. The visible workspace uses a `Main.java` editor tab, an AI Tutor tab, and a terminal panel. The checked-in UI does not provide a general project explorer, arbitrary file-open/save workflow, or interactive debugger.
