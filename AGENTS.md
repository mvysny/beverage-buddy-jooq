# Beverage Buddy (JOOQ) — AGENTS.md

## What this is

This is a [Vaadin](https://vaadin.com/) example application.
A full-stack app: uses the H2 database instead of a dummy service; uses [JOOQ](https://www.jooq.org/)
to access the database. Requires Java 21+. Does not run on Spring.

## Promises

- **An example to learn from.** Each file demos a Vaadin Flow or JOOQ concept a reader can copy; clarity wins over cleverness.
- **No Spring.** A plain servlet app on Vaadin Boot; `db {}` stands in for Spring's transaction machinery.
- **Pure server-side Kotlin.** No hand-written JavaScript or TypeScript; the UI is Vaadin Flow components only.
- **Runs with zero setup.** In-memory H2, migrated and seeded at startup; `./gradlew run` is all it takes.

## Design docs

| File | Owns | Loaded |
|---|---|---|
| `README.md` | the pitch, the concepts demoed, how to run, why JOOQ versus jdbi-orm | — |
| `AGENTS.md` (this) | promises, invariants, the module map, conventions, commands | every turn |
| doc comments | what one symbol does and why it is shaped so | at the symbol |

Every fact lives in exactly one of these; the others link to it.

## Invariants

- **`CATEGORY.dao`, `REVIEW.dao` and `currentConfiguration()` run inside `db {}` only.** They read the thread-local connection and throw `IllegalStateException` outside it; a nested `db {}` joins the outer transaction.
- **The JOOQ POJOs and records in `backend/jooq/tables/` carry hand edits** — `ActivePojo` with its `dao()`, and constraints the schema can't express (`@NotBlank`, `@Min`/`@Max`). A `JooqGenerator` run overwrites them; diff and re-apply after regenerating.
- **Categories are deleted through `CATEGORY.dao`.** `CategoryDaoExt` nulls `REVIEW.CATEGORY` first; a raw `deleteFrom(CATEGORY)` hits the foreign key.

## Module map

Packages under `com.vaadin.starter.beveragebuddy`:

- *(root)* — `Main.kt` starts Vaadin Boot; `Bootstrap` wires the app at servlet start (Hikari + H2, Flyway, the `JooqGenerator` hook, demo data) and holds the Vaadin service init and `AppShell`.
- `backend.simplejooq` — JOOQ without Spring: `db {}` thread-local transactions, `ActivePojo` (validate + save/delete on a POJO), DAO extension functions.
- `backend.jooq` — JOOQ-generated tables, records, POJOs and DAOs (hand-edited, see Invariants).
- `backend` — the `*DaoExt` finders behind `CATEGORY.dao` / `REVIEW.dao`, demo data, the http4k REST endpoint at `/rest`.
- `ui` — `MainLayout`, the shared editor-dialog frame, the JOOQ-backed `DataProvider`s.
- `ui.categories`, `ui.reviews` — one routed list view, its editor dialog and its row `DataProvider` each.

Resources: Flyway SQL in `src/main/resources/db/migration`; CSS in `src/main/resources/webapp`.

`Procfile`, `system.properties`, the `stage` task — what a Heroku buildpack reads, v-herd.app's included ([Shepherd's guide](https://mvysny.github.io/shepherd-traefik/user/prepare-your-repo.html)); `settings.gradle.kts` names the project, so the Procfile's path holds in any folder.

## Conventions

- **Kotlin, Vaadin Flow on Vaadin Boot.** Servlet pieces register by annotation (`@WebListener`, `@WebServlet`); the Vaadin init listener through `META-INF/services`.
- **UI in Karibu-DSL.** Views are `KComposite`s built in `ui { … }`.
- **DB-backed Grids and ComboBoxes page through a JOOQ `DataProvider`** — an `AbstractJooqDataProvider` subclass, or `TABLE.dataProvider`; joined data is a `*Row` data class fetched in one SELECT.
- **No DTOs.** JOOQ POJOs are bound straight into forms with `beanValidationBinder()`; their constraints are `@get:` jakarta.validation annotations.
- **The schema is Flyway migrations**, `V<NN>__<Name>.sql`; the JOOQ classes follow the schema, never the other way round.
- **Logging through SLF4J** to slf4j-simple, configured in `src/main/resources/simplelogger.properties`.
- **Tests are browserless and use the real DB.** UI and REST tests extend `AbstractAppTest`, which runs the real `Bootstrap` and wipes both tables around every test; no mocks.
- **Dependency versions live in `gradle/libs.versions.toml`**, except the Kotlin plugin's in `build.gradle.kts`.

## Commands

- `./gradlew run` — the app at http://localhost:8080 (or `main()` in `Main.kt` from the IDE).
- `./gradlew test` — all tests.
- `./gradlew test --tests 'com.vaadin.starter.beveragebuddy.ui.CategoriesListTest'` — one class; `--tests '*CategoriesListTest.grid*'` — matching methods.
- `./gradlew clean build -Pvaadin.productionMode` — production build into `build/distributions/beverage-buddy-jooq.tar`; what CI runs (`.github/workflows/gradle.yml`, Ubuntu and Windows × JDK 21 and 25).
- `./gradlew stage` — what a Heroku buildpack runs: production, installed into `build/install/beverage-buddy-jooq`, which the `Procfile` starts.
- `docker build -t test/beverage-buddy-jooq:latest .` — the production image (`Dockerfile`).
- `design/verify_design_tripwires.sh` — checks this doc layer; CI runs it in a job of its own.

## Skills this project follows

- **Component-oriented:** self-sufficient views that call `db {}` directly, no MVC layers; the `cop` skill has the rules.
- **Vaadin Boot app:** a Vaadin Flow app on embedded Jetty from a plain `main()`, no Spring; the `vaadin-boot-app` skill.
- **Browserless UI tests:** Karibu-Testing's `_get` / `_click` / `_setValue` on a `MockVaadin` UI; the `karibu-testing` skill.

## Maintenance of this file

Loaded every turn; cap 34 KB. Over it, in this order:
delete what has no home — status, history, class lists, what the code already says; trim
each line to its fact plus one clause and send the explanation home — why →
`design/decisions.md`, how across symbols → `design/architecture.md`, how in one symbol →
its doc comment, what upstream does → `design/research.md`; only then a module's own
`AGENTS.md`, peripheral modules first, never the core. Never paraphrase a lazy entry into a
line here. `design/verify_design_tripwires.sh` checks the cap and the cites.
