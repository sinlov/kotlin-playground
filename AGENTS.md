# AGENTS.md

Guidance for AI coding agents working in this repository. Re-verify with the commands below if you
change build or test configuration.

## What this repo is

A two-module Kotlin/JVM Gradle playground. There is no application, no server, no CLI — only
library code and tests.

| Module | Purpose | Package root |
|---|---|---|
| `dashboard` | Kotlin language/stdlib exercises: string/number/null-safety/date utilities; coroutine examples are Kotest specs in `dashboard/src/test/kotlin/com/sinlov/kotlin/playground/coroutine/` | `com.sinlov.kotlin.foundation.*`, `com.sinlov.kotlin.playground.dashboard.*`, `com.sinlov.kotlin.util.*` |
| `designpatterns` | GoF design patterns, one package per pattern | `com.sinlov.kotlin.design.patterns.{creation,structural,behavioral}.*` |

Layout notes:

- `designpatterns` mirrors the Wikipedia GoF catalog: `creation|structural|behavioral/<pattern>/`.
  A new pattern goes in `designpatterns/src/main/kotlin/com/sinlov/kotlin/design/patterns/<category>/<pattern>/`
  with a matching test under `designpatterns/src/test/kotlin/...`; existing diagrams live at
  `designpatterns/src/main/resources/com/sinlov/kotlin/design/patterns/<category>/<pattern>/` (not every
  pattern has one). Most diagrams are named `<Pattern>_pattern.drawio`;
  `behavioral/chainofresponsibility/Chain-of-responsibility.drawio` is an exception, and
  `behavioral/interpreter` has a diagram with no code yet.
- Both modules contain their own `src/main/java/com/sinlov/kotlin/.../BaseMock.java` and
  `src/test/java/com/sinlov/kotlin/.../BaseMockTest.java` — a trivial Java class plus a JUnit 4 test,
  not real logic or Kotlin interop plumbing.
- Both modules contain their own copy of `src/test/java/temp/`: `TestTemp.java` is an abstract
  JUnit 4 base class and `RandomString.java` is a static helper. Neither is a test class. Real tests
  live in `src/test/kotlin/` (Kotest) and `src/test/java/.../BaseMockTest.java` (JUnit 4).

## Commands

`make` is the documented entrypoint (`make help`), but it only wraps `./gradlew` — use either.

```bash
make help                              # list every target
make init                              # -> ./gradlew buildEnvironment --warning-mode all
make dashboardTest designpatternsTest  # all tests
make ci                                # clean + test --info for both modules

./gradlew :dashboard:test                                    # one module
./gradlew :dashboard:test --tests "com.sinlov.kotlin.foundation.string.StringOperatorTest"
./gradlew :dashboard:test --tests "com.sinlov.kotlin.foundation.string.StringOperatorTest.split"  # one Kotest test
./gradlew :dashboard:jacocoTestReport                        # -> dashboard/build/reports/jacocoHtml
./gradlew :dashboard:dependencies --configuration testRuntimeClasspath
```

- `buildEnvironment` is a **built-in Gradle task**, not one this repo defines; it prints the root
  project's buildscript dependencies. It is the repo's "does it even configure?" smoke check.
- `--tests` filtering works on Kotest specs: passing a class keeps the whole spec, appending
  `.<testName>` narrows to one test (the rest report SKIPPED). Verified with `StringOperatorTest.split`.
- `make dep` is an alias for `make init`. `make ci` is `designpatternsTestInfo dashboardTestInfo`; each
  depends on that module's `clean` and reruns tests with `--info`. Neither `dep` nor `ci` is listed
  by `make help`. GitHub workflows call `./gradlew` directly, not `make`.
- Per-module make targets live in `dashboard/z-gradle.mk` / `designpatterns/z-gradle.mk`
  (`make dashboardTasks`, `make designpatternsPiTest`, …); shared ones in `z-gradle-base.mk`.

## Toolchain

- Gradle wrapper **7.3** (`gradle/wrapper/gradle-wrapper.properties`); CI runs JDK **17.0.15**.
- Bytecode target is **Java 11** (`build.gradle` sets `sourceCompatibility`/`jvmTarget` 11) even
  though the build itself runs on JDK 17. `gradle/code_quality/detekt.gradle` sets
  `tasks.detekt.jvmTarget = "1.8"`.
- Kotlin Gradle plugin **1.6.21** (root `build.gradle` classpath). `config.gradle` defines
  `kotlin_version = "1.8.21"` and `kotlin_depend`, but both modules comment out that dependency, so
  the stdlib comes transitively (currently resolves 1.7.10). `config.gradle` also pins kotest
  **5.5.5** and spek **2.0.9**.
- **Every build prints** `'kotlin.experimental.coroutines' option does nothing since 1.5.0 release` —
  it comes from `kotlin { experimental { coroutines "enable" } }` in the root `build.gradle`. It is
  harmless noise; don't "fix" it while doing unrelated work.
- `gradle.properties` sets `org.gradle.caching=true`, so tasks are often restored from cache and print
  `UP-TO-DATE` / `FROM-CACHE`. Use `--rerun-tasks` (or `clean`) when you need a genuine re-execution.

## Testing conventions

