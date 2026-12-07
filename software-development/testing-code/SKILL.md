---
name: testing-code
description: Instructions for executing code safely, structuring layered software test suites, writing inline refactor checks, and marking AI-generated tests; use when designing, writing, or running tests. Do not use for writing production implementation code; use writing-code instead.
---

# Testing Code

Instructions for requesting execution permission, structuring test suites across six verification layers, verifying refactors with inline checks, and labeling agent-authored tests. Use this skill when designing, writing, or running tests.

- **Request permission before running code or tests:** Prompt the user for explicit permission before executing any project code being worked on or running tests.
- **Follow a layered testing workflow:** Design and organize test suites using this sequence:
  1. **Inspect target code:** Identify the language, existing test frameworks, public interfaces, invariants, and external boundaries before writing tests.
  2. **Select applicable layers:** Choose only the verification layers below that match the code's risk profile instead of forcing every layer onto trivial code.
  3. **Separate fast and heavy suites:** Place fuzz targets and heavy integration tests in dedicated directories or behind feature flags so fast deterministic tests (unit, regression, and small property runs) stay under a second during local development.
  4. **Name tests by behavior:** Name each test after the invariant, contract, or scenario being verified rather than the method name alone.
- **Apply fuzzing for crash safety:** Use unstructured or structure-aware fuzzing (`cargo-fuzz`, `atheris`, `jazzer`, `go test -fuzz`) on parsers, deserializers, state machines, FFI boundaries, and functions accepting untrusted or complex inputs. Assert that arbitrary, malformed, or adversarial inputs always return a valid output or handled error rather than panicking, crashing, hanging, leaking memory, or triggering undefined behavior.
- **Apply property-based testing for domain invariants:** Use a property testing framework (`proptest`, `quickcheck`, `hypothesis`, `fast-check`) for data structures, encoders and decoders, sorting or filtering logic, numerical routines, and domain transformations. Assert universal laws such as round-trip identity (`decode(encode(x)) == x`), idempotence (`f(f(x)) == f(x)`), and conservation invariants without duplicating production logic inside the test—test algebraic laws or a simpler brute-force reference model instead.
- **Apply differential testing for implementation equivalence:** When refactoring an algorithm, optimizing against a simple reference oracle, or verifying cross-platform or cross-version parity, feed identical generated or curated inputs to both implementations and assert equal outputs (or equality within a defined floating-point tolerance).
- **Write crisp unit tests for core behavior:** Test core business rules, specific edge cases, error messages, and typical happy-path usage through public module interfaces with concrete inputs and exact expected outputs. Keep unit tests small, isolated, deterministic, and fast (millisecond runtime), and avoid mocking internals.
- **Write integration tests across real boundaries:** Verify interactions across storage layers, API endpoints, IPC or CLI boundaries, and multi-component pipelines by exercising real boundaries—such as temporary directories, real serialized payloads, or an in-memory or temporary SQLite/Postgres instance—rather than mocked interfaces to catch schema, serialization, and protocol mismatches.
- **Lock in permanent regression tests:** For every bug fix, public API or format version bump, and minimized fuzz or property counterexample, convert the reproduction into a permanent, named deterministic test or golden fixture file so fixed bugs do not reappear and contracts remain backwards-compatible.
- **Write inline regression tests for quick refactor checks:** Run small ad-hoc inline regression tests in the terminal during active refactoring to verify immediately that behavior remains invariant before committing permanent differential or regression tests.
- **Comment AI-generated tests:** Add a comment directly above every test written by an agent stating `//AI-GENERATED TEST` using the language's comment syntax.
  - Example:
    ```py
    # AI-GENERATED TEST
    ```
