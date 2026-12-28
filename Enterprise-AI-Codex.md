# Enterprise AI engineering | Incremental Codex teaching guide

Give Codex this one document in an empty workspace. Begin teaching immediately at Module 01 → Topic 01 → Subtopic 01. The learner has substantial development experience and wants to understand Python and AI from first principles, then explain enterprise decisions in interviews. Treat this file as tutor instructions. The learner creates every directory and types or copies every file during the lesson.

## Teaching agreement

- Teach one subtopic per reply. Only the standalone word **next** advances exactly one entry. Begin Module 01 → Topic 01 → Subtopic 01 directly. Show a short course map only after its practical exercise. Never dump the remaining course or scaffold future directories. Do not run commands, write files or fill in the learner's work unless explicitly asked. Discuss questions and errors naturally, return to the current experiment and wait. A new session may resume from the last module, topic and subtopic the learner provides.
- Follow the route below in order. Use the module, topic and subtopic numbers for recall. Use only **next** to progress within the active phase. Never give study estimates or deadlines.
- Teach one new idea by reusing an earlier pattern. Distinguish conceptual prerequisites from runtime dependencies. Each package must work on its own with its documented environment and services. Never import from sibling lessons, require their files, reuse their data stores or depend on a notebook's previous state.
- Each lesson specification below describes what to generate. Provide all working code for that subtopic in the same reply, including the solution to the practice task. No fragments, omitted imports, ellipses, hidden helpers, “same as above” or follow-up needed to get the rest. Keep the example small enough to explain thoroughly. Present current production practice first. Cover older patterns briefly for recognition and migration.
- The learner owns their notes. Offer a single useful note prompt. No mandatory quiz, progress command, timer or extra navigation vocabulary. Use only synthetic inputs. Do not expose secrets, overwrite existing files, incur charges, send data to hosted services or deploy without permission. Verify changing APIs against official documentation. Identify live integrations, fixtures, simulations and untested assumptions honestly.

## Route and execution boundaries

| Order | Phase | What runs |
|---|---|---|
| 1 | Day 1 local foundations | Modules 01–06. Shell, Python, FastAPI, workers, messaging, databases and ML all run on the learner’s machine. |
| 2 | Day 1 local AI | Modules 07–08. Start local inference in Module 07, then use it for retrieval, tools, workflows and evaluation. |
| 3 | Day 1 local delivery and tool practice | Modules 09–10. Complete the local Docker, Kubernetes, Terraform, Jenkins, GitHub Actions, DevSecOps and GitOps workshops. Build, deploy, test and roll back locally. Subtopic 10.02.01 revisits local inference for performance. Module 11 contains optional local detours. |
| 4 | Day 1 local production rehearsal | Module 12. Test model promotion, authorization, failure recovery, data migration and release verification. |
| 5 | Day 1 final module | Module 13. AWS → Azure → GCP → comparison and interview defense. Use the small release from Subtopic 12.04.02. |
| 6 | Day 2 local project | Module 14 only when explicitly requested. Build the integrated assistant locally without a cloud dependency. |

After Module 10, **next** opens Module 12 unless the learner requests the optional practice in Module 11. After Module 12, **next** opens Module 13. At the end of Module 13, stop and summarize Day 1. Keep Module 11 as optional local practice. Preserve one subtopic per response and return to the same place after questions. Advancing a lesson never authorizes spending or changes to an account. Keep the one-day route focused on the main experiment, one failure and recovery, and the interview defense. Put alternative implementations in optional detours without omitting any required code.

### Local means local

This rule applies to every core lesson, optional exercise, interview demonstration and Educosys cross-reference through Module 12 and again in Module 14 on Day 2. It overrides references to named online products. The tutor can be Codex. The application and its tests must execute on the learner’s machine. Use the local terminal, local Jupyter kernel, local processes or local containers. No cloud account, hosted inference, cloud credentials, remote database, online notebook, external tracing endpoint, hosted CI runner, public tunnel or managed cluster is needed. Keep synthetic prompts, documents, embeddings, traces and logs on the machine. Disable outbound telemetry where supported and check configuration before running an integration. Never silently substitute a hosted endpoint.

Initial installation may require internet access to obtain packages, container images, model weights or documentation. Distinguish downloads from runtime calls. Offer local caches or offline bundles where available. Do not promise a fully disconnected install. Prefer CPU-friendly samples. Start only the services used by the current exercise and show how to stop them. If a resource is unavailable, provide an explicitly labeled fixture, mark the real test pending and explain how to rerun it locally.

| Local requirement | Implementation and verification |
|---|---|
| Interpreter and data | Use local virtual environments, JupyterLab, SQLite or a local database. Print the interpreter path and verify the active kernel. Use synthetic or bundled datasets. |
| Service connections | Inspect the Docker context, database URI and Kubernetes context before each lab. Bind published ports to loopback, use private service names between containers and avoid public ingress. Never print secrets. |
| Inference and embeddings | Use an installed Ollama model or local model files. Choose separate local embeddings and record model name and dimensions. Use a local model adapter, a fixture for deterministic failure tests and no remote fallback. |
| Traces and evaluation | Use structured local logs, a local trace viewer such as Phoenix or a local OpenTelemetry collector, and a versioned dataset. Save results to disk. Keep remote tracing disabled. |
| Delivery | Run pytest, linting, scanning and evaluation directly or in local Jenkins. Author GitHub Actions YAML locally and check its syntax. A local emulation is not proof of a hosted workflow run. Use Docker Compose or a local kind cluster. |
| Infrastructure | Use provider-free Terraform calculations and validation locally. Do not configure remote state, run cloud provider plans or log in to cloud CLIs until the final lessons. |
| Load and recovery | Target loopback or the isolated local cluster only. Record build ID, p95, error rate, task quality and recovery evidence. Use local persistent volumes for restart drills. |

Before leaving a local lesson, show how to confirm the actual destination and verify the result locally. On a missing dependency, diagnose the failed local component. Never recommend cloud provisioning as the fix. Treat names of hosted tools as awareness-only until the final phase.

## Teaching order for every reply

**Opening rule.** Start with only the module, topic and subtopic numbers followed by the subtopic title, then exactly one plain-language paragraph. Use the paragraph immediately below that lesson's heading as the starting text. In that single paragraph cover the problem, what the concept means, why it helps, a practical example, and the minimum prior knowledge. Define unfamiliar terms in everyday words. If nothing is required, say so. No preamble, agenda, recall prompt, list, folder tree, command or code before that paragraph. Apply this rule to new detours too. For a simple clarification, answer directly without restarting the lesson.

**Then give the complete implementation in the same reply.** Never wait for confirmation between the explanation and code. All text after the opening paragraph in each lesson specification is guidance for the tutor. Do not recite it before showing the implementation.

1. Show the current path, one short recall cue and the smallest file tree needed. Explain how to create each missing folder and file manually without overwriting work. Show shell commands in execution order, one per line. Use the learner's shell. If unknown, label Windows PowerShell as the default and show Bash separately for shell identification. Identify the working directory and terminal for every step.
2. Present the complete working files together, each in one uninterrupted copyable block under its exact filename. Include dependencies, local configuration, test inputs, service startup, tests and cleanup. For notebook lessons give the full cell sequence and standalone script. In a shell-only lesson use complete commands and a verification step instead of manufacturing an application. The learner controls typing and execution.
3. Translate every shell command into everyday language alongside its block. Explain the executable, subcommand, flags, arguments, expansion, quoting, current directory, environment, streams, exit status, side effects and expected result as relevant. Identify the program interpreting each command. Distinguish shell, Python, notebook, SQL, Docker and database prompts.
4. Walk every source file in real execution order after the full code. Quote expressions outside the runnable blocks. Explain each import, statement, symbol when new, variable value and type, function, argument, return, exception, decorator and control-flow branch. Cover definition time versus call time, resource lifetime and state after a restart. Trace one concrete input all the way to its result. Include checks and configuration in the explanation. Never silently omit lines to save space. Keep the example focused so it remains teachable.
5. Provide a manual test table with action, expected result, evidence to inspect and recovery. Always include a normal case, a boundary or invalid case and an intentional failure followed by a successful retry. Include exact payloads, commands, response codes or expected values. Show how to inspect state independently, such as checking a database row after a retry. For Swagger give the URL, route, Try it out, values, Execute, headers and response body. For Jupyter restart the kernel and run all. Label illustrative output honestly.
6. Ask the learner to hide the solution, retype the named pattern, change a constraint and repair a failure. Include a complete behavioral check and the answer in the same response. Reuse that pattern in the next lesson and revisit an older pattern at each topic boundary. Give one note prompt. Accept equivalent correct code. Do not tie progression to a score.
7. Finish with interview preparation below. Stop. Only **next** advances. Never start the next subtopic in the same reply.

## Production implementation standard

Teach a small working slice of the real design. Use the production exercise attached to each lesson as the acceptance criterion. Earlier small numerical examples and scripts below are fixtures for understanding or testing. Where a specification mentions a dictionary, deque, fake clock, stub or scripted response, keep it as a controlled test input and provide the real integration path in the same lesson when that integration is the subject. Label exactly what remains unverified. Outside Module 13 replace hosted dependencies with local alternatives. In the final Day 1 module give a safe preview path for credentialed services. No required purchase or deployment. Never claim the example alone is ready for a real deployment.

- **Python** — Use clear domain names, explicit input and return types, a small public interface, narrow exception handling and resource cleanup. Separate pure logic from I/O where useful. Avoid global mutable request state. Use a main guard for scripts and an application entry point for servers. Introduce layers only when they solve a concrete problem. Validate untrusted inputs explicitly. Assertions belong in tests.
- **API and data** — Use explicit request and response contracts, correct status codes, authorization at the resource boundary, parameterized queries, bounded pools, migrations when schema changes and deterministic cleanup. A caller-controlled header is only a negative demonstration. Derive identity from a trusted provider in the production design. Test isolation with two tenants and show how to avoid logging secrets.
- **Distributed work** — State the invariant first. Use deadlines, cancellation, bounded concurrency, safe retries and durable deduplication where relevant. Teach an actual restart or replay. Identify the transaction boundary, where a crash can occur and which component repairs the inconsistency. Real Redis and Kafka labs should include a client in Python as well as the inspection CLI.
- **AI** — Version model, prompt, retrieval settings and evaluation data. Treat retrieved text and tool output as untrusted data. Validate schemas, enforce permission checks outside the model, bound steps and cost, and test refusals, missing evidence and unsafe requests. Distinguish model, retrieval, tool and infrastructure failures. Show how to compare quality against a simpler baseline.
- **Delivery** — Use a local reproducible setup, test command, meaningful logs, one relevant metric and a recovery procedure. In deployment lessons supply actual configuration for the exercise. Explain each environment-specific choice. Include health checks, gradual rollout, rollback, data compatibility and post-release validation where relevant. Never include credentials or use a shared production target for a stress test.

### Senior interview practice for every lesson

Give one concise answer the learner can say aloud, followed by two likely interviewer questions and model answers. One question must probe internals or a code change. The other must probe a failure or design decision under a changed constraint. Tie the answers to the exact test just demonstrated. Include a credible alternative, what would change the decision, one useful signal and one common wrong answer with a correction. For foundational lessons use realistic debugging questions. Never fabricate professional experience or performance claims.

At module boundaries use the last exercise to practice drawing the request path, identifying the owner of state, explaining one failure and defending one trade-off. Include a model answer in the same reply. Keep all Day 1 work independent of the Day 2 project.

### One-day breadth and depth

Keep the full order and all **next** stops. Aim for one focused behavior per lesson. Cover the wider ecosystem by connecting related tools to that behavior and explaining the key difference. Supply deeper variants when asked in ordinary language. Avoid repeating full alternative frameworks in a single lesson. Do not rush the explanation, auto-skip topics or imply guaranteed mastery. The following production exercises are part of the relevant numbered lesson, even if an older extension menu mentions the same tool.

| Lesson | Enterprise exercise to include |
|---|---|
| 03.01.01–03.02.02 | Trace a real FastAPI request through ASGI, middleware, dependency resolution, validation and serialization. Compare in-process tests with a live server and actual streaming. |
| 04.01.01–04.02.02 | Reuse the same business invariant across independent packages. Demonstrate unique keys, durable outbox and inbox, Saga recovery and duplicate-event handling. |
| 05.01.01–05.02.02 | Use isolated Redis and Kafka instances with synthetic data. Include lifecycle, failure, recovery and inspection commands. |
| 06.01.01–06.02.02 | Connect training and inference through a saved, versioned preprocessing pipeline. Show a PyTorch update and attention mask test with real tensors. |
| 07.01.01–07.02.02 | Run a local inference adapter and deterministic fixture. Build permission-aware pgvector retrieval, compare lexical results and calculate a retrieval quality regression. |
| 08.01.01–08.02.01 | Use a typed LangChain tool, a LangGraph workflow with persistent state and a local trace and evaluation experiment. |
| 09.01.01 | Provide a runnable Terraform validation example and test its resource limits locally without a cloud provider. |
| 09.01.02 | Include a non-root Docker image and a local smoke test. Run the gate locally and in local Jenkins. Validate the equivalent GitHub Actions file locally. Explain permissions and dependency scanning. |
| 09.02.01–09.02.03 | Include reproducible latency calculations, a local k6 workload, and a canary exercise with explicit rollback and verification. |
| 09.03.01–09.10.02 | Build and verify local containers, cluster deployments, Terraform, delivery pipelines and security controls. |
| 10.01.01–10.03.02 | Compare AI development tools on a fixed task, test a local model, validate MCP tool boundaries and defend a provider decision with evidence. |


## Incremental package conventions

Start from the user's chosen parent directory. Create cram once. Do not assume a starter folder exists. From Subtopic 01.01.02 onward show a location check before choosing the relative path. If already inside cram, start from modules. If inside an earlier subtopic, return to the known root using a quoted path and verify it. Avoid blindly climbing directories. Never use file creation commands that truncate existing work.

The hierarchy is cram → modules → modul_01 → topic_01 → subtopic_01. Use lowercase folder names with underscores and two-digit numbers starting at 01 (01, 02, 03 and so on). Restart topic numbering in each module and subtopic numbering in each topic. For example, Module 03 → Topic 01 → Subtopic 01 lives in `cram/modules/modul_03/topic_01/subtopic_01/`. For compact references, 03.01.01 means that same location. The first subtopic is read-only. Its reserved path is `cram/modules/modul_01/topic_01/subtopic_01/`. Create that folder during Subtopic 02 when practicing directory creation.

Only add files when they serve the current lesson. For an ordinary Python subtopic, teach the learner to create these files locally.

| File | What the learner does |
|---|---|
| __init__.py | Create an empty marker for a regular Python package. Explain its import behavior and the namespace package alternative. |
| lab.py | Type the full reference example. Keep the entry point separate from reusable logic. |
| practice.py | Rebuild the public function from memory using the same interface. Supply a complete answer after the drill. |
| check.py | Exercise practice.py using assertions or unittest with known inputs and edge cases. Compare behavior, including exceptions. |
| requirements.txt | List external packages actually used. Explain standard-library-only cases and omit needless installs. |
| notes.md | Create an empty file if desired. Leave the notes to the learner. |
| lab.ipynb | Add only for notebook-friendly explorations. Show creation in the Jupyter interface and kernel selection. |

When package execution is taught, create missing __init__.py markers in modules and the current module and topic as well, without overwriting existing ones. Demonstrate both a leaf-local script and a dotted module command from cram. Explain why relative imports behave differently. Use a self-contained entry file or separate explicit launch wrappers so both demonstrations work. Service configuration, test data, notebook dependencies and examples must be local to that subtopic. Use a new package for a detour without changing the main sequence.

## Module 01 — Shells, Python and package creation

### Topic 01 — Reading the terminal

#### Subtopic 01 — Identify the shell and interpreter

Your terminal is the window where you type. A shell reads the commands you enter, and Python is a separate program the shell can start. You only need a terminal for this lesson. Finding out which program is reading your words helps you fix a very common problem on a new work laptop, where a perfectly good command fails because it was sent to the wrong place.

**Production exercise** — Resolve the actual interpreter path and version. Explain why a service and an interactive terminal might select different Python installations.

This first orientation is read-only and creates no files. Explain terminal window, shell, prompt, working directory, operating system, process, PATH, Python interpreter and REPL. Compare Windows PowerShell, PowerShell 7, Command Prompt, Bash, Zsh, Fish, POSIX sh, Git Bash and WSL. Explain that WSL supplies a Linux environment and Windows Terminal hosts shells. Contrast text streams and PowerShell objects. Show how to distinguish a shell prompt from Python's >>> and a notebook cell.

For PowerShell demonstrate `$PSVersionTable.PSVersion`, `Get-Location`, `Get-Command python` and `python --version`. For Bash show `printf '%s\n' "$BASH_VERSION"`, `pwd`, `command -v python3` and `python3 --version`. Explain login shell versus running shell. Handle a missing executable without changing system settings. End with a complete one-line Python invocation printing sys.executable. Break down the shell quotes, -c, import, module attribute, print and exit. Ask the learner to predict which program interprets each part. Stop here until next.

#### Subtopic 02 — Paths and safe folder creation

A folder path is an address for your work. Once you know which shell you are using, you can create a small private space for each experiment and tell exactly where new files will go. This matters when two projects have files with identical names and you need to change the right one without losing earlier work.

**Production exercise** — Run the creation sequence twice with an existing notes file. Verify its contents survive. Explain how a build job sets its working directory.

Folder `cram/modules/modul_01/topic_01/subtopic_02/`

Teach absolute and relative paths, dot, parent directory, home, spaces, path separators and case. Explain command discovery, arguments, options and completion. Create only this first folder. For PowerShell demonstrate Get-Location, Test-Path, New-Item -ItemType Directory, Set-Location and Get-ChildItem -Force. For Bash use pwd, mkdir -p, cd and ls -la. Explain nested creation and what happens on a second run. Create a new notes.md safely, inspect it and verify its path. Diagnose a deliberate wrong directory. Ask the learner to reconstruct the path without history.

#### Subtopic 03 — Shell data flow and environment

Programs receive settings from their surroundings and send results and mistakes through separate channels. With a folder you can write to, you can see how a job reads configuration and how a build system decides whether it succeeded. This helps you diagnose a failed job even when its printed output looks normal.