- Kotest 5 specs in `src/test/kotlin`: `StringSpec`, `FunSpec`, and `ShouldSpec` (and some tests use
  `beforeTest` setup); assertions via `io.kotest.matchers.shouldBe`, `shouldThrow`, etc. JUnit 4 tests
  in `src/test/java` run through the vintage engine (`testRuntimeOnly`).
- Both modules call `useJUnitPlatform()`; the spek2 engine line is commented out.
- `kotlinx.coroutines` is **not declared** as a dependency — it resolves transitively through
  `kotest-runner-junit5` (1.6.4) for the test classpath. That is enough for the coroutine tests;
  coroutine code in `src/main` will not compile until the dependency is added explicitly.
- Module dependency versions live in `config.gradle` (`ext` maps `test_implement`, `base_depend`,
  `kotlin_depend`, `security_depend`). Modules reference them as
  `test_implement["io.kotest:kotest-runner-junit5"]` — never inline literal versions there.
  Exception: plugin/buildscript versions are hardcoded in the root `build.gradle` (Kotlin 1.6.21,
  pitest 1.5.1, detekt 1.15.0), and detekt/jacoco tool versions live in their scripts
  (`gradle/code_quality/detekt.gradle`, `gradle/jacoco/jacoco-simple.gradle`).

## Known-broken — verify before blaming your change

None of these are run by CI, so they fail silently in the background.

- **detekt**
  - `:designpatterns:detekt` is broken by missing config: `gradle/code_quality/designpatterns/` does
    not exist, so `detekt.yml` and `baseline.xml` referenced by
    `${rootDir}/gradle/code_quality/${projectDir.name}/...` are missing.
  - `:dashboard:detekt` has a config, but the baseline
    (`gradle/code_quality/dashboard/baseline.xml`) suppresses only one issue and it targets
    `designpatterns`' `KotlinVariable.kt`, not a dashboard file; expect style findings
    (MagicNumber, NewLineAtEndOfFile, FunctionOnlyReturningConstant,
    UtilityClassWithPublicConstructor, …).
  - detekt 1.15.0's HTML report needs `org.jetbrains.kotlinx:kotlinx-html-jvm:0.7.2`, which is
    **404 on Maven Central** (verified on repo1/repo.maven.apache.org); only jcenter-proxying mirrors
    (e.g. aliyun/huaweicloud/tencent) carry it. With only `mavenCentral()` declared,
    `:module:detekt` cannot resolve its own dependencies. Un-commenting the
    `plugins.gradle.org/m2` repo at `build.gradle:16` is *not* sufficient.
  - Baseline regeneration commands are documented in `gradle/code_quality/README.md`.
- **pitest** — `config.gradle` pins `io.kotest:kotest-plugins-pitest:4.4.3` (Kotest **4**) while the
  project runs Kotest **5.5.5**, so `make dashboardPiTest` / `:module:pitest` dies with
  `NoClassDefFoundError: io/kotest/core/spec/DescriptionKt`.
- **coverage gate** — `jacocoTestCoverageVerification` (minimum 0.2) exists in
  `gradle/jacoco/jacoco-simple.gradle` but both `finalizedBy` lines are commented out (lines 55 and 66),
  so coverage never fails a build. Run the task explicitly to check it.
- **kapt** — `kotlin-kapt` + `dagger-compiler:2.23.2` are applied in both modules, but no source uses
  Dagger. The `kapt*` tasks are pure overhead and emit a non-incremental processor warning; don't be
  surprised by them in the task list.

## Conventions

- **Conventional commits are required.** CI derives the release version from the commit message
  (`version.yml` runs `convention-change/conventional-version-check`; `deploy-tag.yml` publishes a
  GitHub release on `refs/tags/*`). Use `feat:`, `fix:`, `docs:`, `build:`, `test:`, `ci:` with an
  optional scope, e.g. `test(coroutine): add basic coroutine test cases`.
- Branch names CI listens to: `main`, `release-*`, `*-feature-*`, `*-enhancement-*`, `*-hotfix-*`,
  `*-bug-*`, `*-documentation-*`, `BF-*`, `FE-*`, `PU-*`, `DOC-*`. Pull requests target `main`
  (see `.github/pull_request_template.md`).
- CI workflows: `ci.yml` (trigger + orchestration on the branch patterns above, plus tags),
  `gradle-matrix.yml` (JDK 17.0.15 on macOS/Windows/Ubuntu: `buildEnvironment --warning-mode all`,
  then `designpatterns:clean designpatterns:test --info`, then `dashboard:clean dashboard:test --info`),
  `gradle-codecov.yml` (tests + `jacocoTestReport` → Codecov on `main` push/PR),
  `version.yml`, `deploy-tag.yml`.

## Reference files

- `z-gradle-base.mk`, `dashboard/z-gradle.mk`, `designpatterns/z-gradle.mk` — make target definitions.
- `config.gradle` — dependency version catalogue shared by both modules.
- `gradle/code_quality/README.md` — detekt setup and baseline regeneration.
- `gradle/unit_test/PiTest.md` — pitest notes.
- `README.md` — env/version table (note: it lists Java `1.17`, which is a typo for JDK 17; the wrapper
  pins Gradle 7.3).
