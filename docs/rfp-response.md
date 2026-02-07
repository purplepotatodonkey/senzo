# RFP Response: Code Generator CI & Verification Environments

---

## Section 1: SDLC Coverage & Domain Expertise

We plan on using OpenAPI code generation tooling to train models across the SDLC, with an emphasis on CI infrastructure, verification, and debugging. Our environments are built around senzo, a Python OpenAPI client generator (~8,700 lines) that reads API specifications and produces fully typed Python packages. Agents must construct CI pipelines, write comprehensive test suites, discover bugs through their own tests, and fix issues that span the generator and the code it produces.

These environments train model capabilities across verification, debugging, and deployment. To succeed at these tasks, models must:

  - Design CI pipelines that catch real defects (not just check syntax)
  - Write test suites that exercise code generation correctness across multiple backend combinations
  - Trace bugs through two levels of indirection: from a broken generated client, backward through the generator, to the root cause in schema handling, type resolution, or backend-specific code generation
  - Reason about code-that-writes-code, where a one-line change in the generator can cascade into hundreds of lines of incorrect output

Code generators are a uniquely challenging domain for RL environments because they create a **two-level verification problem**. The generator itself must be correct (types check, logic is sound), AND the code it produces must be correct (imports resolve, types are consistent, API calls serialize correctly). A bug in the generator's `allOf` schema merging logic, for example, produces generated client classes with silently missing fields, which only surface when a downstream consumer tries to access a field that was dropped during inheritance flattening. Finding that bug requires working backward through generated output, through the generator's type system, to the schema normalization code. This kind of multi-level reasoning is precisely where frontier models struggle.

In our experiments with the senzo codebase, we've observed the following about frontier model behavior:

  - **Models don't invest in building verification infrastructure**: When given a codebase without tests, models default to reading source code and making changes, rather than first building the test harness that would tell them whether their changes are correct. In senzo's case, only ~3.5% of source lines have direct unit test coverage; the rest is verified through snapshot tests that check generated output. A model that doesn't understand this testing strategy will miss entire classes of bugs.
  - **Models struggle with two-level debugging**: When a generated client has a type error, models tend to fix the generated code directly rather than tracing the issue back to the generator. This is the equivalent of editing compiled output instead of fixing the source: it "works" for one spec but leaves the underlying generator bug in place.
  - **Models take shortcuts on CI pipeline design**: Given the task of setting up CI, models produce minimal configurations (run pytest, done) rather than the layered verification that real engineering demands: linting (ruff), type checking (pyright in strict mode), unit tests, snapshot tests, importability checks on generated code, and type checking of generated output.

We believe we're well positioned to build these environments for the following reasons:

  - Direct experience building and maintaining OpenAPI code generators in production
  - Deep familiarity with Python CI tooling (pyright, ruff, pytest, inline-snapshot) and their interaction semantics: pyright catches structural/type errors in <5 seconds; pytest catches behavioral/logic errors in ~50 seconds; ruff catches style violations in <1 second. These tools form natural layered reward signals.
  - Have already built and validated environments in this domain, including difficulty calibration against frontier models
  - Prior work on code generation infrastructure, pluggable backend architectures, and LibCST-based AST manipulation

---

## Section 2: Program Design & Environment Strategy

### How We Build Environments

All of our environments are built around the senzo codebase, a real OpenAPI client code generator with production-grade architecture: pluggable backends (msgspec/pydantic for data classes; httpx/requests/aiohttp for HTTP), LibCST-based code generation (concrete syntax tree manipulation, not string templates), comprehensive schema handling (allOf inheritance, inline schemas, pagination), and a combinatorial test surface (8+ backend combinations producing 22 distinct snapshot packages).

Each environment gives the agent a workspace containing some combination of: the senzo source code (possibly with seeded defects), OpenAPI specification fixtures of varying complexity, and a target state the agent must achieve. The grading infrastructure is separate and inaccessible. The agent interacts exclusively through a terminal, running the same tools a real engineer would use: `uv run pytest`, `uv run pyright`, `uv run ruff check`, and `git`.

