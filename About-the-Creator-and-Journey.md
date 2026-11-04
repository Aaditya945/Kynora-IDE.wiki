# About the Creator & The Journey of Kynora IDE

> A project is more than its source code. It records the ideas, experiments, engineering decisions, setbacks, and lessons behind the work.

## About the Creator

Hey! I'm **Aaditya**, known as **Aaditya945** on GitHub.

I'm a **16-year-old Class XI student** interested in programming, software engineering, artificial intelligence, operating systems, computer internals, and developer tools.

I enjoy exploring how software works beneath its interface: how applications communicate with the operating system, how development tools are built, how separate components interact, and how complex systems are designed and maintained.

Kynora IDE was an independent project through which I explored these interests by building a Java-focused desktop development environment.

**GitHub:** https://github.com/Aaditya945  
**Kynora IDE repository:** https://github.com/Aaditya945/Kynora-IDE

---

## 1. The Idea Behind Kynora

Kynora began with the goal of creating my own Java-focused desktop IDE. I wanted to go beyond a basic code editor and understand the systems that make an IDE useful as a development environment.

The project brought together several areas of software engineering:

- Code editing and editor integration.
- Java compilation and execution.
- Terminal input and output.
- Native desktop application development.
- Language-server communication and Java language intelligence.
- AI-assisted programming guidance.

The challenge was not only to build each part independently, but to connect them into one desktop application.

## 2. Creating the Tauri Desktop Application

Kynora used a desktop architecture that combined a web-based frontend with a native backend.

| Technology | Role in Kynora |
|---|---|
| Tauri 2 | Desktop application framework |
| Rust | Native backend and system/process integration |
| React 19 | Frontend interface |
| TypeScript 7 | Frontend application logic |
| Vite 8 | Frontend development and build tooling |
| Monaco Editor 0.57 | Code editor |
| Zustand | Frontend state management |
| Java JDK | Java compilation and execution |
| Eclipse JDT Language Server | Java language-intelligence experiments and integration |
| OpenRouter | AI Tutor service |

This architecture gave me practical experience with the boundary between a frontend interface and native desktop functionality. The frontend handled the editor and application interface, while the Rust side handled native processes and communication with external tools.

## 3. Development Milestones

### Phase 1: Desktop Shell

The first major milestone was creating the Tauri desktop application shell and establishing the basic frontend/backend structure. This provided the foundation for adding IDE functionality.

### Phase 2: Java Runner

The next major milestone was implementing the Java execution workflow using the local JDK.

Kynora used:

- `javac` to compile Java source code.
- `java` to execute the compiled class.
- The integrated terminal to display standard output and errors.
- Standard-input handling to support interactive programs.

A confirmed test used Java's `Scanner` to read the name `Jai` and produced the expected output:

```text
Hello, Jai
```

This was an important milestone: Kynora had moved beyond being an editor and could compile and run a Java program from the desktop application.

### Phase 3: Java Editor and IDE Workflow

Kynora integrated Monaco Editor as its code-editing component and configured it for Java development. The application connected editor state to the Java execution workflow and displayed program output through its terminal panel.

The preserved implementation was centred on a `Main.java` editing and execution workflow rather than a complete multi-file project-management environment.

### Phase 4: Java Language Server Experiments

I explored Java language intelligence through the Eclipse JDT Language Server and the Language Server Protocol (LSP).

The work involved:

- LSP initialization and session handling.
- JSON-RPC communication and message framing.
- Java document synchronization.
- Diagnostics.
- Code completion and completion documentation.
- Experiments with `sout` and `ArrayList` editing.

The JDTLS version explored during development was `1.61.0-SNAPSHOT`.

**Important final-state clarification:** Some JDTLS capabilities, including diagnostics, completion, and documentation-related behaviour, were observed working during development and restoration attempts. However, the final confirmed state before closure still had `jdtls_process.rs` as a placeholder. Therefore, the preserved final project should not be described as having a complete, reliably operational JDTLS integration. The historical experiments and integration work are part of the development journey, but they do not establish that every language-server feature worked in the final snapshot.

### Phase 5: AI Tutor

Kynora included an AI Tutor connected to OpenRouter. Its intended teaching style was Socratic: guide the learner through an error with explanations and hints rather than simply acting as a code generator.

The application used an API key supplied by the user. The key was stored in the WebView's local storage, and relevant error text was sent to OpenRouter when the user requested AI assistance.

## 4. The Engineering Work Behind the Features

Kynora involved more than writing editor components. The work exposed me to several system-level and integration concepts:

- Communication between a React frontend and a Rust backend.
- Native process creation and lifecycle management.
- Java compiler and runtime invocation.
- Streaming process output and handling standard input.
- LSP and JSON-RPC message communication.
- Editor document synchronization.
- Managing asynchronous responses and application state.
- Connecting an external AI service to a desktop application.

These areas made the project a broader engineering exercise than a typical small programming application.

## 5. Challenges and the Workflow Review

As Kynora grew, its components became increasingly interconnected. The editor, Java runner, terminal, JDTLS integration, and AI Tutor had different responsibilities but shared data and depended on reliable communication.

This made debugging and maintenance harder. A change in one area could affect another, and restoring one workflow did not automatically guarantee that the complete application was stable.

The project reached a point where recurring bugs, implementation complexity, and optimization difficulties were taking too much effort to manage as a solo developer. The challenge was no longer just adding a feature; it was keeping the whole system understandable, stable, and maintainable.

## 6. Why Kynora Was Discontinued

**30 October 2026** marked the permanent discontinuation of the original Kynora IDE project.

The decision followed recurring bugs, increasing complexity, optimization difficulties, and the pressure of maintaining a growing codebase independently.

Rather than continuing to add features while deeper maintenance problems remained, I decided to close development and preserve the repository and project backup as a record of the work.

Kynora was not a finished, fully featured commercial IDE. Some components reached working milestones, some integrations were explored and tested, and other parts remained incomplete. Preserving that distinction is important to documenting the project honestly.

## 7. Lessons I Took From Kynora

The project changed how I think about building software. The lessons I took forward include:

1. **Plan before optimizing.** Understand the system and the problem before attempting performance improvements.
2. **Think through the design before implementation.** A clear plan can prevent avoidable complexity.
3. **Refactor before the codebase becomes difficult to manage.** Maintainability needs continuous attention.
4. **Stability matters more than feature count.** A smaller, reliable implementation is better than many unstable features.
5. **Understand the complete system.** Individual components matter, but so do their interfaces and dependencies.
6. **Optimize for a reason.** Improvements should address a real, identifiable problem.

## 8. What Comes Next

My interests remain centred on software engineering, operating systems, computer internals, AI, programming tools, and the architecture of complex applications.

The original Kynora IDE is closed. Any later project or successor concept is a separate undertaking, not a continuation or revival of this repository. The lessons from Kynora can inform future work, especially around planning, architecture, scope, maintainability, and stability.

## 9. A Final Note

Kynora began as an attempt to build my own Java IDE. Along the way, it became an opportunity to work with desktop application architecture, Rust, Tauri, Java tooling, Monaco Editor, language-server protocols, and AI integration.

It did not achieve every ambition, and not every experiment became a complete feature. But the repository preserves real implementation work, technical exploration, engineering decisions, and the lessons learned from trying to build and maintain a complex application independently.

**Kynora IDE — permanently discontinued on 30 October 2026.**

*The project ended. The learning continues.*

---

<sub>Created by **Aaditya945** | Kynora IDE | Historical Project Documentation</sub>
