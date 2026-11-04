# Java Language Server (Eclipse JDTLS)

## What JDTLS does in Kynora

Eclipse JDT Language Server (JDTLS) provides Java language intelligence. Kynora communicates with it using the Language Server Protocol (LSP).

The checked-in editor integration uses JDTLS for:

- Java diagnostics published by the server and displayed as Monaco markers.
- Java completion suggestions.
- Completion item detail/documentation resolution.
- Incremental document synchronisation, with a full-document resynchronisation recovery path.
- Cancellation of older or stale completion requests.

## JDTLS is a separate runtime

The JDTLS executable distribution is **not committed to this repository**. The developer must supply a compatible distribution separately. The repository's `.gitignore` excludes the root `jdtls/` directory.

For the configured Windows setup, the expected layout includes:

```text
Kynora-IDE/
  jdtls/
    plugins/
      org.eclipse.equinox.launcher_*.jar
    config_win/
```

The backend searches for the JDTLS directory, finds the Equinox launcher JAR, and starts it using the Windows configuration directory.

## Java requirement

The JDTLS runtime check requires **Java 21 or newer**. The JDK used for JDTLS is located using `JAVA_HOME` first, then the `java` executable available on `PATH`.

## Workspace handling

The backend creates a local Kynora workspace under the application's local-data directory. It creates a default Java workspace, a shadow `Main.java`, and Eclipse project metadata files (`.project` and `.classpath`). A separate JDTLS data directory is created for that workspace.

This is the language server's working copy. It should not be confused with a general file/project-management feature in the visible editor.

## LSP lifecycle

1. The frontend calls `jdtls_start` and provides a diagnostics channel.
2. Rust locates and starts the JDTLS Java process.
3. The backend sends the LSP `initialize` request and the `initialized` notification.
4. The editor opens the shadow `Main.java` document with `textDocument/didOpen`.
5. As the editor changes, the frontend sends document-change data; Rust forwards `textDocument/didChange` messages.
6. Completion requests are sent as `textDocument/completion`; resolved completion details use `completionItem/resolve`.
7. The LSP reader forwards `textDocument/publishDiagnostics` events to Monaco.
8. On editor cleanup or application shutdown, the document/session is closed or shut down.

## Current limitations

- JDTLS must be installed separately; it is not fetched automatically by the app.
- The configured launcher path uses `config_win`, matching the repository's Windows build setup.
- The current server-request handler explicitly declines `workspace/applyEdit`. Therefore, do not assume that JDTLS refactorings or workspace edits are applied by this build.
- The UI currently wires diagnostics and completion; the presence of other advertised LSP capabilities in initialization metadata does not mean the UI implements those workflows.

## Troubleshooting

See [Troubleshooting](Troubleshooting) for missing JDTLS folder, launcher JAR, configuration directory, or Java-version problems.
