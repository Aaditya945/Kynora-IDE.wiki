# Project Overview

## What is Kynora?

Kynora is a Java-focused desktop code editor/IDE. It combines a Monaco-based editor in a React frontend with native Java process management and Eclipse JDT Language Server integration in a Rust/Tauri backend.

The repository preserves the original implementation and development work. Kynora was permanently discontinued on **30 October 2026**; see [Project Status and Licensing](Project-Status-and-Licensing).

## Main workflow

1. Open the Java editor.
2. Write Java source in the `Main` editor document.
3. Select **Run**.
4. The native backend writes the source to a temporary `Main.java` file and invokes the local JDK's compiler.
5. If compilation succeeds, the backend starts the Java program.
6. Standard output and errors are streamed into the integrated Terminal panel.
7. For programs that appear to request standard input, the Terminal provides an input field.
8. When an error is available, the AI Tutor can send that error text to OpenRouter and request a step-by-step explanation.

## Implemented scope

- Java syntax editing with Monaco Editor.
- Java compilation and execution using local `javac` and `java` executables.
- Streaming standard output and standard error.
- Interactive standard input for supported input-reading programs.
- Java language-server diagnostics and completion through Eclipse JDTLS.
- OpenRouter-powered Socratic-style AI error guidance.
- JDK discovery through `JAVA_HOME` and common installation locations.

See [Features](Features) for more detail.

## Current implementation boundaries

The repository should not be described as a complete replacement for a general-purpose IDE. In the checked-in UI and code:

- The editor is centred on a fixed `Main` / `Main.java` document.
- There is no general file explorer or full project/file open-and-save interface.
- The visible editor does not expose a multi-file project workflow.
- There is no interactive debugger UI.
- The Java language-server workspace is a generated local workspace with a shadow `Main.java` document.
- JDTLS workspace edits are explicitly not applied by the current server-request handler.
- The repository's desktop installer configuration targets Windows (NSIS) and uses the Windows JDTLS configuration directory.

These boundaries describe the checked-in implementation, not what a future product might have become.

## Technology stack

| Technology | Role |
|---|---|
| Tauri 2 | Desktop application shell and frontend-to-native command bridge |
| React 19 | User interface |
| TypeScript 7 | Frontend application logic |
| Monaco Editor 0.57 | Code editor component |
| Zustand 5 | Shared editor/execution state |
| Rust | Native Java process and JDTLS integration |
| Vite 8 | Frontend development server and build |
| Eclipse JDTLS | Java language intelligence through the Language Server Protocol |
| OpenRouter | Remote AI Tutor API provider |
