# CLAUDE.md

## Workflow

Read by the global `/work-issues` skill and its per-issue workers.

- Integration branch: `develop`.
- Gates, as CI's `verify` job runs them: `dart format --output=none --set-exit-if-changed .`,
  `flutter analyze`, `flutter test`.
- Integration tests live in `example/integration_test/` (entry point
  `app_test.dart`). `example/` has no Linux runner (windows, android, web), so
  they don't run on the Linux laptop; CI sweeps them on Windows and Android
  after every merge into `develop`. A worker names that as the reason in its
  test report.
- flutter_creator uses this checkout through a path override
  (`/home/phi/dev/planner`), so a change here is live in its local runs.

### Parallel

- max-lanes: 3
- Setup (new lane, and every batch): `flutter pub get` in the root and in
  `example/`.
- Isolation: no GUI, emulator or network tests run locally.
