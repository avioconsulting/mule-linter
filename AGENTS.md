# Agent Guide

Mule Linter checks Mule applications through its CLI and Maven plugin and supports custom rules through its SPI.

## Build and focused verification

- Use `./gradlew` (wrapper: Gradle 9.8.2); module toolchains target Java 17. Shared build/test/publication behavior lives in `buildSrc/src/main/groovy/*conventions.gradle`, not a root build file. With mise, run `mise exec java@temurin-17.0.20+101 -- ./gradlew build` (or select another installed Java 17).
- Full verification: `./gradlew build`. Compile main and test sources without running tests: `./gradlew classes testClasses`.
- The shared Gradle build in [Build and Release](.github/workflows/build.yml) uses Temurin 17 and runs `./gradlew :mule-linter-core:properties -q` to read the version, then `./gradlew assemble` and `./gradlew check`. Use the full build for fixes that cross modules.
- Core tests: `./gradlew :mule-linter-core:test`.
- One Spock class: `./gradlew :mule-linter-core:test --tests 'com.avioconsulting.mule.linter.rule.configuration.LoggerAttributesRuleTest'`.
- One feature: append `.Logger Attributes check` inside that quoted test filter.
- POM-rule changes: `./gradlew :mule-linter-core:test --tests 'com.avioconsulting.mule.linter.rule.pom.*'`; inheritance changes also need SPI resolver tests and core model tests.
- SPI changes affect core, the Maven plugin, and the extension example; run affected module tests, not just `:mule-linter-spi:test`.
- CodeNarc is commented out in the shared conventions. `check` does not produce CodeNarc reports.

## Boundaries and discovery

- `mule-linter-spi` owns shared models (including the base `Rule`, `PomFile`, and XML parser), component SPI, and embedded Maven Resolver. `mule-linter-core` owns application loading, DSL, execution/reporting, and built-in rules.
- Execution entrypoint: core's `com.avioconsulting.mule.MuleLinter` validates configuration before constructing `MuleApplication`, then runs `RuleExecutor`. CLI and Java Maven mojos wrap core.
- Rule contracts live in `BuiltinRuleProvider`; all installed providers register through `META-INF/services/com.avioconsulting.mule.linter.spi.RuleProvider`. Canonical IDs and aliases share a unique namespace; historical report IDs remain unchanged. `@Param` is deprecated and no longer drives validation or IDE metadata.
- Add/change options in the typed definition, not just the rule field. `RuleSpecification` validates structures/defaults; factories bind fresh rule instances and `init()` performs domain validation before application loading. Keep direct-constructor compatibility where needed.
- Agent discovery: `mule-linter rules list --json`, `rules describe ID --json`, and `config validate FILE --json`; these need no application directory. Groovy validation executes trusted code, not a sandbox.
- `ConfigurationLoader` routes `.yaml`/`.yml` through safe data-only parsing and `.groovy` through the legacy DSL. YAML requires `schemaVersion: 1` and a list of `{rule, options}` entries. Generate IDE JSON Schema from the same catalog with `mule-linter config schema -o FILE`; do not hand-maintain schemas or duplicate option contracts.
- Components use a different mechanism: Java `ServiceLoader` with `META-INF/services/com.avioconsulting.mule.linter.spi.ComponentsFactory`. See `mule-linter-spi-test` for an extension example.
- Extension tests use the misspelled package `com.aviconsulting.mule.linter.extension`; use it in `--tests` filters rather than the usual `com.avioconsulting`.

## Compatibility

- Downstream callers use the SPI service interfaces, canonical rule IDs and aliases, YAML and Groovy rule options, CLI flags and exit codes, Maven goals and parameters, and JSON/XML report formats documented in [README.md](README.md). Preserve these contracts when fixing a bug, including existing report IDs, option defaults, and SPI signatures.
- A rule fix should use a focused regression fixture in the affected module. For shared configuration, reporting, or enforcement changes, also exercise both entry points; the CLI exit status and Maven exceptions distinguish findings from operational errors.

