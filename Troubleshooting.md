# Troubleshooting

## Kynora says “JDK not found”

1. Install a JDK, not only a JRE. Kynora's detection script checks for `javac` in the JDK's `bin` directory.
2. Set `JAVA_HOME` to the JDK installation directory.
3. Ensure `%JAVA_HOME%\bin` is on `PATH` for the terminal session.
4. Open a new terminal and run:

   ```powershell
   java -version
   javac -version
   ```

5. Run `npm run detect:jdk` again or restart the development command.

The detection script checks `JAVA_HOME` first, then common installation locations.

## JDTLS reports that Java 21 or newer is required

The JDTLS runtime check requires Java 21+. Check which `java` executable is selected by `JAVA_HOME` and `PATH`, then point `JAVA_HOME` to a JDK 21 or newer installation.

## JDTLS folder was not found

The external JDTLS runtime is not included in the repository. Install a compatible Eclipse JDTLS distribution in the root `jdtls/` folder. Confirm that `jdtls/plugins/` exists.

## JDTLS launcher JAR cannot be found

Confirm that `jdtls/plugins/` contains a file named like `org.eclipse.equinox.launcher_*.jar`.

## JDTLS cannot find its Windows configuration

The configured process launcher uses `jdtls/config_win`. Verify that the distribution includes the matching Windows configuration directory. This repository's configured build is Windows-oriented.

## Java compilation fails

- Read the friendly explanation in the Terminal panel.
- Expand **Show raw compiler output** for the original `javac` message.
- Check the indicated line, spelling, braces, semicolons, and data types.
- Ensure that the class declaration matches the current `Main` execution target.

## Program appears to hang or is terminated

- If the program expects input, check whether the editor's source contains one of the patterns used by the interactive-input detector (`Scanner`, `System.in`, `BufferedReader`, `InputStreamReader`, or `Console`).
- The current backend terminates programs classified as non-interactive if they run for more than five seconds.
- The terminal input box is shown only while the store considers the process interactive and running.

## AI Tutor says no API key is configured

Enter an OpenRouter API key in the AI Tutor panel and select **Save Key**. The key is stored in WebView `localStorage`.

## AI Tutor request fails

Check the network connection and OpenRouter account/key status. The Tutor sends the current Java error text to OpenRouter. Avoid including secrets in that error text.

## `npm run tauri build` fails

Check that Node.js, Rust, the Windows Tauri build prerequisites (including Microsoft C++ Build Tools), the JDK, and the external JDTLS runtime are installed. Review the first actual compiler/build error rather than relying only on the final summary line.