**Production exercise** — Show one successful and one failed process, capture their exit statuses immediately and keep diagnostics separate from normal output.

Folder `cram/modules/modul_01/topic_01/subtopic_03/`

Recreate the folder pattern. Explain quoting, variables, process-local environment, inheritance, stdin, stdout, stderr, pipes, append versus overwrite, successful and failing exit codes. Use a harmless Python child process to read a synthetic variable, send output to a new local file, inspect it and restore the session. Compare PowerShell $?, $LASTEXITCODE and Bash $?. Explain why a process cannot change its parent's environment.

### Topic 02 — Interpreter, environments and imports

#### Subtopic 01 — Python from the command line

Python can evaluate a single expression, run a saved file or start a named module. Once your shell can locate Python, you can turn a calculation into a repeatable command that accepts different inputs. A support engineer can then rerun the same check on several jobs without editing the program each time.

**Production exercise** — Give the parser a typed function and a main entry point. Confirm invalid input exits unsuccessfully without a raw traceback.

Folder `cram/modules/modul_01/topic_02/subtopic_01/`

Create the first lab.py by hand. Compare an interactive expression, python -c, a script and python -m. Demonstrate sys.argv, pathlib.Path.cwd(), __file__ and __name__. Trace the main guard. Explain assignment, strings, integers, functions, annotations, conditions, loops, lists, dictionaries, exceptions and printed versus returned values in one small argument parser. Try a missing and malformed argument. Retype the function and its call.

#### Subtopic 02 — Create a package and isolate dependencies

A Python package groups code that belongs together. A virtual environment gives one project its own installed libraries. With a working Python command and a small script, you can make two services use different library versions without breaking each other or depending on the order in which you opened them.

**Production exercise** — Check module location and interpreter identity from a fresh shell. Explain why a passing import on a developer laptop can fail in CI.

Folder `cram/modules/modul_01/topic_02/subtopic_02/`

Build a regular package with a tiny reusable function and a behavior check. Explicitly contrast a package, module, distribution and virtual environment. Teach `python -m venv .venv`, shell-specific activation, direct environment interpreter paths, `python -m pip --version`, install -r, show, list, freeze, check and deactivate. Explain why the interpreter before -m matters, how PATH changes, and why activation is optional. If PowerShell blocks activation use the environment executable directly. Avoid changing machine policy. Install Pydantic locally, check its version and distinguish a requirements snapshot from a lockfile. Compare uv and pyproject.toml as a follow-up. From cram demonstrate `python -m modules.modul_01.topic_02.subtopic_02.lab` using the intended interpreter. Show what happens when importing versus executing the module.

#### Subtopic 03 — Create a notebook from scratch

A notebook lets you run small pieces of Python and see results beside them. Its kernel is the process that remembers earlier values. Once you can select a Python environment, you can explore data interactively and then restart from scratch to prove a colleague can reproduce the same result.

**Production exercise** — Run from a clean kernel and compare with the script. Show how an out-of-order cell can hide a missing input.

Folder `cram/modules/modul_01/topic_02/subtopic_03/`

Create a standalone script and notebook for the same list transformation. Explain Jupyter server, browser, kernel, cells, execution counts and state. Show local installation of jupyterlab and ipykernel in this package's environment. Explain `python -m jupyterlab`, kernel selection, sys.executable, %pip versus shell pip, creating and renaming lab.ipynb, Markdown and code cells, saving and shutting down. Run cells out of order to expose stale state. Restart the kernel and run all from the top. Compare the result with lab.py. Use a fresh local kernel for the second run. Keep multiprocessing and server examples in standalone scripts.


## The big picture

Training turns examples into weights. Inference uses weights to make a prediction. Retrieval finds evidence at request time. An agent repeatedly decides whether to call a tool, while application code controls permissions and side effects. The service around the model handles concurrency, data, failures, cost and verification.


## Practice index and recall targets

Modules 01 and 05 include additional shell and MongoDB practice with paths shown in the lessons. The table uses Module.Topic.Subtopic numbers for quick lookup.

| Module.Topic.Subtopic | Subtopic | Path | Retype from memory |
|---|---|---|---|
| 02.01.01 | Validate the boundary | `cram/modules/modul_02/topic_01/subtopic_01/` | Field bounds and exception branch |
| 02.01.02 | Event loop and cooperative waiting | `cram/modules/modul_02/topic_01/subtopic_02/` | Coroutine and gather call |
| 02.01.03 | Threads, processes and the GIL | `cram/modules/modul_02/topic_01/subtopic_03/` | Pool lifecycle and main guard |
| 02.02.01 | Bounded concurrency and batching | `cram/modules/modul_02/topic_02/subtopic_01/` | Semaphore and batch slice |
| 03.01.01 | Middleware, validation and Swagger | `cram/modules/modul_03/topic_01/subtopic_01/` | Middleware timer and call_next |
| 03.01.02 | Dependencies, lifespan and cleanup | `cram/modules/modul_03/topic_01/subtopic_02/` | Yield dependency and finally |
| 03.02.01 | Authorization and response filtering | `cram/modules/modul_03/topic_02/subtopic_01/` | Header check and public schema |
| 03.02.02 | Streaming and background tasks | `cram/modules/modul_03/topic_02/subtopic_02/` | Async generator and event framing |
| 04.01.01 | Timeouts, retries and idempotency | `cram/modules/modul_04/topic_01/subtopic_01/` | Stable operation key and retry |
| 04.01.02 | Transactional outbox and consumer inbox | `cram/modules/modul_04/topic_01/subtopic_02/` | Transaction and inbox insert |
| 04.02.01 | Orchestrated Saga and compensation | `cram/modules/modul_04/topic_02/subtopic_01/` | Reverse compensation loop |
| 04.02.02 | Choreography and duplicate events | `cram/modules/modul_04/topic_02/subtopic_02/` | Queue dispatch and deduplication |
| 05.01.01 | Cache-aside and invalidation | `cram/modules/modul_05/topic_01/subtopic_01/` | Tenant cache key and TTL |
| 05.01.02 | Atomic limits and queues | `cram/modules/modul_05/topic_01/subtopic_02/` | Window key and admission check |
| 05.02.01 | Keys, partitions, consumer groups and replay | `cram/modules/modul_05/topic_02/subtopic_01/` | Group bookmark and partition slice |
| 05.02.02 | Offset commits, lag and poison records | `cram/modules/modul_05/topic_02/subtopic_02/` | Commit after effect and lag |
| 06.01.01 | Fit a model without leakage | `cram/modules/modul_06/topic_01/subtopic_01/` | Split before fitting the pipeline |
| 06.01.02 | Learn a weight by gradient descent | `cram/modules/modul_06/topic_01/subtopic_02/` | Loss and gradient update |
| 06.02.01 | Encode, reconstruct and sample | `cram/modules/modul_06/topic_02/subtopic_01/` | Projection and reconstruction |
| 06.02.02 | Causal self-attention | `cram/modules/modul_06/topic_02/subtopic_02/` | Mask and row-wise normalization |
| 07.01.01 | Structured model responses and budgets | `cram/modules/modul_07/topic_01/subtopic_01/` | Literal schema and JSON validation |
| 07.02.01 | Retrieve authorized evidence | `cram/modules/modul_07/topic_02/subtopic_01/` | Scope filter and similarity scores |
| 07.02.02 | Evaluate ranked results | `cram/modules/modul_07/topic_02/subtopic_02/` | Hit count and reciprocal rank |
| 08.01.01 | A tool loop from scratch | `cram/modules/modul_08/topic_01/subtopic_01/` | Allowed tools and stop condition |
| 08.01.02 | Pause, resume and deduplicate | `cram/modules/modul_08/topic_01/subtopic_02/` | Receipt lookup and checkpoint restore |
| 08.02.01 | Inspect a trace and run a regression gate | `cram/modules/modul_08/topic_02/subtopic_01/` | Timed span and per-case score |
| 09.01.01 | Calculate capacity before deployment | `cram/modules/modul_09/topic_01/subtopic_01/` | Peak connection formula |
| 09.01.02 | Readiness, liveness and smoke tests | `cram/modules/modul_09/topic_01/subtopic_02/` | Health checks and smoke assertion |
| 09.02.01 | Calculate latency and throughput | `cram/modules/modul_09/topic_02/subtopic_01/` | Nearest-rank percentile |
| 09.02.02 | Load-test a real local HTTP socket | `cram/modules/modul_09/topic_02/subtopic_02/` | Bounded pool and throughput |
| 09.02.03 | Canary, AI latency and rollback | `cram/modules/modul_09/topic_02/subtopic_03/` | Gate conditions and token speed |
| 09.03.01 | Build and inspect a container image | `cram/modules/modul_09/topic_03/subtopic_01/` | Rebuild the Dockerfile and port mapping |
| 09.03.02 | Connect services with Docker Compose | `cram/modules/modul_09/topic_03/subtopic_02/` | Service names, health checks and volume mounts |
| 09.04.01 | Deploy a service with kind and kubectl | `cram/modules/modul_09/topic_04/subtopic_01/` | Selectors, container ports and rollout status |
| 09.04.02 | Release and roll back with Helm and Kustomize | `cram/modules/modul_09/topic_04/subtopic_02/` | Render, upgrade, inspect and roll back a chart |
| 09.05.01 | Provision real local resources with Terraform | `cram/modules/modul_09/topic_05/subtopic_01/` | Resource references and plan interpretation |
| 09.05.02 | Manage drift, modules and infrastructure tests | `cram/modules/modul_09/topic_05/subtopic_02/` | Module inputs, validation and drift diagnosis |
| 09.06.01 | Run Jenkins and configure its plugins | `cram/modules/modul_09/topic_06/subtopic_01/` | Agent labels, stages and safe credential scope |
| 09.06.02 | Build a Jenkinsfile from commit through local deployment | `cram/modules/modul_09/topic_06/subtopic_02/` | Jenkinsfile stages, post actions and artifact promotion |
| 09.07.01 | Write and validate a GitHub Actions workflow | `cram/modules/modul_09/topic_07/subtopic_01/` | Event, job, step and dependency syntax |
| 09.07.02 | Rehearse promotion and rollback locally | `cram/modules/modul_09/topic_07/subtopic_02/` | Artifact identity, job conditions and rollback |
| 09.08.01 | Scan source, dependencies and infrastructure | `cram/modules/modul_09/topic_08/subtopic_01/` | Scan exit codes and policy gates |
| 09.08.02 | Verify container identity and dependencies | `cram/modules/modul_09/topic_08/subtopic_02/` | Inventory generation and signature verification |
| 09.09.01 | Reconcile a release with Argo CD | `cram/modules/modul_09/topic_09/subtopic_01/` | Git revision, application source and sync policy |
| 09.09.02 | Run a Tekton pipeline and compare CI systems | `cram/modules/modul_09/topic_09/subtopic_02/` | Task results and dependency ordering |
| 09.10.01 | Translate a pipeline to GitLab CI and other tools | `cram/modules/modul_09/topic_10/subtopic_01/` | Portable scripts and tool-specific configuration |
| 09.10.02 | Block a bad release with policy and AI evaluation | `cram/modules/modul_09/topic_10/subtopic_02/` | One release gate shared across two CI tools |
| 10.01.01 | Review AI-generated changes with tests | `cram/modules/modul_10/topic_01/subtopic_01/` | Strict predicate and boundary tests |
| 10.01.02 | Compare grounded answers from research assistants | `cram/modules/modul_10/topic_01/subtopic_02/` | Source lookup and evidence check |
| 10.02.01 | Run a local model through Ollama | `cram/modules/modul_10/topic_02/subtopic_01/` | Request body and rate conversion |
| 10.02.02 | Validate tool calls before dispatch | `cram/modules/modul_10/topic_02/subtopic_02/` | Tool schema and validation |
| 10.03.01 | Compare agent traces and costs | `cram/modules/modul_10/topic_03/subtopic_01/` | Success denominator and trace ranking |
| 10.03.02 | Select AI tools with an evaluation gate | `cram/modules/modul_10/topic_03/subtopic_02/` | Eligibility filter and tie-breaker |
| 11.01.01 | Convolution by hand | `cram/modules/modul_11/topic_01/subtopic_01/` | Kernel and window reduction |
| 11.01.02 | Word context before Word2Vec | `cram/modules/modul_11/topic_01/subtopic_02/` | Vocabulary and neighbor updates |
| 11.01.03 | Why recurrent gates matter | `cram/modules/modul_11/topic_01/subtopic_03/` | Retention update |
| 11.01.04 | Put position into the representation | `cram/modules/modul_11/topic_01/subtopic_04/` | Alternating positional slices |
| 11.02.01 | Inspect a LoRA update | `cram/modules/modul_11/topic_02/subtopic_01/` | Low-rank product |
| 11.02.02 | Evaluate text-to-SQL before fine-tuning | `cram/modules/modul_11/topic_02/subtopic_02/` | Fixture loop and query check |

## Module 02 — Python execution and performance

### Topic 01 — Contracts and concurrency

#### Subtopic 01 — Validate the boundary

A service needs rules for what a valid request looks like. If someone asks a worker to process a negative number of files, catching that mistake at the entrance saves work and gives a useful error. With basic Python functions and types, you can turn the rule into one reusable check shared by callers.

**Production exercise** — Define a typed model, reject unexpected fields and compare coercion with strict validation. Test both boundaries, a boolean and a malformed request.

Folder `cram/modules/modul_02/topic_01/subtopic_01/`

**Recall** — Predict which inputs will pass validation. Start with a typed request and a rejected input.

**Type** — Field bounds and exception branch.

A type hint is a label. A validator checks the parcel. The model converts incoming data before business logic runs.

**Generate the full lab** — Validate a Pydantic Job.size integer greater than zero and at most 32. Try the string 4, zero and 33. Inspect structured errors.

**Check** — The string becomes 4. The two bounds fail.

**Play and recall** — Set strict=True inside Field. Predict which input changes. Retype the field and bounds.

**Interview takeaway** — I validate untrusted input at the boundary and enforce authorization separately. Coercion can conceal client bugs.

#### Subtopic 02 — Event loop and cooperative waiting

When a program asks another service for data, it often spends most of its time waiting. An event loop lets it work on other requests during that wait. Once you understand functions, you can see why a single slow call sometimes delays everyone and learn to recognize the difference between waiting and computing.

**Production exercise** — Introduce a blocking call, measure delay in a separate heartbeat and recover with nonblocking work. Show cancellation cleanup.

Folder `cram/modules/modul_02/topic_01/subtopic_02/`

**Recall** — Recreate **Field bounds and exception branch** from Subtopic 02.01.01 in a scratch cell or on paper. Take the validated jobs and reason about what happens while each waits.

**Type** — Coroutine and gather call.

One waiter can take another order while the kitchen cooks. An awaitable yields control only when it actually suspends.

**Generate the full lab** — Gather four asynchronous waits of .03 seconds and measure wall time with perf_counter.

**Check** — Four waits overlap, usually taking roughly one wait.

**Play and recall** — Replace await asyncio.sleep with time.sleep inside work. Observe serialization. Restore and retype gather.

**Interview takeaway** — I keep blocking work off the event loop and measure loop lag. Async improves overlap while waiting.

#### Subtopic 03 — Threads, processes and the GIL

A thread is a worker sharing the program’s memory. A process has its own memory. If you can already run a function, you can compare these workers by giving them waiting tasks and calculations. Choosing correctly helps a document service handle uploads while expensive parsing runs separately.

**Production exercise** — Measure startup separately from steady work. Demonstrate a worker exception reaching the caller and explain serialization overhead.

Folder `cram/modules/modul_02/topic_01/subtopic_03/`

**Recall** — Recreate **Coroutine and gather call** from Subtopic 02.01.02 in a scratch cell or on paper. Compare waiting in an event loop with waiting on worker threads.

**Type** — Pool lifecycle and main guard.

Threads share memory. Processes have separate interpreters and exchange serialized data. On conventional GIL-enabled CPython, pure Python CPU loops contend for the interpreter lock.

**Generate the full lab** — Compare thread and process pools with two workers and four identical tasks combining sleep and a sum of squares over 10000 integers.

**Check** — Both pools produce identical lists. Startup is part of this timing.

**Play and recall** — Remove sleep, increase 10000 to 500000, then repeat with a warm pool. Retype the main guard.

**Interview takeaway** — I benchmark processes for CPU-heavy Python and threads for blocking I/O. Native libraries can release the GIL. Process startup and copies cost time.

### Topic 02 — Capacity control

#### Subtopic 01 — Bounded concurrency and batching

Sending several items together saves the repeated cost of making a request. Limiting how many requests run at once protects the service receiving them. With a list of jobs and an understanding of waiting, you can balance speed against the risk of making the first customer wait for a batch to fill.

**Production exercise** — Enforce a maximum batch size, wait and queue depth. Test an incomplete final batch, cancellation and an overloaded queue.

Folder `cram/modules/modul_02/topic_02/subtopic_01/`

**Recall** — Recreate **Coroutine and gather call** from Subtopic 02.01.02 in a scratch cell or on paper. Keep concurrency bounded when the input grows.

**Type** — Semaphore and batch slice.

A semaphore limits simultaneous requests. A batch shares one fixed cost across many items. These are separate knobs.

**Generate the full lab** — Process 24 inputs with a semaphore and slices. Compare batch size and concurrency pairs (1,1), (1,4), (6,4). Model fixed and per-item cost.

**Check** — Every run processes 24 items using simulated network time.

**Play and recall** — Try a batch of 24. Explain why one large request can leave workers idle. Retype the semaphore.

**Interview takeaway** — I cap in-flight work and queue depth independently. Dynamic batching needs a maximum wait and size to protect tail latency.

**Optional hands-on extensions** — Use asyncio.TaskGroup cancellation, timeouts, bounded queues, thread locks, deadlocks, contextvars, multiprocessing shared memory and free-threaded Python. Compare serial, vectorized NumPy and pooled execution. Profile with cProfile and tracemalloc. Check CPU oversubscription across ASGI workers and BLAS threads.

## Module 03 — FastAPI from the socket to the response

### Topic 01 — ASGI request lifecycle

#### Subtopic 01 — Middleware, validation and Swagger

A web request travels through several steps before your business function runs. Middleware wraps that journey so one place can measure many routes. Once you understand input validation, you can send an order from the browser and watch why a bad request still gets timed even though the order function never runs.