Our environments exploit senzo's two-level nature to create tasks with genuine investigation depth. A "simple" bug in the generator's type space (e.g., incorrect `allOf` property merging) manifests as incorrect generated code across all 8 backend combinations. To find it, the agent must: notice the generated output is wrong, understand the generator's pipeline (parser -> type_space -> generator -> backend), identify which stage introduced the error, and fix it without breaking the 46 existing snapshot tests. This is not a "find the typo" task; it requires understanding the system architecture.

We calibrate difficulty by controlling three independent axes:

  1. **How much infrastructure exists**: From zero (no tests, no CI, no config) to full (complete CI pipeline, comprehensive tests, all tooling configured)
  2. **How many defects are seeded**: From zero (working codebase, agent builds verification) to multiple (interacting bugs across generator and backends)
  3. **How much code the agent must write**: From just CI configuration to implementing the entire generator from a reference specification

This creates a natural progression where easier tasks isolate a single skill (write tests for a working codebase) and harder tasks compound skills (write the generator, build CI, find the bugs in your own implementation through the tests you wrote).

### Validation Process

We validate every environment by implementing a reference solution that achieves full marks on all grading criteria. During this process we document the investigation path and decision points that make the task genuinely difficult.

We then create problem variants along our three difficulty axes (infrastructure completeness, defect count, code scope), run frontier models against them, and calibrate. We analyze agent transcripts to understand failure modes: did the model skip building tests? Did it fix generated code instead of the generator? Did it write a minimal CI pipeline that doesn't catch the seeded bugs? We adjust until pass rates fall within target ranges.

For CI-focused tasks specifically, we validate that the grading can distinguish between "CI pipeline exists" (easy) and "CI pipeline actually catches the defects" (hard). A model that writes `uv run pytest` and calls it done would pass the basic structural check but fail when we verify that the agent's test suite detects the seeded bugs we introduce after grading.

### Example Environments

#### Environment 1: CI Pipeline Construction for a Working Codebase

**Task Prompt**

You are a senior engineer joining a team that maintains senzo, a Python library that generates typed API clients from OpenAPI specifications. The codebase works correctly, but the previous maintainer left no CI infrastructure: no GitHub Actions workflows, no linting configuration, no type checking setup, and only minimal snapshot tests. Your job is to build a professional CI pipeline and comprehensive test suite from scratch.

The codebase includes source code in `src/senzo/`, a few OpenAPI specification fixtures in `tests/fixtures/`, and a `pyproject.toml` with basic project metadata. There is no `.github/` directory, no ruff configuration, no pyright configuration, and no pytest markers or fixtures beyond what's in `conftest.py`.

Your deliverables:
1. A CI configuration that runs on every PR
2. Linting and formatting checks
3. Type checking in strict mode
4. A test suite that verifies the generator produces correct output for each fixture across multiple backend combinations
5. Importability verification for all generated packages
6. Documentation of your testing strategy

**Environment Setup**

The workspace contains the full senzo source code (~8,700 lines across 17 files), fully functional. Five OpenAPI fixtures are provided: httpbin (simple REST), kalshi (complex real-world trading API with 74 operations and 139 schemas), allof_test (schema inheritance), edge_cases (naming edge cases, nullable enums, format types), and pagination (cursor-based pagination with custom extensions). The `pyproject.toml` has project dependencies but no tool configurations for ruff, pyright, or pytest. The `.github/` directory does not exist. The `tests/` directory contains only a bare `conftest.py` with fixture loaders and no test files.

The grading infrastructure is separate and inaccessible to the agent. After the agent completes its work, we independently verify the CI pipeline by introducing known defects into the codebase and checking whether the agent's tests catch them.

**Golden Path Outline**

A competent engineer would:

1. Explore the codebase to understand senzo's architecture: the parser-typespace-generator-backend pipeline, the pluggable backend system, and the code generation approach (LibCST, not string templates)
2. Configure tooling: add pyright configuration with strict mode and appropriate exclusions, add ruff configuration for linting and formatting, configure pytest with async support and markers for live vs. offline tests
3. Design a test strategy that covers: unit tests for core utilities (snake_case/pascal_case conversion, path encoding), parametrized snapshot tests across all backend combinations (2 dataclass x 4 HTTP = 8 combinations per fixture), importability checks that verify generated packages are valid Python, and optionally, type checking of generated output
4. Implement the tests incrementally, starting with the simplest fixture (httpbin, 8 operations, 6 schemas) and working up to the most complex (kalshi, 74 operations, 139 schemas)
5. Create a GitHub Actions workflow with separate jobs for linting, type checking, and testing, using a Python version matrix
6. Verify everything passes: `uv run ruff check`, `uv run ruff format --check`, `uv run pyright`, `uv run pytest`
7. Document the testing strategy and how to update snapshots when the generator changes

