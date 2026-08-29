# High-level design

`aqualinkd-validator` is a process-level validation harness. It starts an
AqualinkD system under test (SUT), observes its logs and resource use, drives
its northbound APIs, and verifies behavior against either a physical panel or
a controlled southbound test environment.

## Implementation status

- Physical-panel PDA suites, the AquaPDA WebSocket client, safe equipment
  restoration, performance comparison, and YAML testcase execution are in use.
- Jandy Power Center automation can select the model and COM port, establish a
  serial-verified power cycle, and run the PDA suites under Wine.
- Panel-free mode creates an isolated PTY and configuration, captures both
  serial directions in JSONL and PCAPNG, and supports scripted frames plus a
  minimal stateful AllButton driver. Capture replay and broader stateful panel
  models remain planned.

## System context

<!-- markdownlint-disable MD013 -->

```mermaid
flowchart TB
  Author[Contributor]
  Definitions["Strict versioned YAML<br/>testcases and suites"]
  CLI["Validator CLI<br/>permissions and suite selection"]
  Runner["Scenario runner<br/>steps, deadlines, assertions"]
  Safety["State model and restoration<br/>original snapshot and safe ordering"]
  Supervisor["Process supervisor<br/>lifecycle, stdout, stderr, metrics"]
  Monitor["Output monitor<br/>ordered timestamped log events"]
  API["HTTP client<br/>actions and state polling"]
  AquaPDA["AquaPDA client<br/>northbound interface-emulation protocol"]
  SUT["AqualinkD SUT<br/>foreground child process"]
  Serial["Serial transport<br/>physical TTY or isolated PTY"]
  Physical[Physical AquaLink panel]
  Vendor["Jandy Power Center emulator<br/>Alwin32 Pwrcntr.exe"]
  PanelEmulator["RS485 panel emulator<br/>scripted or stateful driver<br/>capture replay planned"]
  Artifacts["Run artifacts<br/>logs, timeline, metrics, reports, captures"]

  Author --> Definitions --> CLI --> Runner
  CLI --> Supervisor --> SUT
  SUT -->|stdout and stderr| Supervisor --> Monitor --> Runner
  Runner --> API -->|HTTP| SUT
  Runner --> AquaPDA -->|WebSocket| SUT
  Runner <--> Safety
  SUT <--> Serial
  Serial <--> Physical
  Serial <--> Vendor
  Serial <--> PanelEmulator
  CLI --> Artifacts
  Supervisor --> Artifacts
  Runner --> Artifacts
  Safety --> Artifacts
```

<!-- markdownlint-enable MD013 -->

Only one southbound environment is connected for a run. The AquaPDA client is
not a power-panel replacement: it exercises AqualinkD's northbound PDA
interface while AqualinkD still communicates with one of the southbound panel
environments.

## Runtime sequence

```mermaid
sequenceDiagram
  participant V as Validator
  participant A as AqualinkD SUT
  participant P as Panel environment
  participant H as HTTP API

  V->>A: Start aqualinkd -d -c config -vv
  A->>P: Join RS485 conversation
  P-->>A: Probe and panel messages
  A-->>V: Initialization logs
  V->>H: Read status and devices
  H-->>V: Stable original snapshot
  V->>H: Request equipment action
  H-->>V: Request accepted
  A-->>V: Programmer queued and active logs
  A->>P: PDA key commands
  P-->>A: Menu and equipment-state messages
  A-->>V: Programmer completion log
  V->>H: Poll until state converges
  H-->>V: Final API state
  V->>H: Restore original state
  V->>A: Graceful termination
```

An HTTP acknowledgement is not considered physical completion. A test
separately measures request acknowledgement, programmer activation, programmer
execution, and API state convergence.

## Component boundaries

<!-- markdownlint-disable MD013 -->

| Component | Owns | Does not own |
| --- | --- | --- |
| CLI and suite catalog | User authorization, suite composition, configuration overrides | Protocol behavior |
| Process supervisor | Child lifecycle, stdout/stderr capture, output ordering, resource sampling | Test assertions |
| Scenario runner | Case ordering, deadlines, pass/fail, cleanup policy | Raw subprocess plumbing |
| Actions and state model | HTTP operations, stable state, heater enabled/active semantics | Suite selection |
| Status/menu parsers | Converting AqualinkD log messages into typed observations | Equipment control |
| RS485 panel emulator | PTY traffic, scripted frames, stateful panel responses | AqualinkD northbound UI behavior and future capture replay |
| Artifact writer | Provenance, logs, timelines, measurements, results | Deciding whether behavior is correct |

