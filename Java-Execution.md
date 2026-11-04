# Java Execution

## Overview

Kynora compiles and runs Java code through the local JDK installed on the computer. The frontend requests execution through Tauri; the actual process handling is implemented in Rust in `src-tauri/src/java_runner.rs`.

## Current execution target

The visible Run action currently uses:

- Class name: `Main`
- Classpath: `.`
- Source document: the current editor contents, written as `Main.java`

This is a focused single-document workflow. It is not a full project build system.

## What happens when Run is selected?

1. The frontend reads the current editor text from the Zustand store.
2. The store checks the source text for common stdin-related identifiers such as `Scanner`, `System.in`, `BufferedReader`, `InputStreamReader`, or `Console` to decide whether the program is likely to need interactive input.
3. Rust creates a unique temporary directory under the operating system's temporary directory, inside `kynora-java`.
4. Rust writes the source to `Main.java` in that directory.
5. Rust invokes `javac` with UTF-8 encoding and verbose diagnostics, compiling the class into the temporary directory. A supplied classpath is passed when non-empty.
6. If compilation succeeds, Rust starts `java` with the temporary output directory and the supplied classpath.
7. Standard output and standard error are read on separate threads and streamed to the frontend over a Tauri channel.
8. When the process exits, the backend sends its exit status and removes the temporary run directory.

## Terminal input

For source that the frontend identifies as interactive, the Rust backend opens the child process's standard input and the Terminal panel displays an input box. Submitting text sends it to the running Java process through the `send_java_input` Tauri command.

The interactive check is based on source-code text patterns. A program that reads stdin through an unusual API or indirect helper may not be detected automatically.

## Compiler and runtime errors

- Compiler output is shown in the Terminal panel.
- The frontend translates several common Java compiler/runtime errors into short explanations.
- The raw compiler output remains available in an expandable section.
- The AI Tutor can use the current error text to request a guided explanation from OpenRouter.

## Execution timeout behaviour

The current Rust runner applies a **five-second timeout to programs classified as non-interactive**. If such a process is still running after five seconds, it is terminated and reported as timed out. Programs classified as interactive do not use that same five-second timeout path.

## Requirements

The machine needs a JDK with both `javac` and `java` available. `JAVA_HOME` is checked when resolving the executables; otherwise the backend falls back to the executable names on `PATH`.

## Current limitations

- The UI runs a fixed `Main` class rather than selecting arbitrary source files or launch configurations.
- The checked-in workflow does not provide a full project builder, dependency manager, debugger, or process-control panel.
- The temporary run directory is removed after completion; this is not a project output directory.