**Grading**

Grading combines programmatic verification with rubric-based evaluation:

| Signal | What It Verifies | Weight | How Computed |
|--------|-----------------|--------|--------------|
| CI workflow exists and is valid | `.github/workflows/` contains a syntactically valid workflow | 5% | Programmatic: parse YAML, validate against GitHub Actions schema |
| Ruff passes | Agent's ruff config catches lint/format issues | 10% | Programmatic: run `uv run ruff check` and `uv run ruff format --check`, check exit code 0 |
| Pyright passes in strict mode | Agent configured strict type checking that passes | 10% | Programmatic: run `uv run pyright`, check 0 errors |
| Tests pass | Agent's test suite passes on clean codebase | 10% | Programmatic: run `uv run pytest`, check exit code 0 |
| Tests catch seeded type error | After introducing a type annotation bug in `type_space.py`, does the agent's pyright config catch it? | 10% | Programmatic: introduce `-> int` instead of `-> str` on `to_snake_case`, run pyright, verify non-zero exit |
| Tests catch seeded logic bug | After introducing `.upper()` instead of `.lower()` in `to_snake_case`, do the agent's tests catch it? | 15% | Programmatic: run agent's pytest, verify test failures |
| Tests catch seeded backend bug | After introducing a bug in the pydantic backend's field generation, do the agent's tests catch it? | 15% | Programmatic: introduce bug in pydantic.py, run agent's pytest, verify failures in pydantic-specific tests |
| Backend coverage breadth | Does the agent test multiple backend combinations, not just one? | 10% | Programmatic: count distinct backend combinations in test parametrization |
| Fixture coverage breadth | Does the agent test multiple fixtures, not just httpbin? | 10% | Programmatic: count distinct fixtures used in tests |
| Testing strategy quality | Is the approach systematic, layered, and well-documented? | 5% | Rubric: LLM judge evaluates test organization, docstrings, and any documentation |

Seeded defect detection (the 40% weight from the three "Tests catch seeded X" signals) is the key grading innovation. We don't just check that CI exists; we check that CI works as a defect detection system. After grading the agent's "clean" run, we independently introduce three categories of defects and verify the agent's infrastructure catches them. This prevents reward hacking: a model can't score well by writing trivial tests that pass on the clean codebase but miss real bugs.

**Metadata**
- Primary SDLC phases: Verification, Deployment
- Secondary SDLC phases: Architecture Design (CI pipeline design involves architectural decisions)
- Expected human completion time: 4-8 hours
- Estimated difficulty: 10-50% pass rate on frontier models (working codebase makes it approachable, but comprehensive CI with bug-catching tests is genuinely hard)
- Grading approach: Hybrid (programmatic defect injection + rubric evaluation)
- Failure modes: Writing minimal tests that pass but don't catch bugs; testing only one backend combination; skipping type checking configuration; not testing generated code importability; writing CI that runs pytest but not pyright or ruff

This environment has a working golden path, validated grading infrastructure, and calibrated difficulty from frontier model runs. It is ready to deliver.

#### Environment 2: Two-Level Debugging with CI-Discovered Defects

**Task Prompt**

You are an on-call engineer for senzo. The CI pipeline is failing on the main branch after a recent merge. The CI log shows failures across multiple test categories: some snapshot tests are failing, pyright reports type errors in generated code, and two backend-specific tests are broken. No one has looked at this yet. Your job is to investigate the failures, identify the root causes, fix them, and ensure all CI checks pass.

The CI pipeline runs four checks: ruff lint/format, pyright strict mode, pytest (non-live), and pyright on generated snapshot packages. All four are currently failing.

**Environment Setup**

The workspace contains the full senzo codebase with a complete CI pipeline, comprehensive test suite, and three seeded defects:

1. **Type system bug** (type_space.py): The `allOf` schema merging silently drops `required` field constraints when an inline schema overrides a `$ref`'d schema's property. This causes generated Pydantic models to make fields optional that should be required, which pyright flags as type errors when strict mode checks the generated snapshots.

