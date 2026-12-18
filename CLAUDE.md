# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Small Java 21 library (built with JDK 25) (`com.elm-software:jackson-env`, published to Maven Central) that loads a JSON config file with per-environment settings and merges it into a `Map<String,String>`. Integrations for plain Java, Guice, and Spring. See README.md for user-facing docs and the JSON file format.

## Commands

- Build: `mvn clean install`
- Tests: `mvn test`
- Single test: `mvn test -Dtest=EnvironmentSettingsTest` (or `-Dtest=EnvironmentSettingsTest#methodName`)
- `./test.sh [TestName]` — runs tests with jacoco + site/jxr report and opens `target/site/index.html`
- Dependency update check: `mvn versions:display-dependency-updates` (honors `update-rules.xml`)
- Release: see "Release deployment Instructions" in README.md (gitty release → `mvn clean deploy` with GPG → close/release on Sonatype → `git push --all && git push --tags`). `snap-deploy.sh` deploys a snapshot. Don't run these unless asked.

CI: `.github/workflows/build.yml` runs `mvn verify` on JDK 21 and 25 for PRs and pushes to `master` / `*/master`; jacoco report uploaded as an artifact from the JDK 25 job.

Coverage gate: `jacoco:check` in `verify` requires 95% project-wide line and branch coverage (`coverage.minimum` property; override with `-Dcoverage.minimum=...`).

No linter configured. Style per `.editorconfig`: tabs, LF, final newline.

## Architecture

All code in `com.elmsoftware.env`.

- `EnvironmentSettings` — the core. Jackson-deserialized from the JSON file (`load(resource)` reads from classpath, comments allowed; returns `null` if the resource is missing). JSON fields: `globalSettings`, `environmentSettings`, `requiredSettings`, `sensitiveSettings`, `aliases`. `merge(env, SettingProvider)` does, in order:
  1. globals, overlaid by env-specific values (warns on env values that duplicate globals)
  2. for each **required** key still missing, ask the `SettingProvider`; throw if still missing. Providers are only consulted for required keys absent from the file.
  3. JVM system properties (`-Dkey=...`) override any merged key
  4. aliases copy a key's value to another key
  Sensitive keys are masked as `*` in log output via `protectedValue`.
- `Util.determineEnvironment` — env name resolution: JVM prop named by `-Dcom.elmsoftware.env` (if set) else `-Denvironment`, then OS env var `environment`, default `LOCAL`. Resource name comes from `-Denvironment.json`, default `environment.json`.
- `EnvironmentSettingsModule` (Guice) — loads + merges, `Names.bindProperties` for `@Named`, then calls overridable `configure(Binder, Map)`. Default provider: `NoOpSettingProvider`.
- `EnvironmentSettingsConfig` (Spring `@Configuration`) — loads + merges, runs optional `SettingPostProcessor`, adds result as a `PropertiesPropertySource` (addLast) to the `ConfigurableEnvironment`. Optional beans: `Util`, `SettingProvider` (default `JvmArgSettingProvider`), `SettingPostProcessor`. README still refers to an older `EnvironmentSettingsResolver`; the current class is `EnvironmentSettingsConfig`.
- `settingproviderimpl/` — `SettingProvider` implementations: `Map`, `JvmArg`, `SystemEnvironment` (map-backed), `NoOp`, `Chaining` (first non-null wins), `AwsSsm` (SDK v1) and `AwsSsmV2` (SDK v2). SSM providers try `/{env}/{prefix}/{key}`, `/{env}/{key}`, `/global/{key}` (lowercased), passing failures to a `Consumer<ProviderExceptionHandler.ExceptionInfo>`.

## Dependencies

Guice, Spring, and both AWS SDKs are `provided` scope — consumers bring their own; don't make them compile deps. Several deps use version ranges. Lombok is used (`lombok.config` adds `@Generated` so jacoco ignores generated code). Tests: JUnit 4 + Mockito 5 (agent preloaded via surefire `argLine`); test JSON fixtures in `src/test/resources`.