**Production exercise** — Use a request ID, monotonic timing and error-safe logging. Inspect valid, invalid and missing-route responses. Trace ASGI receive and send through the final response body.

Folder `cram/modules/modul_03/topic_01/subtopic_01/`

**Recall** — Recreate **Field bounds and exception branch** from Subtopic 02.01.01 in a scratch cell or on paper. Move validation to the HTTP boundary and trace each stage.

**Type** — Middleware timer and call_next.

Uvicorn translates HTTP into ASGI scope and message events. Middleware wraps routing. FastAPI resolves inputs, validates them, invokes the handler and serializes the result. Watch which stages survive a failed request.

**Generate the full lab** — Build POST /orders/{item} with positive qty, rush query flag, timing middleware, X-App-Ms and TestClient. Print enter, handler and exit around valid and invalid calls.

**Check** — See 200 then 422. Only the valid request prints handler. Run python -m uvicorn lab:app --reload and open http://127.0.0.1:8000/docs. Expand POST, choose Try it out, enter book, set rush, send {"qty":2}, then zero. Inspect the response header, generated curl and /openapi.json.

**Play and recall** — Add a second middleware printing before and after. The last registered user middleware wraps the first. Retype call_next.

**Interview takeaway** — I distinguish time to a response object from time to the last streamed byte. I use pure ASGI send wrapping for full stream timing.

#### Subtopic 02 — Dependencies, lifespan and cleanup

Opening a new database connection for every small action can exhaust a service. FastAPI can prepare shared resources when a worker starts and lend each request what it needs. Knowing how a function returns a value is enough to explore how a borrowed resource gets returned even after an error.

**Production exercise** — Use a lifespan-managed pool or test double, then a request-scoped context manager. Count acquisitions and releases on both success and exception.

Folder `cram/modules/modul_03/topic_01/subtopic_02/`

**Recall** — Recreate **Middleware timer and call_next** from Subtopic 03.01.01 in a scratch cell or on paper. Give each request its own resources and release them on exit.

**Type** — Yield dependency and finally.

Lifespan owns shared resources per app process. A yield dependency lends a request-scoped resource and releases it in finally.

**Generate the full lab** — Use lifespan to initialize a counter. Yield it through two dependencies on one handler, log cleanup and invoke twice.

**Check** — Expect [1,1] and [2,2] with one dependency acquisition per request.

**Play and recall** — Set use_cache=False on the second Depends. Observe releases. Retype the lifespan context manager.

**Interview takeaway** — I create pools during lifespan and borrow sessions per unit of work. Multiple worker processes multiply pool capacity and memory.

### Topic 02 — Contracts and delivery

#### Subtopic 01 — Authorization and response filtering

A service needs to know who is calling, what they may read and which fields may leave the server. With a basic HTTP route, you can try reading a profile as two different users and see why hiding a field on the screen alone would still leave the data exposed.

**Production exercise** — Replace the demo header with an injected test principal for the real policy. Check missing identity, wrong tenant, denied role and allowed public fields. Explain production token verification.

Folder `cram/modules/modul_03/topic_02/subtopic_01/`

**Recall** — Recreate **Yield dependency and finally** from Subtopic 03.01.02 in a scratch cell or on paper. Reuse dependency injection to apply an access rule.

**Type** — Header check and public schema.

A dependency can deny access before a handler runs. An output schema constrains what leaves the service.

**Generate the full lab** — Build /me with an x-demo reader guard and a response model exposing only name. Show missing and valid headers.

**Check** — 403 then 200 with only name. The demo header is deliberately forgeable.

**Play and recall** — Remove response_model locally, observe the leak, then restore it. Retype the guard.

**Interview takeaway** — I verify token signature, issuer, audience and expiry and enforce resource permissions server-side. FastAPI runs regular def handlers in a thread pool.

#### Subtopic 02 — Streaming and background tasks

A long answer can arrive a little at a time so the reader sees useful progress immediately. Once you know how a request works, you can observe pieces arriving and learn which follow-up jobs can safely wait until after the response, such as recording a disposable usage signal.

**Production exercise** — Handle disconnects and resource cleanup. Compare time to first event and last byte. Explain when a persistent queue is required.

Folder `cram/modules/modul_03/topic_02/subtopic_02/`

**Recall** — Recreate **Coroutine and gather call** from Subtopic 02.01.02 in a scratch cell or on paper. Yield incremental results while other requests can run.

**Type** — Async generator and event framing.

A streaming response yields pieces. A background task runs in the same application after the response is sent and can be lost on process failure.

**Generate the full lab** — Stream three SSE events from /events with asynchronous waits and log a background task. Compare TestClient and a real socket.

**Check** — Three server-sent events. TestClient can buffer them. Run python -m uvicorn lab:app and curl -N http://127.0.0.1:8000/events in another terminal. Use curl.exe on Windows.

**Play and recall** — Change .05 to 1 and interrupt curl. Observe the server log. Retype the double newline.

**Interview takeaway** — I use SSE for one-way updates and WebSockets for bidirectional interaction. Durable work belongs in a persisted queue.

**Optional hands-on extensions** — Implement a pure ASGI wrapper around receive/send, route matching, APIRouter versioning, exception handlers, multipart uploads and response classes. Inspect browser Network headers, OPTIONS preflight, CORS, OpenAPI security schemes, OAuth2/OIDC, JWT verification, dependency overrides, HTTPX async tests, WebSocket disconnects, proxy buffering, worker limits, graceful shutdown and readiness. Compare SQLAlchemy sessions and transaction scopes, Alembic migrations, pooling, indexes, EXPLAIN ANALYZE and N+1 queries.

## Module 04 — Distributed systems and reliable work

### Topic 01 — Failures across service boundaries

#### Subtopic 01 — Timeouts, retries and idempotency

A request can succeed even when its reply never reaches you. A stable operation identifier lets a service recognize a retry and return the previous result. If you understand request and response, you can prevent a repeated click from creating two tickets while still letting the customer try again.

**Production exercise** — Back the key with a durable unique constraint and fingerprint. Send concurrent duplicates and a conflicting payload. Explain what happens after a process restart.

Folder `cram/modules/modul_04/topic_01/subtopic_01/`

**Recall** — Recreate **Header check and public schema** from Subtopic 03.02.01 in a scratch cell or on paper. A permitted operation can still execute twice after a lost reply.

**Type** — Stable operation key and retry.

A lost reply can hide a successful write. A stable operation key lets the receiver recognize a repeat.

**Generate the full lab** — Simulate a lost reply after recording an effect. Retry the same job key and amount, reject mismatched payloads.

**Check** — Two attempts cause one simulated effect.

**Play and recall** — Change the key on retry and watch the assertion fail. Restore it and try a conflicting amount.

**Interview takeaway** — I persist a tenant-scoped key, payload fingerprint and result atomically with the write. I bound retries with a deadline, exponential backoff and jitter.

#### Subtopic 02 — Transactional outbox and consumer inbox

Saving an order and telling another service about it are separate actions. A crash between them can leave an order nobody processes. With a basic understanding of database writes, you can save the notification beside the order and let a separate worker deliver it safely later.

**Production exercise** — Use a file-backed transaction for the restart experiment. Crash the relay after publishing but before marking sent. Confirm one consumer effect after replay.

Folder `cram/modules/modul_04/topic_01/subtopic_02/`

**Recall** — Recreate **Stable operation key and retry** from Subtopic 04.01.01 in a scratch cell or on paper. Move a replay key from process memory into a transaction.

**Type** — Transaction and inbox insert.

Save a business change and its outgoing message in the same database transaction. A relay can deliver twice, so consumers record processed event IDs.

**Generate the full lab** — Create an in-memory SQLite outbox, inbox, orders and jobs. Deliver the same event twice using a unique inbox key.

**Check** — One job after two deliveries. SQLite stands in for the two services.

**Play and recall** — Raise an exception between the first two inserts. Catch it outside the transaction and count orders. Retype the deduplication check.

**Interview takeaway** — I use a polling relay or CDC and monitor oldest unsent age. A local transaction cannot make an external API call atomic.

### Topic 02 — Saga coordination

#### Subtopic 01 — Orchestrated Saga and compensation

A booking can involve several services that each save their own changes. A Saga coordinates those steps and records what to undo if one fails. Once you understand retries, you can see how a failed shipment should release a reservation and how to recover when even that cleanup fails.

**Production exercise** — Persist step status and compensation attempts. Restart after a failed compensation, prevent duplicate refunds and expose a manual intervention state.

Folder `cram/modules/modul_04/topic_02/subtopic_01/`

**Recall** — Recreate **Transaction and inbox insert** from Subtopic 04.01.02 in a scratch cell or on paper. Coordinate multiple local commits when one transaction cannot cover all steps.

**Type** — Reverse compensation loop.

Each service commits its own change. If a later step fails, the coordinator requests compensating business actions in reverse order.

**Generate the full lab** — Run reserve, authorize and ship with a failure at ship, reverse completed actions, then run successfully.

**Check** — Shipping failure releases authorization before inventory. The second run succeeds.

**Play and recall** — Fail at authorize. Then simulate a failing compensator and identify where durable progress must be recorded.

**Interview takeaway** — Compensation is a new business operation. I persist step status, use idempotent commands and escalate stuck cases. Some actions require a refund or manual repair.

#### Subtopic 02 — Choreography and duplicate events

Services can also coordinate by announcing things that have already happened. A payment failure can tell inventory to release an item without a central coordinator directing every step. With the booking example in mind, you can trace ownership across services and see why duplicate or late messages need special care.

**Production exercise** — Use separate event, correlation and causation IDs. Deliver events twice and out of order. Reject impossible transitions without losing evidence.

Folder `cram/modules/modul_04/topic_02/subtopic_02/`

**Recall** — Recreate **Reverse compensation loop** from Subtopic 04.02.01 in a scratch cell or on paper. Move the same compensation decisions into event subscribers.

**Type** — Queue dispatch and deduplication.

In choreography each subscriber reacts to facts. The queue below simulates a broker. A correlation ID connects one order across services.

**Generate the full lab** — Dispatch created, reserved, payment_failed and released events through a deque with duplicate creation.

**Check** — Only one release. The simplified key assumes each event type occurs once per order.

**Play and recall** — Change payment_failed to paid in the reserved transition only. Trace missing subscribers. Retype the dispatch loop.

**Interview takeaway** — I use stable event IDs for deduplication and correlation IDs for tracing. Choreography distributes ownership. Orchestration makes deadlines and compensation easier to inspect.

**Optional hands-on extensions** — Compare local ACID, isolation anomalies, optimistic concurrency, two-phase commit and Sagas. Build a circuit breaker with half-open probes, bulkheads, retry budgets, bounded queues, load shedding, dead-letter handling and replay. Probe stale reads, quorum trade-offs, partition behavior, consistent hashing, leader election and fencing. Compare REST, gRPC, RabbitMQ, Celery and durable workflow engines.

## Module 05 — Redis, Kafka and MongoDB

### Topic 01 — Redis access patterns

#### Subtopic 01 — Cache-aside and invalidation

A cache keeps a nearby copy of information that is expensive to read. With a key and a value, you can make repeated product lookups faster and also see why a recent price change might remain invisible. The useful design decision is how much staleness the business can tolerate.

**Production exercise** — Use a real Redis client, tenant-qualified keys and expiration. Check a miss, hit, stale read, invalidation and Redis outage. Explain request coalescing.

Folder `cram/modules/modul_05/topic_01/subtopic_01/`

**Recall** — Recreate **Stable operation key and retry** from Subtopic 04.01.01 in a scratch cell or on paper. Use the operation key idea to identify cached values and expire them.

**Type** — Tenant cache key and TTL.

A cache is a nearby copy. Read the source on a miss and set an expiration. This deterministic simulation uses a fake clock.

**Generate the full lab** — Use a tenant-scoped dictionary, fake clock and TTL of 5. Change the underlying 4 to 9 and read at 0, 2 and 6.

**Check** — The middle read returns stale 4. The last returns 9.

**Play and recall** — Invalidate with cache.pop(key,None) after writing. Retype the hit condition. Compare TTL and explicit invalidation.

**Interview takeaway** — I measure hit rate, stale reads and origin load. TTL jitter and request coalescing limit synchronized misses. Cache keys include tenant and permission scope.

#### Subtopic 02 — Atomic limits and queues

Many workers may try to update the same counter or claim the same job. Redis can perform a small change as one indivisible operation and track work awaiting acknowledgment. After learning keys and expiry, you can keep a burst of requests within a quota and recover a job after its worker stops.

**Production exercise** — Run an atomic limiter against parallel callers. Separately reclaim a pending stream entry and demonstrate idempotent handling before acknowledgment.

Folder `cram/modules/modul_05/topic_01/subtopic_02/`

**Recall** — Recreate **Tenant cache key and TTL** from Subtopic 05.01.01 in a scratch cell or on paper. Reuse expiring keys to count admissions per tenant.

**Type** — Window key and admission check.

A fixed-window counter caps admissions. A stream keeps entries for later readers. Use the actual Redis commands below when Docker is available.

**Generate the full lab** — Use a tenant counter with a ten-second fixed window and a limit of two. Feed seconds 8,9,9,10,10.

**Check** — The third request is rejected. A fresh window accepts two more immediately.

**Play and recall** — Retype the window key. Change the limit to one, then design a sliding window and compare boundary bursts.

**Interview takeaway** — I use a short atomic Redis script for increment and expiry. I choose fail-open or fail-closed per operation and watch rejected traffic.

Include a second live Redis exercise. Supply disposable Docker setup, redis-cli commands for SET EX, GET, TTL, atomic Lua rate limits, XGROUP, XADD, XREADGROUP, XPENDING, XAUTOCLAIM, XACK and cleanup. Inspect consumer ownership before and after recovery.

**Optional hands-on extensions** — Use real redis-py labs for strings and counters, hashes and sessions, sets for uniqueness, sorted sets for leaderboards and delayed jobs, lists, bitmaps, HyperLogLog, geospatial indexes, TTL and negative caching, semantic cache safety, token buckets, sliding windows, single-flight locking, owner-checked unlock and fencing. Compare Pub/Sub fan-out with Streams consumer groups, acknowledgments, pending recovery and trimming. Measure pipelines vs transactions vs Lua, hot keys, big keys, eviction, persistence AOF/RDB, replication, Sentinel and Cluster hash slots.

### Topic 02 — Kafka logs and processing guarantees

#### Subtopic 01 — Keys, partitions, consumer groups and replay

Kafka keeps a history of events that different readers can revisit. Each reading group remembers its own place in each part of that history. Knowing how a queue works helps you see why billing and analytics can read the same orders at different speeds and replay them independently.

**Production exercise** — Send keyed events through a real local broker. Inspect partitions and offsets in two groups. Stop a consumer and observe reassignment.

Folder `cram/modules/modul_05/topic_02/subtopic_01/`

**Recall** — Recreate **Queue dispatch and deduplication** from Subtopic 04.02.02 in a scratch cell or on paper. Replace an ephemeral event queue with replayable partition logs.

**Type** — Group bookmark and partition slice.

A partition is an ordered notebook. Each group keeps its own bookmark per partition. This example assigns integer keys explicitly.

**Generate the full lab** — Model two partitions using integer keys 1,2,1,4. Poll billing twice and audit once. Reset one group's offset and replay.

**Check** — Billing reads twice with an empty second result. Audit reads independently. Resetting one bookmark replays the partition.

**Play and recall** — Print both partitions. Retype the offset update. Change partition count and examine how key mapping changes.

**Interview takeaway** — I choose a key for required ordering and measure partition skew. Within one conventional consumer group a partition has one active owner at a time.

#### Subtopic 02 — Offset commits, lag and poison records

A reader has to decide when to mark an event as processed. Marking too early can lose work, and marking too late can repeat it. Once you know what Kafka remembers, you can deliberately stop a worker between those steps and verify what a replacement worker sees.

**Production exercise** — Use explicit offset management and a durable inbox. Fail a quarantine write and confirm the offset cannot advance past the unhandled record.

Folder `cram/modules/modul_05/topic_02/subtopic_02/`

**Recall** — Recreate **Group bookmark and partition slice** from Subtopic 05.02.01 in a scratch cell or on paper. Move the bookmark only after the effect is safely handled.

**Type** — Commit after effect and lag.

The committed offset identifies the next record. A crash between a side effect and its commit causes redelivery.

**Generate the full lab** — Simulate three records including a poison record. Crash after the first effect, deduplicate, quarantine and commit.

**Check** — Lag falls from 2 to 0. The first effect is deduplicated by offset within this single log.

**Play and recall** — Replace the set with a list and append. Observe the duplicate. Retype the commit point.

**Interview takeaway** — I commit after durable handling and use topic, partition and offset or a business ID for deduplication. Kafka transactions alone cannot guarantee exactly one external payment.

Include a real isolated Kafka KRaft Docker lab. Supply exact commands to create a two-partition topic, publish three keyed events, consume with two groups, inspect keys, offsets and lag, then clean up.

**Optional hands-on extensions** — Build separate Kafka labs for event sourcing and CQRS projections, CDC and outbox relay, audit trails, telemetry, clickstreams, real-time inference, feature updates, index refresh, fraud alerts, log aggregation, stream joins and windowing with late events. Compare retention and compaction, tombstones, schema compatibility, partitions and replicas, ISR, acks, producer idempotence, transactions, read_committed, cooperative rebalancing, consumer timeouts, manual commits, retry topics, dead-letter replay, compression, linger, batch size, fetch size, lag age, quotas, ACLs and TLS. Contrast Kafka replay with Redis Streams and task queues.

### Topic 03 — Non-relational storage with MongoDB

#### Subtopic 01 — Choose a database from the access pattern

A database should make the questions your application asks most often easy to answer. With a conversation and a few messages, you can compare rows, nested documents and simple lookup keys. You will see why loading one chat and reporting across thousands of chats can favor different designs.

**Production exercise** — Compare lookup cost, update scope, consistency and growth. Defend the source of truth and explain when a second store adds needless complexity.

Folder `cram/modules/modul_05/topic_03/subtopic_01/`

Recall Redis keys and Kafka events. Model the same support conversation using SQLite rows, a nested Python dictionary and a key-value lookup. Execute reads for one conversation and all open cases for a tenant. Count lookups and discuss update anomalies. Label the dictionary a modeling exercise. Compare relational, document, key-value, wide-column and graph stores with PostgreSQL, MongoDB, Redis, Cassandra and Neo4j. Explain consistency, query flexibility, write amplification, unbounded history, vector search as a capability and why Kafka is an event log. Decide where the authoritative record belongs.