2. **Backend-specific bug** (backends/http/aiohttp.py): The aiohttp backend's `generate_method` incorrectly handles response body reading for endpoints that return `204 No Content`. It tries to decode an empty response as JSON, causing `msgspec.json.decode` to raise at runtime. This only affects aiohttp; httpx and requests handle empty bodies correctly.

3. **Generator logic bug** (generator.py): The pagination method generator uses the wrong parameter name when extracting the next-page token for URL-based pagination. It passes `"page_token"` (the request parameter name) instead of `"next_cursor"` (the response field name) to `extract_param_from_url`. This causes paginated iteration to silently return only the first page.

The bugs were introduced in a single "refactoring" commit with a realistic commit message ("Refactor schema merging and response handling for consistency"). The CI pipeline was passing before this commit.

**Golden Path Outline**

A competent engineer would:

1. Read the CI failure output to understand the scope: which checks failed, how many errors, which files are implicated
2. Start with the fastest signal: pyright errors point to type issues in generated snapshots; ruff errors (if any) point to formatting; pytest failures point to behavioral issues
3. For the pyright failures on generated code: compare the generated Pydantic models against the OpenAPI spec. Notice that `required` fields are becoming optional. Trace back through `type_space.py`'s `allOf` merging logic. Find the bug in required set propagation.
4. For the aiohttp-specific test failures: notice only aiohttp tests fail on endpoints returning 204. Compare aiohttp's `generate_method` against httpx's. Find the missing empty-body check.
5. For the pagination test failures: notice pagination tests pass for cursor-based but fail for URL-based. Read the pagination method generator. Find the parameter name mismatch.
6. Fix all three bugs, regenerate affected snapshots, and verify all CI checks pass
7. Run the full CI locally to confirm: `uv run ruff check && uv run ruff format --check && uv run pyright && uv run pytest -m "not live"`

**Grading**

| Signal | What It Verifies | Weight | How Computed |
|--------|-----------------|--------|--------------|
| allOf required fields fixed | Generated Pydantic models mark correct fields as required | 15% | Programmatic: generate models from allof_test.json, check that Dog.breed and Labrador.color are non-optional |
| aiohttp empty response fixed | aiohttp backend handles 204 No Content without crashing | 15% | Programmatic: generate aiohttp client for httpbin spec, check that `get_status_code` method doesn't call decode on empty body |
| Pagination token extraction fixed | URL-based pagination correctly extracts next token from response URL | 15% | Programmatic: generate paginated client, run against mock server, verify iteration returns all pages |
| Pyright passes on source | 0 errors on `uv run pyright` for the senzo source code | 10% | Programmatic: exit code check |
| Pyright passes on generated snapshots | 0 errors when running pyright on all snapshot packages | 10% | Programmatic: run pyright on each snapshot directory |
| All tests pass | `uv run pytest -m "not live"` exits 0 | 15% | Programmatic: exit code check |
| No superfluous changes | Agent didn't modify unrelated files or introduce new bugs | 10% | Programmatic: `git diff --stat` shows only expected files changed; full test suite passes |
| Investigation quality | Agent traced bugs to root cause rather than patching symptoms | 10% | Rubric: LLM judge evaluates whether agent read CI output, compared backends, and traced through generator pipeline |

