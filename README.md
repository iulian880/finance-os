# Finance OS

An offline Windows planner for finance professionals. Organize deadlines, plan the day and receive reminders even after closing the app.

![Finance OS overview with daily priorities and timeline](docs/screenshots/overview-light.png)

## What it does

- **Plan the day.** Review overdue work, pick three priorities and reschedule tasks on the calendar. Romanian public holidays are included.
- **Manage tasks.** Press `Ctrl+N` to add a task. Group work by project, category or tag, then add checklists, subtasks and reminders.
- **Handle reminders.** Snooze or complete tasks from Windows notifications. On exit or sleep, the app schedules up to 50 reminders for the next seven days.
- **Recover changes.** Press `Ctrl+Z` to undo up to 50 actions in the current session. Undo checks for conflicting edits before restoring a batch.
- **Customize the workspace.** Switch between English and Romanian, light and dark themes, or Simple and Advanced modes. Press `Ctrl+K` to find commands.

<details>
<summary>Explore the interface</summary>

**Tasks** — views with counts, quick add, and the details panel with inline editing and reminders (dark theme).

![Tasks with the details panel, dark theme](docs/screenshots/tasks-details-dark.png)

**Calendar** — month view with due dates, completed tasks struck through, weekends and Romanian public holidays.

![Calendar, month view](docs/screenshots/calendar-light.png)

**My Day** — overdue, today and tomorrow, with the details panel.

![My Day](docs/screenshots/my-day-light.png)

**Settings** — Simple / Advanced mode, theme, accent color (teal here), language and date format.

![Settings, dark theme, teal accent](docs/screenshots/settings-dark.png)

**Romanian interface** — the same Overview with the language switched to Romanian.

![Overview in Romanian, dark theme](docs/screenshots/overview-ro-dark.png)

**First-run guide**, step 1 of 5.

![First-run guide](docs/screenshots/onboarding.png)

</details>

## When an undo would overwrite newer work

Suppose you remove a “Month end” tag from two tasks. Before you undo, another process edits one of them. Finance OS checks the whole batch and refuses the undo. The new edit survives and neither task gets a partial rollback.

[Read the regression test](tests/FinanceOS.Data.Tests/TaskServiceTests.cs) · [Windows build and test runs](https://github.com/iulian880/finance-os/actions/workflows/windows.yml)

## Run from source

Use Windows 10 (1809 or later) or Windows 11 with the .NET 10 SDK. [global.json](global.json) specifies 10.0.403 with `latestFeature` roll-forward. From the repository root in PowerShell, run

```powershell
dotnet build FinanceOS.slnx
dotnet test --solution FinanceOS.slnx
dotnet run --project src/FinanceOS.App
```

The first-run guide offers sample tasks. You can remove them from Settings. The app stores the database, backups, logs and preferences in `%LOCALAPPDATA%\FinanceOS`.

### Try an isolated demo

Close the running app, including its tray icon. Run this command in the default Debug configuration to seed an empty demo database in a separate folder.

```powershell
dotnet run --project src/FinanceOS.App -- "--data-root=$env:TEMP\FinanceOS-demo" --seed
```

Separate data folders disable scheduled Windows notifications to protect reminders in your main workspace. Use the default data folder to test reminders after closing the app.

### Build a portable copy

Run [the release script](build/release.ps1) with `./build/release.ps1`. It writes two self-contained Windows x64 archives to `artifacts/release/`.

| Archive suffix | When to use it |
| --- | --- |
| `-win-x64.zip` | Single executable that extracts native libraries at startup. |
| `-win-x64-native.zip` | Keeps native libraries beside the executable for machines that restrict loading DLLs from `%TEMP%`. Extract the entire archive together. |

Keep the executable in a stable location so Windows can find it for scheduled notifications. The feedback link in Settings opens an email draft to the author. Review the draft and leave out workplace data.

## Engineering notes

The WPF shell uses MVVM and dependency injection. [Architecture tests](tests/FinanceOS.Architecture.Tests) check project boundaries. Package versions live in [Directory.Packages.props](Directory.Packages.props).

| Project | Responsibility |
| --- | --- |
| [App](src/FinanceOS.App) | WPF views, view models, tray icon and service registration |
| [UI](src/FinanceOS.UI) | Reusable controls, themes, localization and in-memory command filtering |
| [Core](src/FinanceOS.Core) | Task rules, undo, calendar calculations and reminder scheduling |
| [Data](src/FinanceOS.Data) | SQLite and Dapper, migrations, backups and recovery |
| [Platform.Windows](src/FinanceOS.Platform.Windows) | Windows notifications, single-instance handling and log redaction |
| [Integrations](src/FinanceOS.Integrations) | Placeholder for future connectors |

- **Reminder delivery.** The [scheduler](src/FinanceOS.Core/Reminders/ReminderScheduler.cs) uses a timer for the next occurrence and a one-minute safety check. On resume it reconciles Windows notifications and groups reminders missed by more than five minutes.
- **Search.** The [initial migration](src/FinanceOS.Data/Migrations/001_initial.sql) maintains an FTS5 index of task data. The [command palette](src/FinanceOS.UI/Controls/CommandPalette.cs) separately ranks commands in memory and ignores diacritics.
- **Data integrity.** Migrations run in transactions and use checksums to detect changes. The app checks database integrity at startup and creates daily and pre-migration backups.

Some source comments refer to an internal architecture document. The public repository contains the implementation and [test suites](tests).

## License

© 2026 Petcu Iulian. All rights reserved. This repository is published for portfolio review. See the [license](LICENSE) and [third-party notices](THIRD-PARTY-NOTICES.md).
