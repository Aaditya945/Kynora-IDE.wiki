# Kynora IDE Wiki

> **Project status: Permanently discontinued on 30 October 2026.** This Wiki documents the preserved Kynora IDE codebase and its development history. It is historical and technical documentation, not a promise of ongoing maintenance.

Kynora is a Java-focused desktop IDE built with **Tauri 2, React, TypeScript, Rust, and Monaco Editor**. Its implemented workflow centred on editing a Java `Main` class, compiling and running it with a local JDK, viewing terminal output, entering standard input, and using an OpenRouter-powered AI Tutor to explain Java errors.

## Documentation

- [Project Overview](Project-Overview) — purpose, scope, and implementation boundaries.
- [Features](Features) — implemented features and historical experiments.
- [Architecture](Architecture) — frontend, native backend, and subsystem boundaries.
- [Installation and Development Setup](Installation-and-Development-Setup) — requirements and build commands.
- [Java Execution](Java-Execution) — compilation, execution, and terminal input.
- [Java Language Server](Java-Language-Server) — JDTLS integration work and final-state limitations.
- [AI Tutor and Privacy](AI-Tutor-and-Privacy) — OpenRouter configuration and data handling.
- [Troubleshooting](Troubleshooting) — common setup and runtime problems.
- [Project Status and Licensing](Project-Status-and-Licensing) — discontinuation and license terms.
- [About the Creator and Journey](About-the-Creator-and-Journey) — Aaditya, the development milestones, workflow challenges, and lessons learned.

## At a glance

| Area | Implementation |
|---|---|
| Desktop shell | Tauri 2 |
| Frontend | React 19 and TypeScript 7 |
| Code editor | Monaco Editor 0.57 |
| Frontend state | Zustand 5 |
| Native backend | Rust |
| Java compiler/runtime | Local `javac` and `java` from a JDK |
| Java language intelligence | Eclipse JDTLS integration work; final preserved process launcher state is incomplete |
| AI Tutor | OpenRouter Chat Completions API, using `openrouter/free` by default |
| Build target configured in the repository | Windows NSIS installer |

## Important scope note

The preserved UI is a focused Java editor rather than a complete multi-language IDE. It uses a `Main.java` editing and execution workflow. It does not provide a general project explorer, arbitrary file open/save workflow, or interactive debugger.

JDTLS capabilities were explored and some were observed working during development, but the final confirmed state before closure still had `jdtls_process.rs` as a placeholder. See [Java Language Server](Java-Language-Server) for the distinction between historical tests and final repository state.

## Repository

Source: https://github.com/Aaditya945/Kynora-IDE

Kynora is **source-available and proprietary**, not an OSI-approved open-source release. See the repository's [`LICENSE`](https://github.com/Aaditya945/Kynora-IDE/blob/main/LICENSE) before using or redistributing any Kynora material.
