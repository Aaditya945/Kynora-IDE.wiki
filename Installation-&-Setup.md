# Installation and Development Setup

> The repository's documented desktop build is configured for Windows. The Tauri configuration targets an NSIS Windows installer and the JDTLS launcher uses the Windows `config_win` directory.

## Requirements

- Windows desktop development environment.
- Node.js **20.19+** or **22.12+**, with npm.
- Rust toolchain **1.90+**.
- Windows prerequisites for Tauri 2, including Microsoft C++ Build Tools.
- A JDK that provides both `java` and `javac`.
- JDK **21 or newer** for the JDTLS integration.
- A compatible Eclipse JDT Language Server distribution, installed separately.

## 1. Clone the repository

```powershell
git clone https://github.com/Aaditya945/Kynora-IDE.git
cd Kynora-IDE
```

## 2. Configure Java

Install a JDK and set `JAVA_HOME` to its installation directory if the JDK is not installed in one of the common locations searched by the detection script.

Example PowerShell command for the current terminal session (replace the path with your actual JDK directory):

```powershell
$env:JAVA_HOME = "C:\Path\To\Your\JDK"
$env:Path = "$env:JAVA_HOME\bin;$env:Path"
```

Verify both tools are available:

```powershell
java -version
javac -version
```

The JDTLS integration checks that the selected Java runtime is version 21 or newer.

## 3. Install JavaScript dependencies

```powershell
npm ci
```

## 4. Install the external JDTLS runtime

The JDTLS distribution is intentionally excluded from this repository. Obtain a compatible Eclipse JDT Language Server distribution from the [official Eclipse JDTLS project](https://github.com/eclipse-jdtls/eclipse.jdt.ls).

Unpack it into a directory named `jdtls` at the repository root. The folder must contain at least:

- `jdtls/plugins/`
- A launcher JAR named like `org.eclipse.equinox.launcher_*.jar` inside `plugins/`.
- The matching Windows configuration directory `jdtls/config_win/`.

The runtime locator searches for a `jdtls` directory containing `plugins`, locates the launcher JAR, and starts it with `config_win`. Review and follow the upstream Eclipse and bundled third-party license notices. Do not assume that the JDTLS runtime is included in a Git clone.

The repository's `.gitignore` excludes `jdtls/` and local JDTLS cache directories.

## 5. Start the desktop application

```powershell
npm run tauri dev
```

Tauri runs the configured frontend development command before opening the desktop window.

For a frontend-only browser preview (without native Tauri commands and the full IDE workflow):

```powershell
npm run dev
```

## 6. Build the Windows installer

After the native build prerequisites, JDK, dependencies, and external JDTLS runtime are ready:

```powershell
npm run tauri build
```

The configured bundle target is NSIS. The bundle configuration includes the external `jdtls/` directory as a resource.

## Useful npm scripts

| Command | Purpose |
|---|---|
| `npm ci` | Install dependencies from the lockfile |
| `npm run detect:jdk` | Run JDK detection and generate `src/generated/jdk.ts` |
| `npm run dev` | Detect JDK, then start Vite |
| `npm run build` | Detect JDK, run TypeScript checks, then build the frontend |
| `npm run preview` | Preview the built frontend with Vite |
| `npm run tauri dev` | Run the Tauri desktop app in development |
| `npm run tauri build` | Build the configured desktop installer |

## Generated JDK file

`src/generated/jdk.ts` is generated from the machine used for development/build. Review it before committing changes. Do not publish a personal, machine-specific JDK path in the repository.

## Important notes

- This repository does not provide a prebuilt installer in source control.
- `npm run dev` is only a frontend preview; native Tauri commands require the desktop app.
- The external JDTLS runtime is required for the language-server features and for the documented full desktop packaging setup.