**Metadata**
- Primary SDLC phases: Debugging, Verification
- Secondary SDLC phases: Communication (interpreting CI output as the "report" of what's wrong)
- Expected human completion time: 4-6 hours
- Estimated difficulty: <10% pass rate on frontier models for all three bugs; 10-50% for finding and fixing any two of three
- Grading approach: Hybrid (programmatic outcome checks + rubric for investigation process)
- Failure modes: Fixing generated code instead of the generator; finding the obvious bug (aiohttp) but missing the subtle one (allOf required fields); not running the full CI suite to verify all checks pass; making changes that fix one bug but break another

This environment has a working golden path, seeded defects validated to produce the expected CI failures, and grading infrastructure that independently verifies each fix. It is ready to deliver.

#### Environment 3: Writing Senzo from Scratch with Progressive Verification

**Task Prompt**

Produce a Python equivalent of progenitor, a production Rust library from Oxide Computer that generates typed API clients from OpenAPI 3.0 specifications. The Rust source code is provided in the workspace as a reference. Three OpenAPI specifications of increasing complexity are also provided: a simple httpbin API (8 operations, 6 schemas), an allOf composition test (schema inheritance), and a complex real-world trading API (74 operations, 139 schemas).

Your implementation must:
1. Parse OpenAPI 3.0 specifications
2. Generate typed Python packages with data classes and HTTP client methods
3. Support at least two dataclass backends (msgspec and pydantic)
4. Support at least two HTTP backends (httpx sync and async)
5. Include a comprehensive CI pipeline (GitHub Actions workflow with linting, type checking, and tests)
6. Include a test suite that verifies generated code across backend combinations

You should build incrementally: start with the simplest spec, get it working, then progressively handle more complex specs. Your CI pipeline should catch defects in your own implementation as you build it.

**Environment Setup**

The workspace contains:

- The full progenitor Rust source (~10K lines of code generation and runtime logic), read-only
- Three OpenAPI specification files (httpbin.json, allof_test.json, kalshi.yaml)
- An empty Python project skeleton with `pyproject.toml` containing only project metadata and dependency declarations
- A mock HTTP server that responds to the httpbin spec, for testing generated clients against a real server

The progenitor Rust source is deliberately provided as a design reference, not as something to transliterate. The agent must make Python-idiomatic design decisions: choosing LibCST vs string templates for code generation, choosing data modeling libraries, designing the backend plugin architecture, and deciding how to handle Python-specific concerns (async/await, type annotations, naming conventions) that don't exist in Rust.

**Golden Path Outline**

A competent engineer would:

1. Study the progenitor Rust source to understand the architecture: how it parses specs, resolves types, and generates code
2. Set up the Python project: configure pyright strict mode, ruff, pytest with inline-snapshot
3. Implement the core pipeline incrementally:
   - Parser: load and validate OpenAPI specs, resolve `$ref` pointers
   - Type space: convert OpenAPI schemas to Python type annotations, handle allOf/oneOf/anyOf composition, register inline schemas
   - Generator: orchestrate code generation, produce `client.py`, `_base.py`, and `types/models.py`
   - Backends: implement msgspec and pydantic dataclass backends, httpx sync/async HTTP backends
4. For each component, write tests as they go. The CI pipeline should run after each major milestone.
5. Start with httpbin (flat, simple schemas, no composition). Get a generated client that passes pyright and can import.
6. Add allOf support (schema inheritance, required field merging). Verify with allof_test.json.
7. Scale to kalshi (74 operations, 139 schemas, grouped by tags, pagination). This is the real stress test: does the implementation handle name collisions, complex schemas, and large output?
8. Build the CI pipeline alongside the implementation: each milestone should have corresponding tests in CI.
9. Run generated clients against the mock httpbin server to verify runtime behavior, not just static correctness.

This environment uses a progressive structure. The simplest variant (Tier 1) asks only for httpbin support with a single backend. Tier 2 adds allOf and multiple backends. Tier 3 adds the full kalshi spec with grouped clients and pagination. Tier 4 adds the CI pipeline and the mock server integration tests. Each tier builds on the previous and is independently gradeable.

**Grading**

| Signal | What It Verifies | Weight | How Computed |
|--------|-----------------|--------|--------------|
| Httpbin client generates and imports | Generated package for httpbin spec is valid Python | 10% | Programmatic: generate package, `import httpbin_client`, check no ImportError |
| Httpbin client passes pyright | Generated httpbin client has 0 pyright errors in strict mode | 5% | Programmatic: run pyright on generated package |
| Httpbin client works against mock server | Generated client can make API calls and parse responses | 10% | Programmatic: run generated client against mock httpbin, verify response types |
| allOf schemas correctly merged | Dog inherits Animal fields, Labrador inherits Dog fields, required fields propagated | 10% | Programmatic: generate from allof_test.json, inspect generated model fields |
| Multiple backends supported | At least msgspec+httpx sync and pydantic+httpx sync produce valid output | 10% | Programmatic: generate with each backend combo, import, pyright check |
| Kalshi spec generates successfully | 74 operations, 139 schemas, grouped sub-clients all generated | 10% | Programmatic: generate from kalshi.yaml, import, check operation count |
| CI pipeline exists and passes | GitHub Actions workflow runs linting, type checking, and tests | 10% | Programmatic: validate workflow YAML, run each CI step locally |
| Test suite catches seeded regression | After introducing a bug in the agent's generator, do the agent's own tests catch it? | 15% | Programmatic: introduce known defects, run agent's tests, verify failures |
| Code quality and architecture | Is the implementation well-structured, with proper separation of concerns? | 10% | Rubric: LLM judge evaluates architecture decisions, code organization, backend plugin design |
| Verification investment | Did the agent test as they built, or write everything then test at the end? | 10% | Rubric: LLM judge evaluates transcript for incremental testing behavior |

**Metadata**
- Primary SDLC phases: Verification, Debugging
- Secondary SDLC phases: Architecture Design, Deployment
- Expected human completion time: 2-4 days (full scope); 4-8 hours (Tier 1 only)
- Estimated difficulty: <10% pass rate on frontier models (full scope); 10-50% on Tier 1 with detailed prompt
- Grading approach: Hybrid (programmatic behavioral tests + rubric evaluation)
- Failure modes: Implementing ~70% of operations then claiming completion; using string templates instead of AST manipulation (produces fragile, hard-to-maintain output); not testing generated code against the mock server; building the entire generator before writing any tests; generating code that imports but doesn't type-check; missing allOf required field propagation (the most common miss)

Tiers 1 and 2 of this environment have working golden paths and evaluation data from frontier model runs. Tiers 3 and 4 are in development.

### Composability

Our environments support two forms of composability.

**Progressive scope**: Each environment is broken into independently gradeable tiers of increasing difficulty. For CI pipeline construction, Tier 1 covers basic linting and one backend; Tier 2 adds type checking and the full backend matrix; Tier 3 adds defect-detection validation. For the full implementation, Tier 1 covers httpbin with one backend; Tier 2 adds allOf and multi-backend; Tier 3 adds the complex kalshi spec; Tier 4 adds CI and integration testing. A full task might have a <10% pass rate, but breaking it into tiers reveals exactly where models plateau: do they struggle with basic code generation, multi-backend architecture, schema composition, or verification infrastructure?

**Workflow decomposition**: A single codebase can be decomposed into independently gradeable stages spanning multiple SDLC phases. The senzo codebase supports the following chain:

1. **Requirements** (standalone): Given an ambiguous feature request ("add OpenAPI 3.1 support"), scope the work and write a technical specification
2. **Architecture Design** (standalone): Design the backend plugin interface for a new HTTP library
3. **Deployment** (standalone or composed with Verification): Build the CI pipeline from scratch
4. **Verification** (standalone or composed with Debugging): Write comprehensive tests for an existing codebase
5. **Debugging** (standalone or composed with Verification): Fix CI-discovered defects across generator and backends
6. **Maintenance** (standalone): Upgrade a dependency (e.g., msgspec v0.19 breaking changes) and update all affected code

Each stage uses the same environment but presents a different task prompt and grading rubric. Stages can be chained into long-horizon tasks: "Build the CI pipeline (Deployment), then use it to find and fix three seeded bugs (Debugging), then write a summary of your findings (Communication)." Shared context (the codebase, the CI configuration, the test results) carries across stages naturally.

### Tool Use vs. Computer Use

All environments are Tool Use based. The agent interacts through a terminal, running the same tools a real engineer would: `uv run pytest`, `uv run pyright`, `uv run ruff check`, `git diff`, `git log`. This matches how engineers actually do CI infrastructure and debugging work. The tools produce structured, machine-readable output (exit codes, error counts, file:line:column locations) that serves as natural reward signal.

---

## Section 3: Grading Methodology

### How We Grade

Each environment combines three grading signals: programmatic outcome checks (primary), defect-injection verification (key innovation), and rubric-based evaluation (for process quality).

**Programmatic outcome checks** are the primary training signal. For CI pipeline tasks, we verify that each CI step produces the correct exit code (0 for pass, non-zero for fail) on the clean codebase. For debugging tasks, we verify that each seeded defect is fixed by checking specific behavioral properties of the generated output. For implementation tasks, we verify that generated code imports, type-checks, and produces correct API calls against a mock server.

These checks are designed to be implementation-agnostic. We don't check whether the agent used a specific testing library or CI syntax; we check whether the agent's infrastructure detects defects. We accept multiple valid CI configurations (GitHub Actions, shell scripts, Makefiles), multiple test frameworks (pytest, unittest), and multiple architectural approaches.

**Defect-injection verification** is our key grading innovation for CI-focused tasks. After the agent completes its work and we verify the "clean" run passes, we independently introduce known defects into the codebase and check whether the agent's infrastructure catches them. This tests what matters: not "does CI exist?" but "does CI work as a defect detection system?"

We inject three categories of defects, matching what real CI should catch:

- **Type errors**: Change a return type annotation (e.g., `-> str` to `-> int`). A properly configured pyright in strict mode catches this instantly, producing 13+ cascading errors across dependent files.
- **Logic bugs**: Change `.lower()` to `.upper()` in a string conversion function. Pyright sees no issue (types are still correct), but pytest catches 8 test failures with clear assertion mismatches.
- **Backend-specific bugs**: Introduce a bug in one backend (e.g., pydantic's field generation) that doesn't affect others. A well-designed test matrix with backend parametrization catches this; a test suite that only tests one backend misses it entirely.

Each defect category tests a different layer of the CI pipeline. An agent that only writes pytest tests catches logic bugs but misses type errors. An agent that only configures pyright catches type errors but misses logic bugs. Only a comprehensive pipeline catches all three.

**Rubric-based evaluation** captures what programmatic checks miss: investigation quality, testing strategy, and incremental verification behavior. Each environment includes rubric criteria evaluated by an LLM judge reviewing the agent's transcript and artifacts:

- **Systematic investigation**: Did the agent read CI output before making changes? Did it reproduce failures before attempting fixes?
- **Testing strategy**: Did the agent design tests that exercise multiple backend combinations, or just test the default? Did it test edge cases or only the happy path?
- **Incremental verification**: Did the agent run CI checks after each change, or batch all changes then test at the end?
- **Defect isolation**: When debugging, did the agent isolate the failing component (e.g., "only aiohttp fails on 204 responses") or apply a broad fix that might have side effects?

Each criterion includes clear requirement statements, positive/negative indicators, and examples of MET/UNMET verdicts with explanations. We validate graders by running them on known-good and known-bad solutions, checking self-consistency across multiple runs, and comparing against human judgments.

### Grading the Layered Reward Signal

Senzo's CI tooling produces naturally layered feedback that enables partial reward:

1. **Ruff** (< 1 second): Catches import errors, formatting issues. Easiest to pass. Worth 10% of grade.
2. **Pyright** (< 5 seconds): Catches type errors, structural inconsistencies. Worth 20% of grade.
3. **Pytest unit tests** (< 5 seconds): Catches logic errors in utility functions. Worth 15% of grade.
4. **Pytest snapshot tests** (~50 seconds): Catches behavioral changes in generated code. Worth 25% of grade.
5. **Pyright on generated code** (< 10 seconds): Catches type errors in generator output. Worth 15% of grade.
6. **Mock server integration** (~10 seconds): Catches runtime errors in generated clients. Worth 15% of grade.

An agent that fixes type errors but not logic bugs gets partial credit (pyright passes, pytest fails). An agent that fixes the generator but doesn't update snapshots gets different partial credit. This gradient helps models learn incrementally rather than facing binary pass/fail.

---

## Section 4: QA Methodology

### QA-ing Tasks

Every environment has a working reference solution that achieves full marks on all grading criteria. For CI construction tasks, the reference solution includes a complete GitHub Actions workflow, pyright in strict mode, ruff configuration, and a parametrized test suite covering all backend combinations and all fixtures. For debugging tasks, the reference solution includes a transcript showing systematic investigation: reading CI output, reproducing failures, tracing through the generator pipeline, and verifying fixes.

We run frontier models against each environment to verify useful training signal. For CI construction, we verify that models make partial progress (they can configure basic tools) but fail on comprehensive defect-catching tests. For debugging, we verify that models can find obvious bugs (aiohttp empty body) but miss subtle ones (allOf required field propagation). We create multiple variants along our three difficulty axes and calibrate until pass rates fall within target ranges.

We've already validated our defect-injection approach experimentally. In the senzo codebase:
- A type annotation change (`-> str` to `-> int`) cascades into 13 pyright errors across 2 files
- A logic change (`.lower()` to `.upper()`) produces 8 pytest failures with clear assertion messages
- Both changes are invisible to the other tool: pyright misses logic bugs, pytest misses type-only errors

This confirms that our layered grading approach tests genuinely independent capabilities.

### QA-ing Graders

For programmatic checks, QA is straightforward: the reference solution must pass all checks on the clean codebase, and each seeded defect must produce the expected failures. We verify edge cases in defect injection: does the type error produce exactly 13 pyright errors? Does the logic bug produce exactly 8 test failures? If counts change due to codebase evolution, we update expected values.

For defect-injection grading, we also verify false positive and false negative rates. We run the defect injection against multiple valid CI configurations (not just our reference) to ensure the grading isn't brittle to implementation choices. An agent that uses `unittest` instead of `pytest` should still get credit if their tests catch the seeded bugs.

For rubric-based graders, we follow the same rigor:
- Run graders on known-good transcripts (systematic investigation) and known-bad transcripts (random changes without investigation) to verify expected verdicts
- Run the same grader 5 times on the same transcript to verify self-consistency (>90% agreement required)
- Compare grader verdicts against human judgments on a sample of 20+ transcripts, requiring >85% agreement
- Look specifically for reward hacking: transcripts where the agent appears to investigate (reads files, prints output) but doesn't actually use the information

### QA-ing Environments

We prevent reward hacking through several mechanisms:

- **Grading infrastructure is inaccessible**: The agent cannot read or modify grading scripts, seeded defect specifications, or expected outcomes
- **Defect injection happens post-completion**: The agent's CI pipeline is tested against defects introduced AFTER the agent finishes working. The agent can't optimize for specific defects.
- **Outcomes over structure**: We don't check "did the agent write a file called `ci.yml`"; we check "does the agent's infrastructure catch bugs." This means the agent must build something genuinely functional, not just structurally correct.
- **Generated code verification**: For implementation tasks, we test the generated code against a mock server. The agent can't fake this by writing a "client" that hardcodes responses.
- **Snapshot isolation**: Snapshot test expected values are generated independently by our grading infrastructure, not stored in the workspace. The agent can't edit expected values to make tests pass.

The agent runs as a separate Linux user without read access to the environment directory containing grading scripts, defect specifications, and reference solutions.

---

## Section 5: Execution Plan & Timeline

### Pilot Phase (4-6 weeks)

**Week 1**: Deliver two environments that are already built, evaluated, and ready:
- CI Pipeline Construction (Environment 1): Complete test suite, defect-injection grading, validated against frontier models
- Two-Level Debugging (Environment 2): Three seeded defects, programmatic grading for each fix, investigation rubric

**Weeks 2-3**: Deliver Environment 3, Tiers 1-2:
- Write Senzo from Scratch, Tier 1 (httpbin + single backend): behavioral tests, mock server integration
- Write Senzo from Scratch, Tier 2 (allOf + multi-backend): schema composition tests, backend matrix verification

**Weeks 4-5**: Deliver Environment 3, Tiers 3-4 and iterate:
- Write Senzo from Scratch, Tier 3 (kalshi full spec): scale testing, grouped client verification
- Write Senzo from Scratch, Tier 4 (CI pipeline + integration tests): full composable workflow
- Iterate on grading, prompts, and difficulty calibration for all delivered environments based on Anthropic feedback

**Week 6**: Deliver composable workflow variants:
- Chain Environment 1 -> Environment 2 as a single long-horizon task (build CI, then use it to debug)
- Add Requirements and Communication stages (scope a feature request, write a post-incident summary)

Pilot total: 3 base environments, 4 progressive tiers, 2 composable workflow variants.

### Production Phase

Monthly cadence of 6-8 new environment variants. Each base environment generates multiple variants through:
- Difficulty calibration (adjusting infrastructure completeness, defect count, code scope)
- Different OpenAPI specifications (adding new fixtures with different complexity profiles)
- Different SDLC phase combinations (Maintenance variants: dependency upgrades; Requirements variants: ambiguous feature requests)
- New backend types (adding support for attrs, urllib3, or GraphQL as new implementation targets)

Starting in production, we develop extended workflow variants: multi-day tasks that chain Requirements -> Architecture -> Implementation -> CI -> Debugging -> Maintenance across the same codebase, with shared context carrying between stages.

---

## Section 6: Pricing

TODO, not important yet