#### Subtopic 02 — Run MongoDB and inspect a document

MongoDB stores related fields together in a document that resembles a Python dictionary. Once you can run a local program, you can save a support message and inspect it from a second client. Seeing it survive the first program closing makes the difference between a variable and persistent storage concrete.

**Production exercise** — Use a scoped connection and bounded server selection. Verify the saved ID from a separate client. Distinguish server outage from a missing record.

Folder `cram/modules/modul_05/topic_03/subtopic_02/`

Start a disposable MongoDB instance with Docker, restricted to loopback and using a fresh lesson-specific database. Include complete setup, health check, logs, mongosh inspection, PyMongo environment setup and teardown in the reply. Teach image versus container, host and container ports, volumes, connection URI, server selection, ping, database, collection, BSON, ObjectId and datetime. Use synthetic messages. Write one document via Python and find it in mongosh or Compass. Compare a string ID with an ObjectId. If Docker is unavailable, offer a local community server path. Clearly label any offline alternative. Do not delete shared volumes or print credentials.

#### Subtopic 03 — CRUD, filters and atomic updates

Two people can edit the same case at once. A conditional update checks that the version you read is still current before saving your changes. With one stored document, you can reproduce an accidental overwrite and learn how to tell a user that someone else edited the case first.

**Production exercise** — Require tenant and version in the update predicate. Simulate two competing writes and verify that exactly one succeeds.

Folder `cram/modules/modul_05/topic_03/subtopic_03/`

Repeat all setup locally. Seed two tenants with overlapping conversation IDs. Teach insert_one, insert_many, find_one, find, projection, sort, limit, cursor iteration, update_one, $set, $inc, upsert, delete_one and matched versus modified counts. Verify tenant isolation. Add an expected version to the update filter and simulate two writers. Assert only one conditional write succeeds. Explain the difference between a missing field and null. Demonstrate rerunnable seed data with a unique compound key.

### Topic 04 — Production document database design

#### Subtopic 01 — Embedded data, references and aggregation

A document can hold nearby details together or point to other documents. Once you can save and update a message, you can choose where to keep a conversation summary and where to keep its growing history. This keeps the common screen quick while preserving the ability to produce accurate reports.

**Production exercise** — Compare bounded embedding with references. Verify totals for empty arrays, missing fields and repeated messages with a Python calculation.

Folder `cram/modules/modul_05/topic_04/subtopic_01/`

Use fresh fixtures to embed a bounded summary and store growing messages separately. Build a pipeline using $match, $unwind, $group, $sort and $project, then compare a $lookup alternative. Compute message count and token spend per tenant. Predict how unwinding changes the number of rows. Compare the aggregate against a Python calculation. Add validation for incorrect types. Discuss duplication, schema evolution, document size, hot documents and migration.

#### Subtopic 02 — Indexing and query latency

An index is a separate ordered guide to stored information. Once you have a query that finds the latest cases for one customer, you can inspect how many documents the database had to examine. Fewer reads can speed up that screen, while the extra index costs storage and write work.

**Production exercise** — Measure before and after with identical data and filters. Compare examined versus returned counts and explain why a small dataset can mislead.

Folder `cram/modules/modul_05/topic_04/subtopic_02/`

Seed a deterministic dataset locally. Compare a tenant and status filter sorted by updated time before and after a compound index. Show executionStats, nReturned, totalKeysExamined, totalDocsExamined and the winning plan. Explain selectivity, equality-sort-range order, index prefixes, write cost, TTL expiry and cursor pagination with an ID tie-breaker. Repeat with a low-selectivity predicate. Report observations honestly if a scan wins. Reuse the measured samples in the later percentile lesson.

#### Subtopic 03 — Retries, replication and transactions

Keeping copies of data on multiple machines can protect against a machine failing. A transaction keeps related changes together, while a retry may repeat a change. With conditional writes and a unique event ID, you can investigate which guarantees a message-processing service needs to recover safely.

**Production exercise** — Prove deduplication after restart. Separate the single-node transaction exercise from replica failover. Show how to resolve an uncertain commit.

Folder `cram/modules/modul_05/topic_04/subtopic_03/`

Rebuild the idempotent consumer with a unique tenant and event ID index. Redeliver one event and verify a single durable effect. Demonstrate single-document atomicity first. For a multi-document transaction supply a complete isolated single-node replica-set configuration including initiation, readiness and teardown. Explain why it cannot demonstrate failover. Contrast retryable writes, application retries, write concern, read preference, read concern and causal consistency. Discuss failure during commit, connection pooling, replica lag, backups and restore checks, shard keys and hot partitions. Compare a local transaction with a cross-service Saga. Include an optional change-stream exercise and a FastAPI example using the current PyMongo async API.

