# Features

This page describes features present in the repository's checked-in source. It does not imply that the project is still actively maintained.

## Java code editor

Kynora embeds Monaco Editor and configures it for Java. The visible editor setup includes:

- Java language mode and a dark editor theme.
- Automatic editor layout.
- A 14-pixel editor font and a code-oriented font stack.
- Four-space indentation using spaces.
- Minimap disabled.
- Whitespace markers shown on selection.
- Validation decorations enabled.

The current UI mounts one `Main.java` editor view rather than a general multi-file editor workspace.

## Compile and run

The Run action calls the Tauri backend. The backend:

1. Writes the current source into a temporary `Main.java` file.
2. Compiles it with the local `javac` executable.
3. Runs the compiled `Main` class with the local `java` executable if compilation succeeds.
4. Streams the process output and exit information back to the frontend.

See [Java Execution](Java-Execution).

## Integrated terminal

The terminal panel displays standard output and standard error. It can be expanded or collapsed and cleared. Java compiler errors are shown with a friendlier explanation where the frontend recognises common error messages; the original raw compiler output can also be expanded.

For programs detected as interactive, the panel exposes an input field that sends text to the running Java process's standard input.

## Java language intelligence

The source integrates with Eclipse JDT Language Server through the Language Server Protocol (LSP). The checked-in frontend handles:

- Published diagnostics, displayed as Monaco markers.
- Java completion suggestions.
- Completion item details and documentation resolution.
- Incremental document changes, with full-document resynchronisation as a recovery path.
- Cancellation of outdated completion requests.

The JDTLS runtime is not stored in this repository and must be supplied separately. See [Java Language Server](Java-Language-Server).

## AI Tutor

The AI Tutor uses OpenRouter's Chat Completions API. It is configured with the `openrouter/free` model identifier and a Socratic-style system prompt intended to guide a learner through a Java error rather than immediately provide a full corrected program.

The user supplies an OpenRouter API key in the application. See [AI Tutor and Privacy](AI-Tutor-and-Privacy).

## JDK detection

The `scripts/detect-jdk.mjs` script checks `JAVA_HOME` first, then searches common installation directories for a JDK containing `javac`. It generates `src/generated/jdk.ts`, which the UI uses to show whether a JDK was detected.

## Features not exposed by the current UI

The repository does not implement a general-purpose multi-language workspace, project/file explorer, arbitrary file open/save workflow, interactive debugger, or full LSP workspace-edit application. Do not advertise these as working Kynora features based on this source snapshot.