## AI issue triage

- Ask for the Mule Linter version and entry point (CLI, Maven plugin, or custom SPI), Java version, Maven version for plugin runs, and the exact command or goal, flags, and rule ID/options. Ask for the expected and actual findings, error, report excerpt, or exit status. Request only details still missing.
- Request the smallest sanitized input that reproduces the result: relevant Mule XML with its namespaces and file layout, the YAML or Groovy rule excerpt, and only related artifacts such as `mule-artifact.json` or parent/child POM fragments. For POM issues, include the parent relationship and whether resolution is local or remote. Strip credentials, private repository URLs, customer data, and proprietary payloads. Do not execute Groovy supplied in an issue; use an equivalent YAML or a trusted local fixture.
- Use `bug` for incorrect behavior in an existing feature, `enhancement` for new behavior, and `question` for usage or clarification. Leave classification open if the evidence is unclear. Link plausible duplicates for maintainer review.
- The shared triage workflow manages `need information` when details are missing and `ai-triaged` after triage, provided those labels exist. These labels do not classify the issue.
- Verify fixes with the focused Gradle tests and Temurin 17 build checks above. For Maven plugin packaging or resolver changes, cover the shaded JAR and Maven invocation described below.

## POM resolution and test traps

- Current application loading parses `pom.xml` and resolves only the parent chain through embedded Maven Resolver; it does **not** invoke Maven to generate `effective-pom.xml`.
- Direct `PomFile` callers must call `resolveParents(...)` to enable inheritance. Use `resolveProperty`, `resolveDependency`, and `resolvePlugin` for source/inheritance-aware results. `MuleApplication` resolves parents during construction but logs a warning and continues on failure.
- Resolver settings/authentication come from Maven settings. Local repository priority: constructor path, `mule.linter.localRepo`, settings' `localRepository`, then `~/.m2/repository`.
- Never close `ParentPomResolver.getInstance()` in application code: its shutdown hook owns cleanup. Isolated tests can construct `new ParentPomResolver(path)` and close that instance themselves.
- The Maven mojo opens a thread-local `ParentPomResolver.openScope()` for each goal. Scoped instances close with that scope, before the host disposes its plugin realm. The published plugin uses a shaded, relocated Resolver/Maven stack; test its packaged JAR and a real Maven invocation, not only unshaded unit tests.
- Parent resolution can access repositories. Use local parent fixtures or minimal POMs for isolated tests; there is no `skipEffectivePom` flag.
- `EffectivePomIntegrationTest` runs without Maven installed; its parent fixture uses a relative path.
- Core's `TestApplication` creates temporary apps from `SampleMuleApp`; `addMinimalPom` and `addComprehensiveParentSample` support focused POM cases. Remove the temporary app in cleanup.

## Generated artifacts and publication

- IntelliJ GDSL is generated from `mule-linter-core.gdsl.vm` and the catalog into `mule-linter-core/build/classes/groovy/main/mule-linter-core.gdsl`; do not edit the output. Regenerate with `./gradlew :mule-linter-core:generateGDSL` (also wired into test compilation, jars, and Groovydoc).
- CLI install: `./gradlew :mule-linter-cli:installDist`. Shadow archives: `./gradlew :mule-linter-cli:renameDists` (builds archives and removes `-shadow` from distribution names).
- `./gradlew publish` stages Maven artifacts in each publishing module's `build/staging-deploy`; it does not install them into `~/.m2`. Use `./gradlew publishToMavenLocal` for local Maven consumers.
- `.github/workflows/build.yml` delegates build/release to shared workflows and uses `mule-linter-core` for versioning. Release state lives in module `version.properties` files and `jreleaser.yml`.
- `config/code-quality-config` is a Git submodule. If needed, initialize the checked-in revision with `git submodule update --init --recursive`, not the README's `--remote` command, which advances it.