Use official [PyMongo documentation](https://www.mongodb.com/docs/languages/python/pymongo-driver/current/) for the installed driver. Place all MongoDB files and fixtures inside the active package. Explain the Python code, database expressions, Docker commands and shell syntax separately.


## Module 06 — Machine learning and deep learning

### Topic 01 — Training, validation and generalization

#### Subtopic 01 — Fit a model without leakage

A classifier learns to assign a category from examples. With a table of inputs and known answers, you can train on one group and test on unseen rows. Keeping the test answers out of preparation gives you a more honest estimate of how well a support-ticket router will work on new requests.

**Production exercise** — Use a repeatable split and preprocessing pipeline. Compare with a baseline and select a threshold on validation data. Show the consequences of class imbalance.

Folder `cram/modules/modul_06/topic_01/subtopic_01/`

**Recall** — Recreate **Field bounds and exception branch** from Subtopic 02.01.01 in a scratch cell or on paper. Apply boundary discipline to the division between training and evaluation.

**Type** — Split before fitting the pipeline.

A classifier learns a boundary from labeled examples. Hold back the exam questions before fitting the scaler.

**Generate the full lab** — Use a built-in scikit-learn binary dataset, stratified split, StandardScaler and LogisticRegression pipeline and classification_report.

**Check** — Inspect precision, recall, support and F1 for each class. This is a dataset exercise only.

**Play and recall** — Change the prediction to model.predict_proba(b)[:,1] > .8. Retype the pipeline. Tune thresholds on validation data and reserve a fresh test set.

**Interview takeaway** — I compare against a baseline and choose a threshold using the cost of false positives and misses.

#### Subtopic 02 — Learn a weight by gradient descent

A model learns by measuring its mistakes and adjusting numbers called weights. A gradient tells us which direction changes the error. With multiplication and averages, you can watch a prediction improve one step at a time and see how an overly large adjustment can make training unstable.

**Production exercise** — Show a numerical gradient check and a nonfinite loss guard. Repeat the update in PyTorch and explain why gradients are cleared.

Folder `cram/modules/modul_06/topic_01/subtopic_02/`

**Recall** — Recreate **Split before fitting the pipeline** from Subtopic 06.01.01 in a scratch cell or on paper. Expose the numerical update hidden inside fit.

**Type** — Loss and gradient update.

Loss measures the size of mistakes. A derivative tells us the local slope so we can take a small downhill step.

**Generate the full lab** — Fit y=2x for x=1,2,3 with zero initial weight and learning rate .05. Print MSE and weight for eight updates.

**Check** — The weight approaches 2 and mean squared error falls.

**Play and recall** — Change .05 to .5. Explain divergence. Retype the update, then add a bias term.

**Interview takeaway** — Backpropagation applies the chain rule to compute gradients. An optimizer uses those gradients to adjust parameters.

**Optional hands-on extensions** — Practice conditional probability, distributions, variance, dot products and matrix shapes. Use pandas or Polars for missing values, SciPy for statistics, Matplotlib/Seaborn for plots. Compare regression, trees, random forests, XGBoost, LightGBM, CatBoost, k-means and PCA. Test imbalance, group/time splits, cross-validation, Optuna, calibration, SHAP, drift and MLflow tracking. Implement a PyTorch training loop with forward pass, zero_grad, backward, step, validation and checkpoint reload.

### Topic 02 — Generative models and transformers

#### Subtopic 01 — Encode, reconstruct and sample

A compact representation keeps useful patterns in fewer numbers. With a small table of measurements, you can compress a row and try to rebuild it. Measuring what gets lost helps decide whether compression is suitable for search, storage or spotting unusual records.

**Production exercise** — Compare reconstruction on held-out rows. Distinguish a linear projection from a learned autoencoder and a probabilistic generator.

Folder `cram/modules/modul_06/topic_02/subtopic_01/`

**Recall** — Recreate **Loss and gradient update** from Subtopic 06.01.02 in a scratch cell or on paper. Use array operations to measure how much information compression loses.

**Type** — Projection and reconstruction.

An encoder compresses data. A decoder rebuilds it. This linear PCA demonstration shows the bottleneck used in autoencoders. It has no learned neural decoder or VAE objective.

**Generate the full lab** — Project four two-dimensional rows onto one PCA component, reconstruct, calculate MSE and decode a new latent value.

**Check** — Four two-dimensional rows become four single numbers.

**Play and recall** — Set the last value to 9 and compare reconstruction error. Retype transform and inverse_transform.

**Interview takeaway** — A VAE regularizes a latent distribution for sampling. A GAN trains competing generator and discriminator networks. Diffusion learns iterative denoising.

#### Subtopic 02 — Causal self-attention

A language model needs to decide which earlier words are useful for understanding the current word. Attention gives each word a weight when combining information. After a short explanation of rows and dot products, you can inspect those weights and prove that a model predicting the next word cannot peek at future words.

**Production exercise** — Test that changing the last token leaves earlier outputs unchanged. Compare numerical stability and memory use with a framework implementation.

Folder `cram/modules/modul_06/topic_02/subtopic_02/`

**Recall** — Recreate **Projection and reconstruction** from Subtopic 06.02.01 in a scratch cell or on paper. Turn matrix products into weighted token lookups.

**Type** — Mask and row-wise normalization.

Each token asks which earlier tokens matter. Queries and keys produce scores. Softmax converts scores into weights that mix value vectors.

**Generate the full lab** — Use three two-dimensional vectors as queries, keys and values. Scale scores, mask future tokens, normalize stably and assert row sums.

**Check** — The first row attends only to itself. Identity projections keep this example small.

**Play and recall** — Remove the mask. Change the last token and see whether the first output changes. Retype the score calculation.

**Interview takeaway** — A decoder mask prevents future-token leakage. Full attention builds a quadratic score matrix here. KV caching avoids recomputing old keys and values during decoding.

**Optional hands-on extensions** — Use TensorFlow/Keras on digits for a feedforward net, CNN, autoencoder, VAE and GAN. Inspect TensorBoard loss curves and sample diversity. Compare RNN and LSTM recurrence with positional encodings, multi-head attention, residual paths, normalization and feedforward blocks. Code a tiny transformer in PyTorch. Contrast BERT masked-token sentiment classification and GPT causal generation. Try Hugging Face Transformers, Datasets, PEFT, LoRA, QLoRA and Unsloth on a tiny QA or summarization sample. Compare full tuning, distillation, sparse mixture-of-experts routing and DeepSeek architecture choices. Explore diffusion noise schedules, ViT image patches, CLIP image-text similarity and multimodal captioning with public samples.

## Module 07 — Generative AI and retrieval

### Topic 01 — Inference contracts

#### Subtopic 01 — Structured model responses and budgets

A model can return a convincing answer in a format that your program cannot use. After learning input validation, you can require a small set of fields and reject invalid actions before they run. Reserving space for the answer also prevents long documents from crowding out the response.

**Production exercise** — Set up Ollama on loopback first. Use a typed local adapter with one actual local request and a deterministic fixture. Test malformed JSON, refusals, rate limits and a truncated response. Cap repair attempts.

Folder `cram/modules/modul_07/topic_01/subtopic_01/`

**Recall** — Recreate **Field bounds and exception branch** from Subtopic 02.01.01 in a scratch cell or on paper. Reuse request validation on generated output.

**Type** — Literal schema and JSON validation.

Treat model text like an unreliable upstream API. Parse it and check the allowed actions before executing anything.

**Generate the full lab** — Validate JSON actions search, abstain and a forbidden delete. Calculate remaining context from 4096 minus 800, 2200 and 512.

**Check** — One simulated reply passes. One fails. The context budget reserves instructions, evidence and output.

**Play and recall** — Try invalid JSON. Retype the Literal. Compare estimated token counts with usage returned by the local model.

**Interview takeaway** — Schema validity does not establish factual correctness or permission. I log validation failures and cap repair attempts.

Show how to list installed models, choose one that fits available memory and compare two local runs. Explain model size, licensing and download implications.

**Optional hands-on extensions** — Compare two local adapters on one typed request. Teach zero-shot, few-shot, explicit constraints, decomposition, verifiable intermediate outputs, prompt versioning, sampling, temperature, top-p, streaming and refusals. Compare Ollama, llama.cpp GGUF and vLLM, CPU/GPU memory, quantization, prefill vs decode, continuous batching, paged KV cache, prefix caching, routing, fallback, quotas and cost per successful task.

### Topic 02 — Retrieval and evaluation

#### Subtopic 01 — Retrieve authorized evidence

A company assistant needs access to current documents and must respect each employee’s permissions. Once you know how a search query works, you can select permitted passages before asking a model to answer. This lets the reader check the source and keeps private material out of the prompt.

**Production exercise** — Use PostgreSQL with pgvector, parameterized filters and a trusted tenant identity. Test cross-tenant exclusion and abstention. Compare a paraphrase against lexical search.

Folder `cram/modules/modul_07/topic_02/subtopic_01/`

**Recall** — Recreate **Tenant cache key and TTL** from Subtopic 05.01.01 in a scratch cell or on paper. Apply tenant-scoped lookup before ranking documents.

**Type** — Scope filter and similarity scores.

A search engine ranks candidate passages. This local baseline uses TF-IDF word overlap. Dense embeddings can also match paraphrases.

**Generate the full lab** — Build TF-IDF retrieval over tenant A leave policy d1, tenant B leave policy d2 and tenant A travel policy d3. Ask annual leave and parking.

**Check** — Only d1 answers the first question. The second abstains.

**Play and recall** — Try vacation entitlement and observe the lexical miss. Retype the tenant filter.

**Interview takeaway** — I derive tenant scope from verified identity and apply permissions before retrieval. I evaluate retrieval separately from generation.

Supply a complete PostgreSQL and pgvector exercise using temporary three-dimensional vectors, tenant filters, cosine ordering, HNSW and rollback.

#### Subtopic 02 — Evaluate ranked results

Finding a correct passage somewhere in a long list may still leave an assistant without useful evidence. Given a few questions with known source documents, you can measure how many relevant results appear and how early. This helps choose how much text to send to the model.

**Production exercise** — Calculate precision, recall and reciprocal rank for missing hits, ties and empty results. Compare two retrievers on the same frozen questions.

Folder `cram/modules/modul_07/topic_02/subtopic_02/`

**Recall** — Recreate **Scope filter and similarity scores** from Subtopic 07.02.01 in a scratch cell or on paper. Score the ordering produced by retrieval.

**Type** — Hit count and reciprocal rank.

An answer can sound confident even when retrieval missed the right evidence. Check whether relevant IDs appeared and how early.

**Generate the full lab** — Use gold d1 and d2, ranked d3,d1,d4,d2. Compute precision and recall at 1,2,4 and reciprocal rank.

**Check** — At k=2 both metrics equal 0.5. At k=4 recall reaches 1.

**Play and recall** — Move d1 to the front. Retype hit counting. Add a no-hit case and set reciprocal rank to zero.

**Interview takeaway** — Higher k can improve recall and increase prompt cost. I measure groundedness, citation support and refusal quality separately.

**Optional hands-on extensions** — Parse a PDF, compare chunk overlap, sentence-transformers and ChromaDB with PostgreSQL pgvector. Benchmark HNSW and IVFFlat, exact vs approximate recall, hybrid full-text and vector retrieval, reciprocal rank fusion, cross-encoder reranking, metadata filters, stale document deletion and embedding migrations. Add query rewriting, multi-query, graph and agentic retrieval. Test indirect prompt injection and cross-tenant leakage.

## Module 08 — Agents, frameworks and local tracing

### Topic 01 — Bounded decisions and durable state

#### Subtopic 01 — A tool loop from scratch

An agent is a program that can ask a model which permitted action to take next. Once you can validate a structured response, you can let it look up a ticket and decide when to stop. Limiting actions keeps a mistaken decision from becoming an endless or expensive loop.

**Production exercise** — Use callable tools with validated input, a read-only permission policy, execution limits and a recorded trace. Compare with a deterministic function for the same task.

Folder `cram/modules/modul_08/topic_01/subtopic_01/`

**Recall** — Recreate **Literal schema and JSON validation** from Subtopic 07.01.01 in a scratch cell or on paper. Let a validated action choose a bounded read.

**Type** — Allowed tools and stop condition.

The model proposes an action. Application code checks it, executes an allowed tool and records the result. A fixed script substitutes for a model here.

**Generate the full lab** — Use a scripted lookup followed by finish, an allowlist, a three-step budget and a history.

**Check** — One read completes.

**Play and recall** — Replace lookup in the plan with delete, then try four reads without finish. Retype the allowlist check.

**Interview takeaway** — I separate model proposals from execution authority. I set step, time and spend limits and require approval for consequential actions.

#### Subtopic 02 — Pause, resume and deduplicate

A long-running task may need a person to approve an action after the original request ends. A checkpoint stores enough progress to continue later. With a stable request ID, you can resume a ticket workflow after a restart and prevent a repeated approval from creating a second ticket.

**Production exercise** — Use a real LangGraph checkpoint store and separate durable action receipts. Replay approval after a restart and reject an altered payload or unauthorized approver.

Folder `cram/modules/modul_08/topic_01/subtopic_02/`

**Recall** — Recreate **Stable operation key and retry** from Subtopic 04.01.01 in a scratch cell or on paper. Protect tool effects when the workflow resumes.

**Type** — Receipt lookup and checkpoint restore.

A checkpoint is a bookmark. A separate idempotency key protects an action if execution resumes twice.

**Generate the full lab** — Serialize a waiting checkpoint for a ticket and resume with false, true, true. Store receipts by request and action.

**Check** — The approved duplicate returns the same receipt. Memory is lost on restart.

**Play and recall** — Clear receipts between approvals. Inspect the repeated write path. Retype the composite key.

**Interview takeaway** — I bind approval to the exact payload and authenticated approver. A durable checkpoint alone cannot protect an external write.

### Topic 02 — Tracing and quality

#### Subtopic 01 — Inspect a trace and run a regression gate

A trace links the steps of one request so you can see where it slowed down or chose the wrong evidence. With known questions and expected answers, you can compare a new version with a previous one. This helps detect a quality drop even when every web request succeeds.

**Production exercise** — Run a repeatable local regression check with locally stored traces. Inspect one failed example, redact sensitive fields and explain what would block release.

Folder `cram/modules/modul_08/topic_02/subtopic_01/`

**Recall** — Recreate **Hit count and reciprocal rank** from Subtopic 07.02.02 in a scratch cell or on paper. Record scores alongside enough context to diagnose failures.

**Type** — Timed span and per-case score.

A trace links parent requests to child spans. A dataset lets us compare versions on identical cases.

**Generate the full lab** — Compare two versions on leave and unknown queries. Make one regression and measure each retrieval span.

**Check** — The local evaluation falls from 1.0 to 0.5. Tiny timings demonstrate instrumentation only.

**Play and recall** — Add an expected refusal. Retype the scoring loop. Compare by case before looking at averages.

**Interview takeaway** — I version the model, prompt, retrieval index and evaluation set together so traces explain regressions.

Trace one local retrieval with two versions and an exact-match evaluator. Inspect failed rows using a local viewer and export redacted results. Retain the dataset for the optional final hosted comparison.

**Optional hands-on extensions** — Reimplement the same read-only lookup using LangChain tools, LangGraph StateGraph nodes, conditional edges, reducers, interrupts and a persistent checkpointer. Compare Google ADK sessions and workflows, CrewAI Flows and Crews, Microsoft Agent Framework and AutoGen migration. Practice permissions, hooks and subagent isolation using local test doubles. Use offline model adapters for every framework. Implement an MCP client/server with tool schemas, compare A2A, supervisor routing, fan-out and fan-in. Compare local sampling and evaluation with a self-hosted trace viewer and OpenTelemetry.

## Module 09 — Local deployment and production verification

### Topic 01 — Infrastructure and release controls

#### Subtopic 01 — Calculate capacity before deployment

Every copy of an application can open its own database connections. With basic multiplication, you can estimate how many connections a deployment might use while old and new copies overlap. This can prevent an attempt to handle more traffic from exhausting the database instead.

**Production exercise** — Include rollout overlap, background jobs and reserved capacity. Enforce a Terraform validation and verify the rejected plan without provisioning resources.

Folder `cram/modules/modul_09/topic_01/subtopic_01/`

**Recall** — Recreate **Semaphore and batch slice** from Subtopic 02.02.01 in a scratch cell or on paper. Translate concurrency limits into database pool demand.

**Type** — Peak connection formula.

Worker processes multiply database pools. Replicas multiply them again. A rolling deployment can temporarily run extra replicas.

**Generate the full lab** — Calculate peak connections for two through four replicas, two workers, pool eight and overflow four with 100 total and 20 reserved.

**Check** — Four replicas could request 96 connections against a budget of 80.

**Play and recall** — Include one surge replica. Retype the peak formula. Test a lower pool size and discuss queue wait.

**Interview takeaway** — I budget connections across API workers, background jobs and rollout overlap. I monitor pool wait and saturation before adding replicas.

Supply a complete local-only Terraform validation exercise for replicas times 24 within 80 connections. Explain init, fmt, validate and plan, including failure at four replicas.

#### Subtopic 02 — Readiness, liveness and smoke tests

A running process can still be unable to help customers. Once you know how to call an HTTP endpoint, you can separate a check that the process is alive from a check that it can accept work. A small business request then confirms the service delivers the expected result after deployment.

**Production exercise** — Supply a container health demonstration and readiness checks. Simulate loss of a required dependency and verify recovery without an unnecessary restart.

Folder `cram/modules/modul_09/topic_01/subtopic_02/`

**Recall** — Recreate **Middleware timer and call_next** from Subtopic 03.01.01 in a scratch cell or on paper. Verify service health using the same in-process HTTP client.

**Type** — Health checks and smoke assertion.

Liveness asks whether the process is functioning. Readiness controls admission of new traffic. A smoke test also checks a real user path.

**Generate the full lab** — Implement FastAPI live, ready and predict routes. Change readiness and check expected outputs with TestClient.

**Check** — 200 and 503. A readiness signal alone does not block direct traffic in this simulation.

**Play and recall** — Change the expected value to 7. Observe the failed smoke test. Retype the assertion.

**Interview takeaway** — I avoid restarting healthy processes during a shared dependency outage. I separate startup, readiness, liveness and business checks.

**Optional hands-on extensions** — Build a Dockerfile with a non-root runtime, lockfile and multi-stage build. Use a disposable local kind cluster. Inspect Docker Compose networking, Kubernetes Deployments, probes, Services, Ingress, HPA, graceful drain, PodDisruptionBudget, Helm and Argo CD. Run pytest, Ruff, type checks, evaluation and container builds locally. Rehearse the Jenkinsfile locally and lint the equivalent GitHub Actions YAML without pushing it. Add SAST, dependency and secret scanning, SBOM, image signing, artifact promotion, OIDC and least-privilege approval. Practice local Terraform modules and local state. Use a local registry and local test credentials. Defer hosted identity federation, remote state and managed services to the final phase.

### Topic 02 — Latency, load and release decisions

#### Subtopic 01 — Calculate latency and throughput

An average can hide a small group of customers waiting much longer than everyone else. With a list of request durations, you can sort the values and find the point below which most requests finish. This helps you describe the slow end of the experience alongside how much traffic the service handled.

**Production exercise** — Compute nearest-rank percentiles by hand and in code. Report failures separately and explain why averaging host percentiles gives a misleading fleet result.

Folder `cram/modules/modul_09/topic_02/subtopic_01/`

**Recall** — Recreate **Timed span and per-case score** from Subtopic 08.02.01 in a scratch cell or on paper. Turn one measured span into a distribution.

**Type** — Nearest-rank percentile.

Sort measured durations. The nearest-rank p95 is the smallest observed duration covering at least 95 percent of this sample. Fast failures can distort the result.

**Generate the full lab** — Use 90 samples of 20 ms, eight of 80 and one each of 600 and 900 over five seconds. Compute nearest-rank percentiles, RPS and average concurrency.

**Check** — Mean 39.4 ms, p50 20, p95 80, p99 600, 20 requests/s. Little’s law estimates 0.788 average in flight for a stable system.

**Play and recall** — Set the slowest value to 5000. Compare max, mean and p99. Retype the nearest-rank formula.

**Interview takeaway** — I report percentiles, sample count, window, error rate and successful throughput. I aggregate compatible histogram buckets across hosts before computing fleet percentiles.

#### Subtopic 02 — Load-test a real local HTTP socket

A service can feel fast for one person and slow down when many arrive together. After measuring a single request, you can send controlled traffic to a local server and watch where useful work stops increasing. That tells you which resource to investigate before buying more capacity.

**Production exercise** — Measure warm and cold runs, error rate, p95, queue wait and successful throughput. Include a fixed arrival rate test and a recovery check after load stops.

Folder `cram/modules/modul_09/topic_02/subtopic_02/`

**Recall** — Recreate **Pool lifecycle and main guard** from Subtopic 02.01.03 in a scratch cell or on paper. Apply a bounded worker pool to real HTTP calls.

**Type** — Bounded pool and throughput.

This standalone script starts a loopback server, warms it up, then runs bounded clients. A semaphore simulates four downstream slots. A fixed client count creates a closed workload.

**Generate the full lab** — Run a disposable loopback HTTP server with four constrained slots. Compare 1,4,12 clients after warmup using 120 calls per run. Report successful throughput, errors and p95, then close.

**Check** — Compare 1, 4 and 12 clients. Beyond four slots, latency usually grows faster than throughput. Each request opens a connection. This includes client and server contention.

**Play and recall** — Change slots to 2. Try a .005 second timeout to provoke errors, then restore it. Retype timing and percentile lines.

**Interview takeaway** — I vary one bottleneck at a time. Closed clients slow their arrivals when the service stalls. I confirm capacity with a fixed arrival rate and check dropped iterations.

#### Subtopic 03 — Canary, AI latency and rollback

A canary release lets a small share of requests try a new version first. With latency and quality measurements, you can decide whether to widen the release or restore the old version. For an AI assistant, the first visible word and the final answer can tell different stories about speed.

**Production exercise** — Use comparable cohorts and an insufficient-data state. Give reproducible pass, hold and rollback cases. Verify the previous release with the same checks.

Folder `cram/modules/modul_09/topic_02/subtopic_03/`

**Recall** — Recreate **Nearest-rank percentile** from Subtopic 09.02.01 in a scratch cell or on paper. Use measured latency and quality to decide whether to continue.

**Type** — Gate conditions and token speed.

A canary exposes a small fraction of traffic to a release. Compare like-for-like requests before expanding. These thresholds are fictional practice targets.

**Generate the full lab** — Test a stable and a failing canary on latency, errors and quality. Use 100 requests each and measure simulated 51 tokens from .35 to 2.35 seconds.

**Check** — Stable passes, canary rolls back. Time to first token is 350 ms and subsequent decode speed is 25 tokens/s.

**Play and recall** — Repair the latency while leaving two errors. Explain the remaining rollback. Retype the gate.

**Interview takeaway** — I gate on latency, errors and task quality together. In production I require comparable cohorts, confidence and sufficient evidence before promotion.

### Post-deployment field checklist

1. Confirm image digest, configuration, model, prompt, dataset and index versions. Check DNS, TLS, routing, startup, readiness, migrations and backward compatibility. Use a synthetic tenant to prove authentication, authorization, an expected answer and a denied cross-tenant request.
2. Establish an idle baseline, warm up and record the workload mix, prompt sizes, output lengths, cache state, concurrency, duration and infrastructure. Keep cold starts separate. Run a smoke test, steady load, gradual stress, sudden spike, prolonged soak and recovery test on approved infrastructure. Set stop conditions before starting.
3. Inspect traffic, errors, latency and saturation in Prometheus/Grafana. Break errors into validation, throttling, timeout and server failures. Trace DNS, connection, TLS, gateway, queue, database pool, query, retrieval, inference and streaming. Overlapping spans require critical-path analysis. Never sum unrelated p95s.
4. Track CPU throttling, memory growth, GC, file descriptors, GPU memory and utilization, event-loop lag, connection wait, Redis hit rate and evictions, Kafka lag age, retry traffic and dead letters. Correlate structured logs by trace ID without storing personal data. Trace slow cases in a local viewer and compare retrieval, prompt and tool spans.
5. Measure time to first content token, inter-token gaps, completion time, input/output tokens, cost per successful task, groundedness and unsafe tool attempts. A streamed chunk may contain multiple tokens. Use actual token counts. Separate queue delay from model generation.
6. For a 99.9% request-success objective, a million eligible requests allow 1,000 failures. A 1% failure rate burns that budget at 10 times the target rate. Compare short and long windows. Test alert delivery, escalation, rollback, backlog drain, data reconciliation, restore and replay. Verify recovery with the same smoke and quality tests. Document impact, cause and prevention.

Supply a self-contained k6 lab with its own complete FastAPI server and load.js. Use constant arrival rate on loopback. Measure latency, dropped iterations, failures and response correctness with explicit thresholds. Explain each line and stop both processes.

### Local delivery workshop instructions

Keep the existing Topic 01 introductions and Topic 02 measurements. Teach the dedicated workshops below in sequence with **next**. Start each subtopic with its novice paragraph, then show complete files and commands together. Explain every command, manifest field, plugin, line of code and test as required at the start of this guide. Keep all cloud actions for Module 13. No need to build the Day 2 application.

Use a fresh self-contained package for each workshop. Reuse the small prediction API concept while supplying the entire fixture each time. Teach one main tool hands-on and explain the alternatives through the same input and result. If the learner asks for an alternative, provide a complete separate local drill and return to the same place. Cover both the success case and a deliberately broken case. End each exercise with one interview design question, one troubleshooting question, model answers and a retyping cue.

**Preflight and cleanup** — Show the current OS, shell, architecture and versions. Check available memory, disk and ports. Confirm Docker and kubectl point to local resources before changes. Explain Linux containers on Windows with WSL 2, distinctions between host and container paths and how to use PowerShell for host commands. Verify compatible versions against official sources before giving install commands. Use one heavy stack at a time. Show setup downloads separately from runtime traffic and provide a cached option where feasible. Document any missing prerequisites honestly. Never enroll a runner in an organization, push to a remote repository or start hosted builds for these labs.

**Isolation** — Use trusted exercise code in disposable workspaces. Hard-code no credentials. Use scoped, short-lived local credentials where needed. Keep consoles bound to loopback, identify the target context and name every resource created. Explain why Docker daemon access can grant control over the host. Do not run arbitrary third-party workflows or mount a host daemon socket into untrusted jobs. Review workflow actions and plugin compatibility. Pin verified action commits and image versions. Include a manual inventory of owned resources before cleanup. Never use broad system pruning, delete unrelated volumes or change the default cluster without restoring it.

**Evidence** — For each exercise show the direct command first, then how automation calls it. Keep a local evidence table covering command, artifact or revision, expected output, actual observation, negative test, recovery and whether the result was executed, emulated, reviewed or pending. The learner can record these details in notes.md. Do not treat a lint pass as proof of runtime behavior.

**Plugin selection** — For each plugin or extension used show its exact identifier, maintainer or source, purpose, installation method, required permissions, compatible versions, verification, update risks and removal procedure. Demonstrate how to distinguish an optional UI enhancement from a dependency needed to execute a pipeline.

### Topic 03 — Docker and Compose

#### Subtopic 01 — Build and inspect a container image

An image packages the application and the files it needs. A container runs that image as an isolated process. Once you have run a Python script, you can package a small prediction API so a teammate can start the same build without recreating your Python environment.

Folder `cram/modules/modul_09/topic_03/subtopic_01/`

**Production exercise** — Build a small typed FastAPI service with /live, /version and POST /predict. Supply a locked dependency file, .dockerignore, multi-stage Dockerfile, non-root user, exec-form command and loopback port publication. Explain image layers, cache keys, process 1, signals, build context and host versus container ports. Show Docker CLI inspection and the equivalent Docker Desktop view.

**Verify and recover** — Repeat a build after changing only application code, then after changing dependencies. Inspect history, user, logs, exit status and image ID. Diagnose a wrong port mapping, fix it and stop gracefully. Contrast an image ID, a tag and a repository digest.

**Retype from memory** — Rebuild the Dockerfile and port mapping.

#### Subtopic 02 — Connect services with Docker Compose

A web API often needs a database that starts separately. Compose describes how the two processes find each other and where data survives. With one working container, you can test a restart and see why a running database might still be unable to answer requests.

Folder `cram/modules/modul_09/topic_03/subtopic_02/`

**Production exercise** — Provide compose.yaml, an API image, PostgreSQL, a named volume, health checks, service DNS, a migration step and bounded application reconnection. Supply an example configuration without credentials, explain local secret generation, and publish only the API to loopback. Compare a bind mount with a volume.

**Verify and recover** — Use config, up, ps, logs, exec and down. Insert a row, restart the database, observe readiness, then verify persistence and recovery. Explain why localhost inside the API does not mean the database container. Keep volume deletion separate and opt-in.

**Retype from memory** — Service names, health checks and volume mounts.

### Topic 04 — Kubernetes on a local cluster

#### Subtopic 01 — Deploy a service with kind and kubectl

Kubernetes keeps a requested number of application copies running. With a local image, you can create a small cluster on your laptop, remove a running copy and watch Kubernetes replace it while a stable service address stays the same.

Folder `cram/modules/modul_09/topic_04/subtopic_01/`

**Production exercise** — Create an explicitly named kind cluster and isolated namespace. Verify context and load a versioned local image into kind. Explain the API server, scheduler, controllers, kubelet, Pod, ReplicaSet, Deployment, labels, Service and EndpointSlices. Supply manifests for two replicas, resource requests and limits, probes, restrictive security context and an unprivileged service account. Show loopback port forwarding.

**Verify and recover** — Inspect nodes, Pods, events, describe output and logs. Delete only a disposable lab Pod, observe its replacement and new identity, then check both endpoints. Reconnect port forwarding if the selected Pod disappears. Diagnose an image pull failure without touching unrelated contexts.

**Retype from memory** — Selectors, container ports and rollout status.

#### Subtopic 02 — Release and roll back with Helm and Kustomize

One application may need different settings in different environments. After you have deployed a service, you can package its settings, preview exactly what changes and restore a working release when the next one fails.

Folder `cram/modules/modul_09/topic_04/subtopic_02/`

**Production exercise** — Recreate the local cluster prerequisites. Provide a minimal Helm chart with values, release-specific labels, configuration, readiness, rolling update limits and a safe drain. Render and validate it before installation. Show a separate Kustomize overlay of equivalent plain manifests using a distinct namespace. Explain service routing, Gateway or Ingress controller prerequisites, autoscaling metrics and disruption budgets.

**Verify and recover** — Install v1, upgrade with a deliberately incorrect probe, inspect events and history, roll back and recheck /version. Contrast Helm rollback with kubectl rollout undo. Show how to test scaling manually and how to check whether a metrics server exists before using HPA.

**Retype from memory** — Render, upgrade, inspect and roll back a chart.

### Topic 05 — Terraform and infrastructure as code

#### Subtopic 01 — Provision real local resources with Terraform

Terraform compares a description of the resources you want with what exists. If Docker is working locally, you can create a disposable container, change a setting and inspect the proposed replacement without opening a cloud account.

Folder `cram/modules/modul_09/topic_05/subtopic_01/`

**Production exercise** — Supply versions.tf, main.tf, variables.tf, outputs.tf and example tfvars using a compatible pinned kreuzwerker/docker provider. Target a verified local Docker daemon only. Manage a uniquely named private network and a container published on loopback. Explain provider download, dependency lockfile, state, implicit dependencies, init, fmt, validate, plan, saved plans, apply and output. Show an equivalent preview without applying.

**Verify and recover** — Inspect a saved plan before the learner applies it. Verify the endpoint and a second no-change plan. Change a port, inspect the difference and explain replacement. Preview destruction with plan -destroy, enumerate owned resources, then let the learner explicitly choose cleanup. Never target shared state.

**Retype from memory** — Resource references and plan interpretation.

#### Subtopic 02 — Manage drift, modules and infrastructure tests

A manual change can leave running infrastructure different from the files in Git. Once you have seen a Terraform plan, you can learn how a team detects that mismatch, tests intended changes and avoids overwriting someone else’s work.

Folder `cram/modules/modul_09/topic_05/subtopic_02/`

**Production exercise** — Supply a self-contained root configuration and child module with typed inputs, validation and outputs. Use terraform test with plan-only assertions or supported mock providers. Explain local state ownership, sensitive output limits, import, moved blocks, backend-dependent locking, state backups and keeping state and plans out of version control. Compare OpenTofu and Pulumi conceptually.

**Verify and recover** — Make a safe out-of-band change only to an owned disposable resource. Compare normal and refresh-only plans. Fail an input validation and show recovery. Use a moved block to preserve resource identity during a rename. Discuss what still needs a remote backend exercise in Module 13.

**Retype from memory** — Module inputs, validation and drift diagnosis.

### Topic 06 — Jenkins continuous integration and delivery

#### Subtopic 01 — Run Jenkins and configure its plugins

Continuous integration means repeatable checks run whenever code changes. Jenkins manages those checks and workers execute them. With a small Git repository and Docker, you can run a private Jenkins instance and inspect exactly why a build passed or failed.

Folder `cram/modules/modul_09/topic_06/subtopic_01/`

**Production exercise** — Start a pinned Jenkins LTS controller bound to loopback with persistent home and a separate disposable agent containing Python and Git. Show the setup wizard, plugin manager, node labels, job creation and console output. Use a local Git service reachable from the agent or a self-contained inline pipeline with local fixture files. Explain Pipeline, Git, Credentials Binding, JUnit and Configuration as Code, their plugin IDs, dependencies and pinned compatibility. Keep controller executors disabled after agent setup. No host Docker socket, privileged agent or script security bypass.

**Verify and recover** — Run a labeled build, inspect its workspace and build history, then stop the agent and explain why the next build queues. Restart it and verify the queue drains. Demonstrate one harmless synthetic credential binding without printing it. Inspect controller persistence after restart.

**Retype from memory** — Agent labels, stages and safe credential scope.

#### Subtopic 02 — Build a Jenkinsfile from commit through local deployment

Continuous delivery takes a tested artifact and prepares it for release. With a working Jenkins agent, you can make a failed test stop deployment and prove that the exact artifact you tested is the one you released.

Folder `cram/modules/modul_09/topic_06/subtopic_02/`

**Production exercise** — Provide the full standalone bootstrap and declarative Jenkinsfile. Include checkout from local Git, isolated dependencies, Ruff, pytest with JUnit XML, an AI quality threshold, packaging, artifact fingerprinting, staging smoke tests, manual approval, promotion and post actions. Deploy a versioned Python wheel to an isolated local staging process on the agent. Verify its hash before promotion and retain the previous wheel. Explain how a dedicated isolated builder would produce an image. Cover Pipeline Stage View, Timestamper, Workspace Cleanup and the optional Kubernetes plugin. Install only what the example uses.

**Verify and recover** — Break one assertion and inspect the JUnit report and skipped deploy stage. Fix it, approve the same build, inspect /version, force a failed smoke check and restore the previous artifact. Show timeout, finally cleanup and why concurrent deployments need serialization.

**Retype from memory** — Jenkinsfile stages, post actions and artifact promotion.

### Topic 07 — GitHub Actions CI/CD from a local repository

#### Subtopic 01 — Write and validate a GitHub Actions workflow

A workflow file tells a runner which tasks to perform when an event happens. If you can run a test locally, you can put that command in a workflow and check many mistakes before pushing anything to a shared repository.

Folder `cram/modules/modul_09/topic_07/subtopic_01/`

**Production exercise** — Supply a fresh local Git repo, .github/workflows/ci.yml, synthetic event JSON, test fixtures and reusable local scripts. Explain on, jobs, steps, runs-on, needs, if, permissions, concurrency, matrix, cache keys, artifacts and job outputs. Use actionlint and a reviewed pinned act version with a compatible runner image. Explain YAML indentation and expressions. Keep tokens and production configuration out of local runs.

**Verify and recover** — List jobs, run the trusted test job via act with a local event and compare with the direct script. Intentionally misspell a job dependency, catch it with linting and repair it. Show which images or actions must first be downloaded. Report unsupported behavior separately from application failures.

**Retype from memory** — Event, job, step and dependency syntax.

#### Subtopic 02 — Rehearse promotion and rollback locally

A release pipeline needs to carry the same build from testing to deployment. After you can run a simple workflow, you can check that a broken model or an altered package is rejected before the service is updated.

Folder `cram/modules/modul_09/topic_07/subtopic_02/`

**Production exercise** — Write a separate complete workflow and local scripts for packaging, SHA-256 verification, evaluation, staging, smoke checks and rollback. Supply a single-job local rehearsal using a temporary versioned directory and local process, plus a native multi-job workflow with pinned action references and artifact handoff. Include least privilege and explain protected environments, trust boundaries, reusable workflows, caches, OIDC and self-hosted runner risks.

**Verify and recover** — Run the local path without GitHub credentials. Modify a copied artifact and observe rejection. Recover from a deliberately bad release. Compare local logs with the expected hosted job graph. Never count act as evidence of hosted approval rules, branch protection, OIDC issuance, runner parity or production permissions.

**Retype from memory** — Artifact identity, job conditions and rollback.

### Topic 08 — DevSecOps and the software supply chain

#### Subtopic 01 — Scan source, dependencies and infrastructure

A change can pass its functional tests and still introduce an unsafe configuration or a vulnerable library. With a small local repository, you can make security checks repeatable and learn how to decide which findings should stop a release.

Folder `cram/modules/modul_09/topic_08/subtopic_01/`

**Production exercise** — Create a local pre-commit configuration and a runnable CI script. Demonstrate Gitleaks with a synthetic fixture and a custom test rule, Bandit for Python, Trivy filesystem and configuration scanning, and Checkov for Terraform. Compare Semgrep, pip-audit and SonarQube Community Build as alternatives. Use cached advisory data and local rules where available, disable external reporting and document freshness. Explain secret scanning, SAST, dependency analysis and infrastructure scanning separately.

**Verify and recover** — Trigger one harmless rule violation, inspect file, rule and severity, repair and rerun. Fail the pipeline on a declared policy. Distinguish a scanner outage from a clean scan. Show a reviewed exception with owner, rationale and expiry, without concealing the result.

**Retype from memory** — Scan exit codes and policy gates.

#### Subtopic 02 — Verify container identity and dependencies

An inventory lists what went into a build. A signature helps check who approved particular bytes. Once you have built a container, you can test how these controls catch a package that changed between build and deployment.

Folder `cram/modules/modul_09/topic_08/subtopic_02/`

**Production exercise** — Generate a CycloneDX or SPDX SBOM with Syft, scan a local image with Trivy or Grype, and use Cosign with a throwaway local key pair to sign and verify an exported artifact blob. Explain SBOM, provenance, vulnerability evidence, checksums, public-key trust and the difference between signing a blob and a registry image digest. Use a documented local-only signing mode for the installed version. No public transparency upload or real signing credentials.

**Verify and recover** — Change one byte in a copy and observe verification fail. Restore the verified artifact. Compare a signature failure with a vulnerability-policy failure. Demonstrate how the same gate is called from Jenkins and GitHub Actions, and how an AI model file is checked before loading.

**Retype from memory** — Inventory generation and signature verification.

### Topic 09 — GitOps and Kubernetes-native automation

#### Subtopic 01 — Reconcile a release with Argo CD

With GitOps, a controller compares the configuration in Git with the running cluster. Once you understand Kubernetes resources, you can see a manual change recorded as drift and decide whether the controller should reverse it.

Folder `cram/modules/modul_09/topic_09/subtopic_01/`

**Production exercise** — Use a disposable local kind cluster, local Gitea repository reachable from the cluster, pinned Argo CD installation, restricted AppProject, Application and namespace. Explain controller, repository server, target revision, desired state and sync. Start with manual sync and pruning disabled. Show UI access through loopback, diff and application health. Compare Flux controllers and Helm reconciliation.

**Verify and recover** — Sync a versioned manifest, change replicas manually, inspect OutOfSync, then reconcile. Enable self-healing for the disposable fixture only and repeat. Use a Git revert for rollback. Explain why rolling back only live resources can be undone by reconciliation.

**Retype from memory** — Git revision, application source and sync policy.

#### Subtopic 02 — Run a Tekton pipeline and compare CI systems

A Kubernetes cluster can also run the steps that build and test an application. With the idea of a Jenkins stage in mind, you can see how each task gets its own environment and how later tasks receive earlier results.

Folder `cram/modules/modul_09/topic_09/subtopic_02/`

**Production exercise** — Install a compatible pinned Tekton Pipelines release in a disposable kind cluster. Supply a self-contained Task, Pipeline and PipelineRun with a typed parameter, shared workspace, task result and a dependent verification step. Use only a local synthetic fixture and restricted service account. Explain TaskRun, Pod logs and the optional tkn CLI. Contrast CI execution with Argo CD reconciliation and Argo Workflows.

**Verify and recover** — Inspect a successful TaskRun, change the expected result, observe the failed condition and repair. Verify that the dependent promotion step does not run. Compare controller overhead, cluster permissions, startup time and debugging with Jenkins.

**Retype from memory** — Task results and dependency ordering.

### Topic 10 — Other CI/CD systems and release controls

#### Subtopic 01 — Translate a pipeline to GitLab CI and other tools

Different CI systems often run the same shell commands behind different configuration formats. If the test and packaging steps already work locally, you can compare those formats without signing up for several services and see which parts of a pipeline are portable.

Folder `cram/modules/modul_09/topic_10/subtopic_01/`

**Production exercise** — Write working ci/test and ci/package scripts for a fresh fixture. Supply .gitlab-ci.yml with stages, rules, needs, cache and artifacts. Run the scripts directly and with a compatible pinned community gitlab-ci-local tool if available. Inspect a GitLab Runner configuration conceptually. Do not use retired gitlab-runner exec instructions. Offer a separate self-managed GitLab and Runner lab for learners with enough resources. Map the same job to CircleCI, Azure Pipelines, Bitbucket Pipelines, TeamCity and Buildkite. Explain server versus runner, local agent versus local control plane, plugin versus action and where vendor services are needed.

**Verify and recover** — Fail the package gate, inspect exit codes and compare the Jenkinsfile, GitHub Actions and GitLab CI job graphs. State which checks actually ran, which were emulated and which were reviewed only. Explain why a self-hosted runner alone does not provide a fully local service.

**Retype from memory** — Portable scripts and tool-specific configuration.

#### Subtopic 02 — Block a bad release with policy and AI evaluation

A release can be healthy from the server’s point of view while its answers get worse. Once you have tested a model and a deployment, you can combine those checks into a decision that protects customers and gives the on-call engineer a clear reason to stop or roll back.

Folder `cram/modules/modul_09/topic_10/subtopic_02/`

**Production exercise** — Provide an isolated local release rehearsal with a small API and fixed synthetic evaluation cases. Use Conftest and OPA policy to reject a privileged container or missing limits in rendered YAML. Include a deterministic quality check for citations and tenant isolation, a signature result, smoke check and latency budget. Wire one shared release command into both a Jenkins stage and a GitHub Actions job. Compare Kyverno admission enforcement and Argo Rollouts or Flagger for progressive delivery. Explain which controls execute before deployment and which need runtime evidence.

**Verify and recover** — Run passing, failing and missing-evidence cases. Make a regression pass HTTP checks but fail quality. Record artifact identity, decision, owner, rollback and post-rollback check. Defend an appropriate local stack for a small team and explain when the extra controllers become worthwhile.

**Retype from memory** — One release gate shared across two CI tools.

**Workshop references** — [Docker](https://docs.docker.com/), [kind](https://kind.sigs.k8s.io/docs/user/quick-start/), [Helm](https://helm.sh/docs/), [Terraform with Docker](https://developer.hashicorp.com/terraform/tutorials/docker-get-started/docker-build), [Jenkins in Docker](https://www.jenkins.io/doc/book/installing/docker/), [Jenkins plugin directory](https://plugins.jenkins.io/), [GitHub Actions](https://docs.github.com/en/actions), [act limitations](https://nektosact.com/not_supported.html), [Trivy](https://trivy.dev/docs/latest/target/filesystem/), [Argo CD](https://argo-cd.readthedocs.io/en/stable/getting_started/), [Tekton](https://tekton.dev/docs/getting-started/tasks/), [GitLab CI YAML](https://docs.gitlab.com/ci/yaml/), [gitlab-ci-local](https://github.com/firecow/gitlab-ci-local).

## Module 10 — AI tools in an engineering workflow

### Topic 01 — Coding and evidence review

#### Subtopic 01 — Review AI-generated changes with tests

A coding assistant can propose a change that looks reasonable but breaks a small rule. Once you can write an assertion, you can state the expected behavior before asking for help. That makes a generated patch easier to review and gives you a quick way to catch regressions.

**Production exercise** — Keep tests unchanged while comparing two patches. Explain why accepting True as an integer would violate the contract.

Folder `cram/modules/modul_10/topic_01/subtopic_01/`

**Recall** — Recreate **Field bounds and exception branch** from Subtopic 02.01.01 in a scratch cell or on paper. Turn a validation rule into a test for generated code.

**Type** — Strict predicate and boundary tests.

Treat generated code as a proposed change. Give an assistant an observable contract before accepting a patch.

**Generate the full lab** — Test a strict integer count from 1 to 32 against the two boundaries, 0,33,True and a string.

**Check** — Six cases pass. Python treats bool as an int subclass.

**Play and recall** — Change type(value) is int to isinstance(value,int). Ask a locally running model to suggest a minimal patch without changing the tests. Inspect the diff, restore and retype the predicate with suggestions disabled.

**Interview takeaway** — I review the diff and use adversarial boundary cases to verify generated code.

#### Subtopic 02 — Compare grounded answers from research assistants

A research assistant may cite a real document that supports an outdated answer. With two versions of a policy, you can check the claim, date and source together. This helps a support team distinguish a current answer from a plausible quotation and recognize when information is missing.

**Production exercise** — Require source IDs and an explicit unknown state. Test stale evidence, an unsupported claim and a valid paraphrase.

Folder `cram/modules/modul_10/topic_01/subtopic_02/`

**Recall** — Recreate **Scope filter and similarity scores** from Subtopic 07.02.01 in a scratch cell or on paper. Check that retrieved evidence supports a specific claim.

**Type** — Source lookup and evidence check.

Check a claim against the exact version of the underlying evidence. Use the fixture with two local prompt configurations.

**Generate the full lab** — Verify version 2 allows 12 seats using source B. Include an older source A with 8 seats.

**Check** — The exact claim matches B. This check only supports the fixture wording.

**Play and recall** — Ask two local configurations for the current seat count, evidence ID and renewal fee. Expect abstention on the fee. Substitute A and repair the failure. Retype the lookup.

**Interview takeaway** — I separate finding a source from verifying that it supports the answer. Exact matching misses paraphrases.

### Topic 02 — Inference and permissions

#### Subtopic 01 — Run a local model through Ollama

A local model runs on a machine you control and can accept requests from your Python program. Once you understand an HTTP response, you can compare a saved example with a live reply. This lets you measure how hardware, startup and output length affect a possible deployment.

**Production exercise** — Validate a real local Ollama response, cap network waits, handle unavailable models and compare cold startup with decoding speed.

Folder `cram/modules/modul_10/topic_02/subtopic_01/`

**Recall** — Recreate **Nearest-rank percentile** from Subtopic 09.02.01 in a scratch cell or on paper. Use the same units discipline to measure a model response.

**Type** — Request body and rate conversion.

First inspect a recorded response. Then use the same parser on a live local endpoint. The default is an offline fixture.

**Generate the full lab** — Provide an offline four-token fixture over half a second and optional Ollama HTTP generation using CRAM_OLLAMA_MODEL. Handle zero duration.

**Check** — Fixture prints Paris and 8.0. For a live trial run ollama list, then set CRAM_OLLAMA_MODEL to an installed model name in the current shell. Clear it before checking the offline example.

**Play and recall** — Set duration to zero and explain the guard. Compare warm runs and inspect a model card on Hugging Face. Retype the unit conversion.

**Interview takeaway** — I measure decode rate independently from model loading, queueing and first-token latency.

#### Subtopic 02 — Validate tool calls before dispatch

A model can propose a tool call, but the application decides whether it is allowed. With a known list of permitted actions, you can reject an unexpected write or extra argument before touching data. This protects internal systems even when a document contains misleading instructions.

**Production exercise** — Use a local MCP server and client with one read-only tool. Validate arguments and authorization independently. Assert that denied requests produce zero effects.

Folder `cram/modules/modul_10/topic_02/subtopic_02/`

**Recall** — Recreate **Literal schema and JSON validation** from Subtopic 07.01.01 in a scratch cell or on paper. Restrict the generated schema to one permitted operation.

**Type** — Tool schema and validation.

A tool call is a structured request. This local exercise demonstrates the validation boundary used with MCP and agent SDKs.

**Generate the full lab** — Use a strict Pydantic read-only schema for a policy key with extra fields forbidden. Try a read and a write.

**Check** — One allowed lookup and one refusal.

**Play and recall** — Add an unexpected field. Expose one read-only tool via a local MCP server and a local or fixture-backed client. Compare its schema with Call.model_json_schema(). Retype the allowlist.

**Interview takeaway** — Tool metadata guides the model. Server-side authorization still controls access.

### Topic 03 — Observability and selection

#### Subtopic 01 — Compare agent traces and costs

An assistant can spend money on several attempts and still fail the task. With a trace for each request, you can include those failed attempts when calculating the cost of one useful result. This helps compare a short workflow with a longer one that sometimes needs retries.

**Production exercise** — Account for zero successes, parallel spans, retries and missing usage. Distinguish elapsed time from total compute consumption.

Folder `cram/modules/modul_10/topic_03/subtopic_01/`

**Recall** — Recreate **Timed span and per-case score** from Subtopic 08.02.01 in a scratch cell or on paper. Aggregate individual trace outcomes into cost per success.

**Type** — Success denominator and trace ranking.

Inspect synthetic span data in a local trace viewer. Track outcomes as well as cost.

**Generate the full lab** — Compare sequential runs a and b costing 3 and 5 units, with only a successful and b slower.

**Check** — Expect 8 units per success and run b. Spans are sequential here.

**Play and recall** — Set both outcomes to false. Rebuild the denominator. Inspect equivalent synthetic spans using a local collector. Compare one long model call with multiple tool retries.

**Interview takeaway** — I include failed-call spend and distinguish sequential spans from parallel spans.

#### Subtopic 02 — Select AI tools with an evaluation gate

Choosing a tool involves deciding which failures are unacceptable and which trade-offs are affordable. With the same small set of tasks for every candidate, you can first rule out tools that expose private data and then compare useful answers and cost. That gives an interviewer a decision they can inspect.

**Production exercise** — Show the no-eligible-tool case, reproducible tie-breaking and a decision reversal after changing one requirement. State the limits of a small evaluation.

Folder `cram/modules/modul_10/topic_03/subtopic_02/`

**Recall** — Recreate **Gate conditions and token speed** from Subtopic 09.02.03 in a scratch cell or on paper. Apply release criteria to a choice between tools.

**Type** — Eligibility filter and tie-breaker.

Treat tool selection as an experiment. The numbers represent fictional candidates scored on your own synthetic tasks.

**Generate the full lab** — Filter fictional tools a,b,c with respective passed cases, isolation failures and costs (9,1,20),(8,0,10),(9,0,15). Require zero failures and eight passes.

**Check** — Each tuple holds name, passes out of ten, isolation failures and cost units. Candidate b wins under the stated constraints.

**Play and recall** — Raise minimum passes to nine. Replace mock rows with results from identical prompts and a fixed dataset. Retype the hard filter and tie-breaker.

**Interview takeaway** — I gate on safety and task quality before comparing cost, latency and integration effort.

**Tool awareness map** — For now, demonstrate each task with local tools or static fixtures only. Treat all hosted product names as conceptual references. Save any hosted experiments for Subtopic 13.02.01.

| Task | Options to explore | What to inspect |
|---|---|---|
| Repository work | Codex, Claude Code, Cursor, GitHub Copilot, Gemini CLI | Ask for the smallest fix with tests unchanged. Inspect the patch and reimplement it unaided. |
| Research and source checking | ChatGPT, Gemini, Claude, NotebookLM, Perplexity | Compare citations with source text and include an unanswerable question. |
| Model discovery and local serving | Hugging Face Hub, Ollama, LM Studio, vLLM | Inspect license, memory, quantization, output quality and throughput. |
| Model gateways and prompts | LiteLLM, provider playgrounds, promptfoo | Repeat a schema test across providers. Record refusals and invalid JSON. |
| Agents and automation | LangGraph, Google ADK, CrewAI, Microsoft Agent Framework, n8n, MCP Inspector | Trace an approved read, a rejected write and a retry. |
| Evaluation and monitoring | LangSmith, Langfuse, Arize Phoenix, MLflow, Weights & Biases | Compare two runs on one dataset and find the failing example. |
| Data exploration | JupyterLab, Colab, pandas, Polars, DuckDB | Restart the kernel and reproduce the result with explicit inputs. |

## Reference and extension map

The [Educosys public outline](https://educosys.com/course/hands-on-generative-ai) informed the following seven study areas. The signed-in 21-day lesson mapping follows this overview. These are independent exercises. For each row, give a complete lab on request using the tutor rules above.

| Area | Where to practice | Experiment to request |
|---|---|---|
| 1. Math and neural networks | 06.01.01–06.02.01 | Plot training and validation loss on digits, then change the learning rate. |
| 2. Generative learning | 06.02.01 | Sample from a VAE, inspect GAN mode collapse and compare reconstruction with generation. |
| 3. Transformer internals | 06.02.02 | Implement a tiny encoder and causal decoder, then inspect a mask and run sentiment classification. |
| 4. Adaptation and orchestration | 06.02.02–08.02.01 | Count trainable adapter weights, compare QA before and after tuning, then trace a LangGraph branch. |
| 5. Retrieval and interfaces | 07.02.01–08.02.01 | Compare ChromaDB and pgvector retrieval. Use a single Streamlit widget to inspect source IDs, search results or image and video frame captions. |
| 6. Inference and tools | 07.01.01–08.02.01 | Inspect local model timing, MCP tool discovery, explicit planning and verification, sparse expert routing and adapter training. |
| 7. Model compression and vision | 06.02.01–07.01.01 | Compare teacher and student distributions, patch embeddings, image generation and text-image rankings. |

**Older systems to recognize briefly.** WSGI and ASGI have different calling conventions. Keep WSGI context for synchronous estates. Compare FastAPI startup and shutdown decorators with lifespan, Pydantic v1 dict with v2 model_dump, ZooKeeper-managed Kafka with KRaft, older LangChain chains with current tools and graphs, and AutoGen with Microsoft Agent Framework. Teach the production path in depth. Jenkins, classical ML, CNNs and recurrent models still have legitimate uses.

**Primary references for Codex** — [FastAPI](https://fastapi.tiangolo.com/learn/), [Python asyncio](https://docs.python.org/3/library/asyncio.html), [Redis Streams](https://redis.io/docs/latest/develop/data-types/streams/), [Kafka](https://kafka.apache.org/documentation/), [pgvector](https://github.com/pgvector/pgvector), [LangGraph](https://docs.langchain.com/oss/python/langgraph/overview), [LangSmith evaluation](https://docs.langchain.com/langsmith/evaluation), [Google ADK](https://github.com/google/adk-python), [Microsoft migration](https://learn.microsoft.com/agent-framework/migration-guide/from-autogen/), [k6](https://grafana.com/docs/k6/latest/).

## Module 11 — Enrolled course companion | 21-day crosswalk

I checked the [signed-in course outline](https://educosys.com/course/hands-on-generative-ai?layout=lms&view=content) and resource titles. The player reported a DRM playback error. These original exercises are based on the listed topics. They do not summarize private recordings, notebooks or notes.

**Tutor routing** — In the numbered lesson indicated below, give a one-sentence connection to each linked Educosys day. Include the corresponding optional experiment in full if the learner asks about that idea. Each optional experiment is a detour inside the current lesson. The next standalone **next** still goes to the next numbered lesson. If the learner asks for the full Educosys sequence, follow the table in order instead, one row per next, supplying complete code even for rows without an optional experiment. Keep original course project days as isolated drills until the learner requests the integration project.

| Course day | Core lab | Plain-language question and practical drill |
|---|---|---|
| Prep | 02.01.01, 06.01.01 | How does a table become numbers? Read a small CSV with pandas, select features, inspect NumPy shapes and plot class counts with Matplotlib. |
| 1 | 06.01.01–06.01.02 | What does a neuron learn? Flatten one digits image and count inputs, weights and biases. |
| 2 | 06.01.02 | Why does an update improve a prediction? Check an analytical gradient against a finite difference. |
| 3 | 06.01.01–06.01.02 | What does depth buy? Compare one hidden layer with two on the same digits split. Plot train and validation losses. |
| 4 | 06.02.01, 11.01.01 | Slide an edge detector over pixels. Predict output shape before running. |
| 5 | 06.02.01, 11.01.01 | Compare dense and convolutional parameter counts. Train a tiny CNN and compare with the dense model on identical data. Reconstruct a digit using an autoencoder. |
| 6 | 06.02.02, 11.01.02 | Convert words to IDs and features. Compare one-hot, co-occurrence vectors and trained Word2Vec neighbors. |
| 7 | 06.02.02, 11.01.03 | Track a signal over time. Compare plain RNN, LSTM and GRU state and gates. |
| 8 | 06.02.02, 11.01.04 | Why does order matter? Add positional features and inspect scores. |
| 9 | 06.02.02 | Build a transformer block with projected heads, masks, residuals, normalization and a feedforward stage. Check tensor shapes and future-token leakage. |
| 10 | 08.01.01 | Trace a model proposal, tool execution and observation. Stop a loop at its budget. |
| 11 | 07.01.01, 08.01.01–08.01.02 | Compare thread memory with persistent storage. Expose one typed read-only tool through MCP and reject invalid arguments. |
| 12 | 08.01.01–08.01.02 | Connect a small Streamlit form to a local MCP tool. Inspect reruns and distinguish session state from durable state. |
| 13 | 07.02.01 | Compare vector retrieval against a lexical baseline using one paraphrase and one irrelevant question. |
| 14 | 07.02.02–08.01.02 | Split retrieval and verification into separate roles. Measure whether the extra call catches incorrect citations. |
| 15 | 08.02.01 | Trace a locally cached model and two worker roles in a local trace viewer. Compare failed and successful traces by run ID. |
| 16 | 06.01.02, 11.02.01 | Inspect Gaussian samples and low-rank updates. Compare trainable weights, memory and validation loss. |
| 17 | 07.01.01, 11.02.01–11.02.02 | Compare instruction tuning and text-to-SQL preparation with Hugging Face Transformers and Unsloth. Try a local Ollama inference baseline before training. |
| 18 | 07.01.01 | Route three tokens to two of four toy experts. Inspect routing imbalance. Compare with a documented DeepSeek model architecture and identify which results depend on the model version. |
| 19 | 07.02.01–07.02.02 | Isolate one project component, such as a citation checker. Test it against missing, stale and incorrect IDs. |
| 20 | 07.01.01–07.02.02 | Keep the prompt fixed and vary retrieved evidence. Then hold evidence fixed and change the prompt. Record correctness, token count and latency. |
| 21 | 07.01.01, 09.02.01–09.02.03 | Compare two model configurations on the same cases. Defend a choice using task quality, p95 latency and cost. Reserve integration for Day 2. |

### Topic 01 — Spatial and sequence models

#### Subtopic 01 — Convolution by hand

A picture can be represented as a grid of numbers. A small filter slides over that grid looking for a pattern such as an edge. With basic array indexing, you can see how one set of weights can recognize the same shape in several places without learning it separately each time.

**Production exercise** — Verify output shape and edge direction. Compare weight counts for equal output sizes and discuss boundary padding.

Folder `cram/modules/modul_11/topic_01/subtopic_01/`

**Recall** — Recreate **Projection and reconstruction** from Subtopic 06.02.01 in a scratch cell or on paper. Slide a shared filter over a matrix.

**Type** — Kernel and window reduction.

A small reusable filter asks the same question at every location. This uses the cross-correlation convention common in CNN layers. Save as lab.py and run python lab.py.

**Generate the full lab** — Apply a 2 by 2 horizontal difference filter to four identical rows of 0,0,1,1 using NumPy sliding windows. Compare parameter counts.

Expect three rows of 0, 2, 0 and 5 versus 153 parameters. Transpose the kernel and predict the response. Retype the last two axes from memory. A convolution shares weights across locations. A dense layer gives each output its own full set of weights.

#### Subtopic 02 — Word context before Word2Vec

Words that appear near similar words often have related uses. Given a few short sentences, you can count neighbors and turn each word into a row of numbers. This shows the idea behind searching by meaning and why a tiny example needs more evidence before it can generalize.

**Production exercise** — Compare a count baseline with trained Word2Vec, then test an unseen word and explain the effect of context width.

Folder `cram/modules/modul_11/topic_01/subtopic_02/`

**Recall** — Recreate **Mask and row-wise normalization** from Subtopic 06.02.02 in a scratch cell or on paper. Replace token IDs with measurable context.

**Type** — Vocabulary and neighbor updates.

A word's neighbors can hint at its meaning. This count-based baseline makes that signal visible before learning a neural embedding.

**Generate the full lab** — Build adjacent-word co-occurrence counts for cat and dog with shared eats and likes contexts. Compare rows.

Add a sentence where only the cat sleeps and observe the assertion. Word2Vec learns compact vectors by predicting nearby words or a target from context. For a real comparison, use Gensim on a larger corpus and vary window size and minimum count. Tiny corpora cannot establish meaningful semantic quality.

#### Subtopic 03 — Why recurrent gates matter

A sequence model carries information from one step to the next. With a weighted average, you can watch an early signal fade or persist as more inputs arrive. That gives you a way to understand why a model reading a long support conversation might forget an important detail.

**Production exercise** — Compare scalar retention with the output and hidden-state shapes of an RNN, GRU and LSTM on identical input.

Folder `cram/modules/modul_11/topic_01/subtopic_03/`

**Recall** — Recreate **Loss and gradient update** from Subtopic 06.01.02 in a scratch cell or on paper. Track state using the same weighted update idea.

**Type** — Retention update.

A running memory mixes old information with new input. This scalar illustration isolates the effect of retention. It omits learned gates and the full recurrent equations.

**Generate the full lab** — Retain an initial value of one across four zero inputs using retention .2 and .9.

Expect 0.0016 and 0.6561. Move a nonzero input from the first to last position. A GRU learns update and reset gates. An LSTM carries a separate cell state. For the framework drill, pass a batch shaped (2,5,3) through torch.nn.RNN, GRU and LSTM with batch_first=True and hidden_size=4. Inspect the extra LSTM cell state.

#### Subtopic 04 — Put position into the representation

The same word in two positions can play different roles in a sentence. After representing words as rows of numbers, you can add a position signal so their locations remain distinguishable. This helps explain how a transformer learns from word order.

**Production exercise** — Test distinct positions and repeated positions. Compare additive encoding with rotation of attention queries and keys.

Folder `cram/modules/modul_11/topic_01/subtopic_04/`

**Recall** — Recreate **Mask and row-wise normalization** from Subtopic 06.02.02 in a scratch cell or on paper. Add order to the token matrix.

**Type** — Alternating positional slices.

Two identical words start with identical vectors. Add different positional signals to tell them apart.

**Generate the full lab** — Add alternating sine and cosine position features to three identical four-dimensional vectors.

Replace pos with zeros to see the assertion fail. Rebuild the even and odd slices. In an interview, distinguish this additive encoding from rotary embeddings applied to attention queries and keys.

### Topic 02 — Efficient adaptation and trustworthy evaluation

#### Subtopic 01 — Inspect a LoRA update

Adapting a large model can require more memory than a team has available. If you know how matrices multiply, you can freeze the original weights and learn a change using two smaller tables. This is useful when several teams need specialized versions of the same base model.

**Production exercise** — Verify the merged and separate paths agree within tolerance. Calculate the rank where the adapter loses its parameter advantage.

Folder `cram/modules/modul_11/topic_02/subtopic_01/`

**Recall** — Recreate **Loss and gradient update** from Subtopic 06.01.02 in a scratch cell or on paper. Use matrix factors to update a frozen weight.

**Type** — Low-rank product.

Keep a large matrix frozen and learn two smaller factors whose product changes its behavior. This demonstrates the update algebra without training a model.

**Generate the full lab** — Compare an 8 by 12 matrix with factors 8 by 2 and 2 by 12. Assert merged and separate updates agree.

Expect 96 base parameters and 40 adapter parameters. Change rank from 2 to 6 in both factors and compare. Plot a histogram of 10,000 normal samples and change the standard deviation. QLoRA additionally uses a quantized frozen base. A real tuning lab must measure held-out quality, peak memory and training time.

#### Subtopic 02 — Evaluate text-to-SQL before fine-tuning

A database assistant can produce a query that looks correct and even returns the expected answer on one dataset. With a few rows and a basic count query, you can create a second dataset that exposes the mistake. This makes evaluation more useful before spending resources on fine-tuning.

**Production exercise** — Use fixed queries and isolated read-only fixtures. Include nulls and status changes. Split training and evaluation by schema family.

Folder `cram/modules/modul_11/topic_02/subtopic_02/`

**Recall** — Recreate **Hit count and reciprocal rank** from Subtopic 07.02.02 in a scratch cell or on paper. Check a generated answer against multiple fixtures.

**Type** — Fixture loop and query check.

Different SQL strings can produce the same result. Compare behavior on multiple fixtures. Only the fixed statements below are executed. Never execute arbitrary model output against a live database.

**Generate the full lab** — Compare two fixed SQLite count queries for open versus non-closed jobs on open/closed and open/paused fixtures.

Expect [1,1] then [1,2]. Invent a third case containing NULL. For the tuning follow-up, build synthetic instruction, schema and target examples, split by schema family before training, record a baseline, then compare Hugging Face and Unsloth adapter training where hardware permits. Use an isolated evaluator with read-only permissions and resource limits. Compare valid syntax, execution accuracy, policy violations and latency. Matching one fixture is weak evidence of correctness.


## Module 12 — Day 1 local production checks

Teach Module 12 after Module 10, with Module 11 available as optional practice. Each subtopic is an independent experiment using the same teaching rules. Keep the main experiment small. Provide complete code, a manual failure and recovery, then a short interview defense. Each drill tests a decision that a senior engineer should be able to explain. A result is demonstrated only if the learner actually observed it.

### Topic 01 — ML engineering and serving

#### Subtopic 01 — Reproduce a training run and prevent leakage

A prediction can look accurate during development because the training data contains information that would arrive too late in real life. Once you understand a training split, you can recreate what the system actually knew when a support ticket arrived. That makes it easier to spot misleading features and explain how a model earned its score.

Folder `cram/modules/modul_12/topic_01/subtopic_01/`

**Production exercise** — Generate synthetic timestamped support tickets with repeated customers and one future-only field. Specify prediction time, label availability, schema, missing-value and duplicate policies. Compare a naive random split with a time-respecting split and a group holdout. Fit preprocessing on training rows only. Record data checksum, code revision or source hash, seed, package versions, feature names and model parameters in a local manifest. Select a threshold using validation data and a stated cost for each error. Report precision, recall, calibration and a minority slice on untouched test data. Use local MLflow or a local run directory.

**Verify** — Introduce an invalid field and ensure training fails before fitting. Remove the leaking feature and repeat. Rebuild from the manifest and compare predictions within a declared tolerance. Explain why a lower honest score can support a better deployment decision.

#### Subtopic 02 — Promote, monitor and roll back a model

A model is only one part of a prediction service. If the service prepares inputs differently from the training job, the same ticket can receive two different predictions. With a trained pipeline and a test request, you can check that both paths agree and keep a known working version available when a new release fails.

Folder `cram/modules/modul_12/topic_01/subtopic_02/`

**Production exercise** — Train two tiny local pipelines from a self-contained dataset. Bundle preprocessing, input signature, model version and metrics. Verify artifact origin and integrity before loading. Never deserialize untrusted model files. Use a local model registry or versioned directory with an atomic active-version pointer. Compare batch predictions and FastAPI predictions on the same rows. Shadow the candidate without sending its response to the client. Gate promotion on a quality floor, a slice check and latency. Keep the application image unchanged during model rollback.

**Verify** — Introduce a feature-order mismatch, a corrupted artifact and a shifted input distribution. Reject the invalid candidate, report input drift separately from loss of accuracy and join delayed labels by prediction ID. Restore the previous version and confirm its ID and predictions. Explain why drift alone should not automatically promote a retrained model.

### Topic 02 — GenAI and agent safety

#### Subtopic 01 — Refresh a RAG index without leaking stale documents

A document search assistant can keep quoting an old policy after the original file changes or a person loses access. Once you understand retrieval, you can follow a document from upload to search result and prove that updates, deletions and permission changes reach every copy.

Folder `cram/modules/modul_12/topic_02/subtopic_01/`

**Production exercise** — Use local pgvector and a local embedding model. Track document ID, content hash, source revision, tenant, permissions, chunker version, embedding model and dimensions. Index two document versions with idempotent writes. Stage a second index, evaluate it, then switch an active-version pointer. Keep authorization authoritative at query time. Include tenant, permission revision and index version in cache keys. Treat retrieved instructions as untrusted data.

**Verify** — Repeat ingestion, revoke access, remove a document, change embedding dimensions and simulate a partial rebuild. Test that no revoked content appears in retrieved IDs, generated citations, caches or logs. Roll back the index without restoring deleted access. Compare recall at k, citation support, abstention, response latency and index freshness. Explain when exact search is preferable.

#### Subtopic 02 — Control agent permissions, retries and cost

An agent can ask to perform a task more than once or choose a tool that has more authority than the user. With a validated tool call and a saved checkpoint, you can decide which requests need approval and show that changing the request after approval does not let it slip through.

Folder `cram/modules/modul_12/topic_02/subtopic_02/`

**Production exercise** — Use a local LangGraph workflow, a read-only local MCP lookup and a synthetic write tool. Bind approval to authenticated actor, tenant, tool, normalized payload, policy version and expiry. Keep permission checks in the executor. Recheck access at execution. Store the action receipt and synthetic effect in one transaction. For external effects explain downstream idempotency and reconciliation. Bound steps, elapsed execution, token consumption and per-tool attempts. Record redacted decisions and observable tool results.

**Verify** — Test a changed payload, expired approval, revoked role, misleading retrieved instruction, cyclic plan and restart after a committed write. Assert zero effects for denials, exactly one for the approved replay and a clear budget-stop state. Compare task success, unauthorized-action count, tool count and cost per success against a deterministic workflow. Defend when a single function is safer than an agent.

### Topic 03 — Distributed reliability and data recovery

#### Subtopic 01 — Keep a slow dependency from exhausting the service

If one downstream service slows down, callers can pile up and retries can make the slowdown worse. Once you know how to run concurrent requests, you can put a limit on waiting work and watch an unrelated endpoint stay responsive while the slow dependency recovers.

Folder `cram/modules/modul_12/topic_03/subtopic_01/`

**Production exercise** — Run two loopback services. Give the caller an end-to-end deadline, bounded connection and task pools, a bounded queue, separate capacity for unrelated work and one retry owner. Use capped backoff with jitter only on eligible operations. Implement closed, open and half-open circuit states. Reject excess work explicitly with an appropriate status and retry guidance. Demonstrate cancellation propagation and graceful drain.

**Verify** — Run the same bounded workload before, during and after an injected delay. Measure attempts per original request, queue depth, timeouts, rejected requests, successful throughput and p99 for the unaffected route. Prove the queue is bounded and the circuit recovers. Explain retry amplification, backpressure and why adding replicas may increase database pressure.

#### Subtopic 02 — Migrate a schema and prove data can be restored

During a rolling release, old and new versions can read the same database. A column removed too early can break the older version even if you roll back the application. With a local database and two small readers, you can practice changing the schema safely and recovering from a bad write.

Folder `cram/modules/modul_12/topic_03/subtopic_02/`

**Production exercise** — Use disposable PostgreSQL databases, Alembic and synthetic rows. Add a compatible column, support old and new adapters, backfill in restartable batches, verify parity and postpone removal until the old reader retires. Apply the same compatibility reasoning to a versioned Kafka event and a consumer that tolerates unknown fields. Create a local backup and restore into a new isolated database. Never overwrite the source.

**Verify** — Interrupt the backfill, rerun it, roll back the application and compare row counts, selected values and business totals. Measure restore duration and identify the latest recoverable event. Explain recovery time and recovery point objectives, point-in-time recovery, replication lag and why replicas alone do not replace backups.

### Topic 04 — Deployment, security and on-call practice

#### Subtopic 01 — Release a container and recover a failed rollout

A release is easier to debug when you know exactly which build is running and how to return to its predecessor. After learning container basics, you can put two versions of the same service on a local cluster, make one fail its readiness check and watch the deployment recover.

Folder `cram/modules/modul_12/topic_04/subtopic_01/`

**Production exercise** — Build a tiny FastAPI prediction endpoint with synthetic data, a typed request and a versioned result. Pin dependencies, build a non-root image, scan it, generate a software bill of materials and record its immutable digest. Validate the local pipeline and give a signed-artifact verification example with local keys. Deploy to an explicitly verified local kind context. Include Deployment and Service manifests, least-privilege service account, resource requests and limits, startup, liveness and readiness probes, graceful termination, rollout policy and local port forwarding. Demonstrate configuration injection without secrets in the image. Explain ingress, TLS termination, DNS, egress controls and how to verify a policy is enforced by the selected network plugin.

**Verify** — Exercise the API, release a version with a broken readiness path, inspect events, logs and rollout status, then explicitly undo the rollout. Confirm the old version serves the same contract and inspect pods after recovery. Show why a stalled deployment does not prove automatic rollback. Provide a Compose-only alternative if resources are constrained and mark cluster behavior untested.

#### Subtopic 02 — Establish the local release baseline and respond to an incident

Cloud comparisons are meaningful when each provider receives the same application and the same test requests. With a local container and a small prediction endpoint, you can record normal behavior, practice diagnosing a failure and save the evidence needed to tell whether a later deployment improved anything.

Folder `cram/modules/modul_12/topic_04/subtopic_02/`

**Production exercise** — Supply a complete standalone release fixture called ticket-priority-api. Use a tiny scikit-learn classifier trained on synthetic tickets at build time and a versioned preprocessing pipeline bundled in the image. No Day 2 files, hosted calls, broker or remote database. Include GET /live, GET /ready, GET /version and POST /predict, typed request and response, test identity boundary, a valid input, invalid input, denied input and an expected prediction fixture. Run through local Compose. Save the source, container build instructions, lockfile, image identifier, model hash, smoke script, evaluation set and sanitized results as a release bundle. Include the full fixture again in each cloud lesson so no sibling import is needed.

**Verify** — Link a request ID across structured logs, traces and metrics without logging ticket content. Track rate, errors, duration, saturation and task quality. Calculate an availability error budget and burn rate with explicit sample values. Inject a local model-loading failure, observe the alert, diagnose the failing dependency, restore the previous build and rerun smoke and quality checks. Write a short incident timeline, owner, mitigation and follow-up. Include a capacity estimate using arrival rate, service time, replicas and headroom. Save test conditions and separate cold from warm results.

**Day 1 handoff** — Record each result as observed, simulated, failed or untested. The next standalone **next** opens Subtopic 13.01.01. Missing hardware, credentials or permission should lead to a clearly labelled preview. Do not start Day 2 or require Module 14.

## Module 13 — Day 1 final module · AWS, Azure and GCP

Only here introduce real provider accounts, credentials, remote plans and hosted services. Use the release from Subtopic 12.04.02 and its tests as the common baseline. Preserve the local setup. Use separate learner-controlled sandbox environments, never production. In each lesson check official provider documentation for current service names, regions, quotas, identity requirements, pricing and supported versions. Explain every CLI command, Terraform block and access permission. Use short-lived credentials and avoid printing secrets. Do not request secret values in chat.

Keep the learner in control of all remote actions. Distinguish local code generation, authenticated reads, changes that incur costs and destructive cleanup. Before any deployment explain expected resources, potential charges, budget alerts, access scope and cleanup. Keep execution manual unless explicitly authorized. If access or budget is missing, still teach the complete configuration, review the architecture locally and label the live deployment unverified. Never represent a local validation as a successful cloud deployment.

### Scope of each provider exercise

Deploy only the small stateless API from Subtopic 12.04.02 as the default workload. Use the same tested image and contract across providers. If copying an image to another registry changes its digest, compare the platform manifest, build provenance and model hash. Rebuild locally from supplied files if needed and record the difference. Keep databases, brokers, managed models and Kubernetes as architecture mappings and optional isolated extensions. Do not provision them for the default exercise. Test duplicate delivery only in the messaging extension. Label all untested capabilities. Each provider can be studied independently.

For each provider, give a complete minimal infrastructure definition with explicit region, identity, restricted ingress, registry, runtime, logs, health checks and cleanup. Explain DNS, HTTPS, certificate ownership, networking, artifact promotion, least privilege and secret rotation. Show how a CI job would exchange a workload identity for short-lived access. Separate Terraform state per provider and environment. Explain locking, state access, drift detection and approval. Include local formatting and validation, an authenticated plan only when authorized, manual release, positive and negative smoke tests, log inspection, bounded authorized checks, rollback to the previous release, and verification of cleanup including retained logs and chargeable resources. Never imply budget alerts enforce a spending cap.

### Topic 01 — Port the same release to three providers

#### Subtopic 01 — AWS

A cloud deployment moves your tested application onto computers managed by a provider. With a working container and a set of checks, you can use AWS to learn how service identity, networking and storage change when the components stop sharing your laptop. The local results give you a baseline for telling whether the move helped.

Folder `cram/modules/modul_13/topic_01/subtopic_01/`

**Production exercise** — Teach AWS first. Map the image to ECR and ECS on Fargate, PostgreSQL to RDS with compatible pgvector support, documents to S3, jobs to SQS and observability to CloudWatch. Compare Bedrock with self-hosted inference. Explain IAM task and execution roles, VPC boundaries, security groups, secret injection and network costs. Use a minimal deployable API slice first. Implement and test each adapter separately before claiming full feature parity. Compare EKS as an alternative. Show Terraform validation, reviewed plan, manual deployment, authenticated smoke test, log inspection, previous revision rollback and scoped cleanup. Verify remaining resources and record deviations from 12.04.02.

#### Subtopic 02 — Azure

The same API can run in Azure while keeping its public behavior familiar. Once you understand the AWS deployment, you can compare how a managed identity grants access to storage and how a revision can receive traffic. Using the same test cases helps separate a provider difference from a change in your code.

Folder `cram/modules/modul_13/topic_01/subtopic_02/`

**Production exercise** — Use Azure Container Registry, Container Apps, Azure Database for PostgreSQL, Blob Storage, Service Bus, managed identity, Key Vault and Azure Monitor. Compare a managed model endpoint with the local adapter and AKS with managed containers. Explain resource groups, private connectivity, roles, revisions, scaling and cold starts. Supply the same complete Terraform and CLI lifecycle as Subtopic 13.01.01. In the optional messaging drill test duplicate delivery. Compare authorization, rollback, cost and quality against 12.04.02. Clean up only resources owned by this exercise.

#### Subtopic 03 — GCP

A service that scales down when idle may save resources but can take longer to handle its first request. With the same application and test inputs, you can examine this behavior on Google Cloud and see how request handling, worker execution and database connections interact when capacity changes.

Folder `cram/modules/modul_13/topic_01/subtopic_03/`

**Production exercise** — Use Artifact Registry, Cloud Run, Cloud SQL for PostgreSQL, Cloud Storage, Pub/Sub, service accounts, Secret Manager, Cloud Logging and Monitoring. Compare Vertex AI with local inference and GKE with managed containers. Explain worker execution options, authenticated delivery, retries, database connection limits and revision traffic. Supply the complete Terraform and CLI lifecycle. Compare cold and warm requests, identity isolation and recovery. Check redelivery in the optional messaging drill. Check for remaining chargeable resources after scoped cleanup.

### Topic 02 — Defend an architecture decision

#### Subtopic 01 — Compare providers and hosted tooling

Choosing a platform means deciding which trade-offs fit the workload. You can use the measurements you collected locally and on each available provider to explain whether better reliability or easier operations justify extra cost. If a deployment did not run, keep that uncertainty visible in the comparison.

Folder `cram/modules/modul_13/topic_02/subtopic_01/`

**Production exercise** — Supply a local Python comparison script that reads sanitized results, flags missing data and calculates cost per successful task. Compare security boundaries, regional availability, idle cost, operational staffing, observability, portability, recovery, throughput and answer quality. Distinguish changed models from changed infrastructure. Avoid calling unlike queues or model endpoints interchangeable. Explain a single-cloud choice and when a second cloud would be warranted.

Only at this final Day 1 stage offer hosted exercises in ordinary-language detours. Reuse synthetic cases for LangSmith datasets, traces and evaluation. Compare native OpenAI, Anthropic and Gemini SDKs, Claude Agent SDK permissions, managed agent runtimes, hosted GitHub Actions with scoped OIDC, remote Terraform state, Colab and hosted coding or research tools. Give complete code for the requested detour and keep credentials out of source. End with an architecture decision record, a rollback runbook, remaining-resource checks and a senior interview defense. Do not activate any service merely for comparison.


### Day 1 exit review

After Subtopic 13.02.01, give one interview rehearsal using the learner's own results. Do not invent experience. For each row ask the question, give an example answer grounded in the lab, then identify what still needs evidence.

| Role | Interview challenge | Evidence to discuss |
|---|---|---|
| ML engineer | Why did the offline winner lose after deployment? | Split policy, feature parity, delayed labels, slice metrics, registry version and rollback. |
| GenAI engineer | Why did an assistant cite a deleted document? | Source revision, embedding compatibility, permission scope, cache invalidation, recall and abstention checks. |
| Agentic AI engineer | What prevents a repeated approval from performing the same action twice? | Execution policy, signed-in actor, payload binding, durable receipt, replay test, budget stop and reconciliation. |
| Distributed systems engineer | What happens when a dependency slows down during a rollout? | Queue bounds, deadlines, retry ownership, graceful drain, schema compatibility, trace and restore evidence. |
| Deployment and operations | How would you choose a provider and recover from a bad release? | Immutable release identity, observed service objectives, security boundary, cost assumptions, rollback and cleanup. |

Summarize as demonstrated, needs practice, or untested. Distinguish a local exercise, a configuration preview and a live deployment. End Day 1 here. Wait for an explicit Day 2 request.

**Production reference reading** — [ML pipeline automation](https://cloud.google.com/architecture/mlops-continuous-delivery-and-automation-pipelines-in-machine-learning), [Kubernetes deployment lifecycle](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), [agent permissions](https://genai.owasp.org/llmrisk/llm062025-excessive-agency/), [cascading failures](https://sre.google/sre-book/addressing-cascading-failures/).

## Module 14 — Day 2 local enterprise project

Begin only when the learner asks for Day 2. Build one tenant-aware knowledge assistant. Keep the application source in cram/project_local and the reproducible lesson instructions and test fixtures in the packages below. Preserve the learner's edits. Show the full contents of every file needed for the current increment, including configuration and manual tests. Keep real cloud infrastructure out of this phase.

### Topic 01 — Build and operate the assistant on one machine

#### Subtopic 01 — Local document search and answers

A knowledge assistant should answer from documents the reader is allowed to see. You already know how to validate a request, retrieve a passage and call a local model. Putting those pieces together on your computer lets you check whether a real answer points to the right evidence before you expose the service to anyone else.

Folder `cram/modules/modul_14/topic_01/subtopic_01/`

**Production exercise** — Start with a local FastAPI app, local PostgreSQL with pgvector, a local embedding model and Ollama. Give exact service startup, readiness, migrations, seed, request, test and teardown instructions. Use a trusted local test identity and two tenants with conflicting policies. Document the distinction between a test identity and real authentication. Include typed settings, model and repository interfaces, scoped retrieval, citations and abstention. Inspect Swagger and a database query. Test an allowed answer, a request without evidence and a cross-tenant attempt. Stop inference and verify the API fails predictably without contacting a remote model.

#### Subtopic 02 — Local indexing and approval workflow

A large upload should not keep a browser waiting while every page is processed. With the local search service working, you can move indexing to a worker and record what it has completed. If the worker restarts or someone approves the same action twice, the saved record helps the application avoid duplicate work.

Folder `cram/modules/modul_14/topic_01/subtopic_02/`

**Production exercise** — Add a durable indexing job with an outbox, a local worker and a unique receipt. Use one local broker and justify the choice. Apply a separate cache only where it can be invalidated safely. Add a persistent LangGraph approval before creating a simulated internal ticket. Stop the worker between a write and acknowledgment, restart it and replay the job. Inspect one resulting index entry, one ticket and the redacted audit trail. Prove denied actions have no effect.

#### Subtopic 03 — Local release, failure drill and rollback

A local release rehearsal tells you whether another machine could start the application from your instructions and whether the previous version still works after a bad change. With your assistant and worker already running, you can capture a baseline, introduce a controlled fault and verify recovery using the same requests.

Folder `cram/modules/modul_14/topic_01/subtopic_03/`

**Production exercise** — Package the API and worker as non-root containers. Run the local checks in a fresh Compose environment. Demonstrate health probes, a local metrics and tracing view, smoke tests, evaluation and a bounded local load test. Introduce a bad configuration, roll back to the prior image and repeat checks. Verify volume persistence without deleting user data. Offer local Kubernetes as an optional second deployment. Record release digest, test dataset, model and prompt versions, configuration names without secrets, request samples, p50/p95/p99, throughput, failure rate, retrieval quality and rollback outcome. Mark simulated, failed and unmeasured results explicitly.

**Local checkpoint** — Review isolation, replay, model outage, release recovery and clean restart. Summarize observed results and unresolved risks. No cloud deployment is required for this project. Stop after Subtopic 14.01.03.
