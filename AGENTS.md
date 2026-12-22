# AGENTS.md

## What is this

StandUp is a small desktop application for Linux, macOS, and Windows that reminds people to stand up and leave their desk. The user hides the window, and it appears again with a message after a configurable time. The user interface is available in English, German, and Swedish.

## Stack

| Piece | Choice |
|-------|--------|
| Language | Java, as a named module (`se.dykstrom.standup`) |
| User interface | JavaFX with FXML files |
| Styling | jbootx theme (`bootstrap3.css`) |
| Data | One JSON settings file, `~/.config/standup/config.json`, read and written with Gson |
| Testing | JUnit |
| Build and packages | Maven. `jlink` builds the bundled Java runtime |

## Directory index

Java paths without a prefix are relative to `src/main/java/se/dykstrom/standup/`.

| Path | What's there |
|------|-------------|
| `StandUp.java` | Entry point. Starts JavaFX and loads the main window |
| `gui/` | One controller per window. `MainController` schedules the reminders. `SceneDelegate` lets it reload the window without depending on `StandUp` |
| `i18n/` | `I18n` looks up translated text. `Language` lists the supported languages |
| `model/` | `Settings`, the immutable user preferences |
| `util/` | `AppConfig` (loads, saves, and caches settings), icons, version |
| `src/main/resources/` | FXML files, translations (`i18n/`), CSS, images |
| `src/main/scripts/` | Start scripts for Linux and macOS (`standup`) and Windows (`standup.bat`) |
| `src/assembly/` | Defines the contents of the distribution archives |
| `src/test/java/` | Unit tests for `i18n`, `model`, and `util`. The `gui` package has none |
| `.github/workflows/` | `build.yml` builds on each push. `release.yml` publishes a release for each `v*` tag |
| `docs/` | Durable project context. Sub-folder layout below shows where each kind of doc goes. |

```
docs/
├── system/         ← what the code does today (updated as code changes)
├── architecture/   ← what the system must do (updated when rules change)
├── adr/            ← architecture decisions (immutable once shipped)
├── reference/      ← long-form rationale (append-only)
└── working-notes/  ← research; NOT authoritative — rules live in architecture/ + adr/
```

## Commands

| What | Command |
|------|---------|
| Run the app | `mvn javafx:run` |
| Run one test class | `mvn test -Dtest=AppConfigTest` |
| Build the archives | `mvn package` (runs `jlink`, then writes a `.zip` and a `.tar.gz` to `target/`) |
| Release | `mvn release:prepare` from `master`. It creates the `v<version>` tag, and pushing that tag starts `release.yml` |

## Gotchas

- **Plan first.** Always start in plan mode. Show the plan to the user before you change anything.
- **Tests are required.** Add unit tests for all new functionality.
- **The app must work on Linux, macOS, and Windows.** Avoid APIs and path separators that work on only one of them.
- **Write non-ASCII characters in `.properties` files as `\uXXXX`.** Maven processes these files as ISO-8859-1.
- **A missing translation doesn't fail.** `I18n.get` returns the key itself, so the user sees the key.
- **Set OK and Cancel button text in each dialog's controller.** Otherwise JavaFX uses its own translations, not the app's.
- **Closing the last window doesn't stop the app.** `StandUp` calls `Platform.setImplicitExit(false)` so reminders keep running. To stop the app, use `MainController.exit()`.
- **Add each new README image to `src/assembly/bin.xml`.** The release archives contain `README.md` and only the images that this file lists by name. The build doesn't fail if one is missing.