<!-- markdownlint-enable MD013 -->

The PDA runtime follows these boundaries:

<!-- markdownlint-disable MD013 -->

```mermaid
flowchart TB
  Scenario["PdaScenarioRuntime<br/>composition and dispatch"]
  Session["PdaRunSession<br/>API, initialization, snapshot,<br/>control, restoration, report"]
  Exercises["PdaLiveExercises<br/>status, spa, devices, sleep"]
  Services["Focused PDA services<br/>startup, status, sleep,<br/>programmer, restoration"]
  Engine["Engine services<br/>actions, stability, lifecycle"]
  Adapters["Typed adapters<br/>HTTP, logs, process, serial"]

  Scenario --> Session
  Scenario --> Exercises
  Exercises --> Session
  Session --> Services
  Exercises --> Services
  Services --> Engine --> Adapters
```

<!-- markdownlint-enable MD013 -->

`PdaScenarioRuntime` contains only target dispatch, YAML keyword binding, and
composition. Mutable run state belongs to `PdaRunSession`; live physical-panel
behavior belongs to `PdaLiveExercises`; protocol and engine details remain in
focused, independently tested services.

## Test definition model

Python remains the harness implementation language because serial transports,
concurrent process I/O, monotonic deadlines, and safe restoration need typed
code and focused unit tests. Contributor-facing testcases should not require
knowledge of those internals.

The implemented model has two levels:

```mermaid
flowchart LR
  YAML["Declarative YAML testcase<br/>intent and parameters"]
  Keywords["Versioned typed keywords<br/>wait, act, assert, restore"]
  Python["Python implementation<br/>transport, timing, safety"]
  SUT[AqualinkD SUT]

  YAML -->|validated before startup| Keywords --> Python --> SUT
```

Ordinary tests can compose a deliberately small keyword vocabulary in YAML.
New protocol capabilities or cleanup rules require Python. YAML must not allow
arbitrary shell commands, Python expressions, unbounded loops, or bypassing
the panel-access authorization. See the repository's `CONTRIBUTING.md` for an
example and contributor workflow.

## Terminology

The term *simulator* is not used alone because three different components can
otherwise be confused:

<!-- markdownlint-disable MD013 -->

| Preferred term | Side of AqualinkD | Description |
| --- | --- | --- |
| Jandy Power Center emulator | Southbound | Vendor Alwin32 `Pwrcntr.exe`; acts as the RS485 master panel |
| AqualinkD interface emulator | Northbound | AquaPDA, AllButton, or OneTouch browser/WebSocket interface |
| RS485 panel emulator | Southbound | Validator-owned Python component; scripted frames and a minimal AllButton driver are implemented, while capture replay and broader models are planned |

<!-- markdownlint-enable MD013 -->

The pre-refactor ambiguous `simulator` identifiers were removed; backward
compatibility was intentionally not retained.

## Related harness designs

The implemented separation follows useful patterns from established projects
without adopting their complete frameworks:

- [Zephyr Twister](https://docs.zephyrproject.org/latest/develop/twister/index.html)
  separates YAML test scenarios and hardware/platform metadata from harness
  implementations, and supports console, pytest, Robot, and other harnesses.
- [Robot Framework](https://robotframework.org/robotframework/latest/RobotFrameworkUserGuide)
  demonstrates keyword-driven, non-Python testcase authoring with setup and
  teardown, but adopting its runner would duplicate the validator's process,
  artifact, and safety lifecycle.
- [labgrid](https://labgrid.readthedocs.io/en/v25.0/getting_started.html)
  separates YAML-described environments from Python strategies and drivers,
  a useful future pattern if the validator manages multiple remote devices.
- [Pexpect](https://pexpect.readthedocs.io/en/stable/)
  is designed around controlling interactive terminal applications through a
  pseudo-terminal. AqualinkD has no interactive prompt, and the validator must
  preserve separate stdout/stderr streams while also coordinating HTTP and
  serial state, so Pexpect would not simplify the core runner.

The recommended direction is therefore a small validator-specific declarative
layer over typed Python primitives, not a rewrite around Pexpect or a general
acceptance-test framework.
