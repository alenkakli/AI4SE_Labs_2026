# Dragon Rider Repository

This is the root of Dragon Rider, a Java feature-toggle library organized as a Maven multi-module project. The parent `pom.xml` targets Java 8 and UTF-8; preserve these compatibility settings unless a task explicitly requires otherwise.

- Before changing behavior, inspect the affected module's `pom.xml`, nearby implementation, tests, and any module README.
- Keep module boundaries and established public APIs stable. Prefer small changes in the owning module.
- Production code is under `src/main`; tests and fixtures are under `src/test`. Follow existing package and test conventions.
- Validate a change with the smallest relevant Maven test/build command; use the root reactor when changes cross modules.