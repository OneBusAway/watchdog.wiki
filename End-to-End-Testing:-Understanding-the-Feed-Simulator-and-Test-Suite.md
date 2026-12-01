## 1. What are we trying to test?

Watchdog collects data from OneBusAway (OBA) servers and GTFS feeds, evaluates that data, and records investigation results when it detects anomalies.

Testing this behavior against real OBA servers is difficult. We need predictable data, reproducible failures, and control over when those failures appear and disappear.

The E2E test environment solves this by providing a simulated OBA server called **feedsim**.

Instead of depending on real transit data, we control the simulated agency and its responses. We can start with healthy data, introduce specific faults, and then restore the original state.

The test suite runs a real Watchdog instance against these simulated servers and verifies the results through Watchdog's API.

At a high level:

```mermaid
flowchart TD
    R["E2E test runner"]
    F["feedsim"]
    subgraph WD["Watchdog"]
        W["Collector"]
        API["Investigation API"]
    end
    DB[("PostgreSQL")]

    R -->|"Changes the scenario phase"| F
    W -->|"Fetches OBA and GTFS data"| F
    W -->|"Stores investigations"| DB
    R -->|"Checks expected results"| API
    API -->|"Reads investigations"| DB
```

The important distinction is that feedsim controls the **input**, Watchdog processes that input, and the test runner verifies the **output**.

This is not a mocked Watchdog test. The environment runs the actual Watchdog application, with a simulated upstream data source.

## 2. The three main components

The E2E environment consists of three main components.

### 2.1 feedsim: the simulated OBA server

`tools/feedsim` is a standalone HTTP server that behaves like an OBA agency.

It provides the data Watchdog normally collects, including:

- GTFS static feeds.
- GTFS Realtime vehicle positions.
- GTFS Realtime trip updates.
- OBA API responses, such as current time, metrics, and vehicles for an agency.
- A metadata endpoint used by the simulator.

It also provides a control API that lets the test runner change the state of a simulated agency.

The simulator is not a separate Watchdog instance. It only acts as the upstream data source.

### 2.2 Watchdog: the application under test

The Docker environment runs a real Watchdog instance.

It is configured with the simulated OBA servers and their feed URLs. Watchdog periodically fetches their data, processes it, and records investigation results in PostgreSQL.

The test environment uses a five-second fetch interval to make tests run faster than they would with the normal default interval.

### 2.3 The E2E runner: the test coordinator

`test/e2e` contains the Go test runner and YAML-defined test cases.

The runner coordinates the test:

1. Starts by waiting for Watchdog to become ready.
2. Resets the relevant simulator scenario.
3. Resolves the corresponding Watchdog server and agency IDs.
4. Waits for the initial collection.
5. Changes the simulator to the requested phase.
6. Checks Watchdog's API until the expected result appears or the timeout is reached.

The runner does not implement individual anomaly-detection rules. It describes the test flow and checks the behavior exposed by Watchdog's API.

## 3. Understanding scenarios and phases

This is the most important concept to understand before looking at the test cases.

A **scenario** represents one simulated agency and its environment.

A scenario contains:

- Its static transit data, such as stops, routes, and trips.
- Its baseline vehicle state.
- A set of named phases that describe changes to that baseline.

A **phase** represents the current condition of that scenario.

For example, imagine a scenario named `vehicle-anomalies`.

It represents one agency with a few vehicles and some static transit data. It can move through three phases:

```mermaid
stateDiagram-v2
    direction LR
    state "Healthy: baseline data" as Healthy
    state "Faulty: overrides applied" as Faulty
    state "Recovered: baseline data again" as Recovered

    [*] --> Healthy
    Healthy --> Faulty: Activate faulty
    Faulty --> Recovered: Activate recovered
    Recovered --> Healthy: Reset
```

The phases describe different versions of the same simulated agency. They do not create new agencies or change the identity of the scenario.

### 3.1 Why are phases defined as changes to a baseline?

Instead of repeating the complete vehicle state in every phase, feedsim uses the healthy state as the baseline.

A faulty phase only describes what changes.

For example:

- Healthy: vehicle V1 has normal coordinates.
- Faulty: vehicle V1 has invalid coordinates.
- Recovered: no override is applied, so V1 returns to its healthy coordinates.

This makes scenarios easier to maintain. A phase only needs to describe the behavior it introduces.

### 3.2 What does `nil` mean compared with zero?

Some vehicle state fields use pointers to distinguish between two different instructions:

- `nil` means leave the baseline value unchanged.
- A pointer to zero means explicitly set the value to zero.

This distinction matters because zero can be a valid value.

For example, if a phase does not specify a vehicle's current stop sequence, the simulator should retain the baseline value. But if the phase explicitly specifies zero, the simulator should return zero.

Without this distinction, the simulator could not reliably express both cases.

## 4. How does feedsim know which scenario to serve?

A single feedsim container can serve multiple simulated agencies.

The Docker Compose configuration assigns different hostnames to the same container. For example:

- `baseline.sim`
- `unmatched.sim`
- `vehicle-anomalies.sim`

These hostnames resolve to the same feedsim service, but they identify different scenarios.

When a request arrives, feedsim uses the hostname to determine which scenario the request belongs to. The scenario is selected from the first hostname label.

For example:

```mermaid
flowchart TD
    A["HTTP request arrives"] --> B["Read request hostname"]
    B --> C{"First hostname label"}
    C -->|"baseline"| D["Baseline scenario"]
    C -->|"unmatched"| E["Unmatched scenario"]
    C -->|"vehicle-anomalies"| F["Vehicle anomalies scenario"]
    D --> G["Read active phase"]
    E --> G
    F --> G
    G --> H["Generate response"]
    H --> I["Return OBA or GTFS data"]
```

The hostname selects the scenario. The active phase determines which version of that scenario's data is returned.

This distinction is important:

**Changing the hostname selects a different simulated agency. Changing the phase changes the data returned by the already-selected agency.**

For local development, feedsim also supports the `/s/{scenario}/...` URL form. This makes it possible to address a scenario directly without relying on Docker hostname routing.

## 5. How does the test runner change a scenario?

feedsim has a control API separate from the OBA and GTFS endpoints.

The runner can use:

```text
POST /_sim/scenarios/{name}/phase
```

to activate a phase, or:

```text
POST /_sim/scenarios/{name}/reset
```

to reset the scenario.

For example, activating the faulty phase of `vehicle-anomalies` changes the scenario's current state.

Conceptually, the request looks like:

```http
POST /_sim/scenarios/vehicle-anomalies/phase
Content-Type: application/json

{
  "phase": "faulty"
}
```

This does not change Watchdog's configuration, its server identity, or its agency ID.

It changes the state feedsim will use when responding to subsequent requests for that scenario.

There are therefore two different types of HTTP requests in this environment:

| Request type | Purpose |
|---|---|
| Control API | Changes or resets simulator state |
| OBA / GTFS endpoints | Serves the data Watchdog collects |

Think of the control API as the test's remote control. It changes what the simulator will serve, but it does not directly tell Watchdog to collect anything.

### 5.1 Control plane versus data plane

```mermaid
flowchart TD
    R["E2E test runner"] -->|"Control request: activate phase"| C
    C["feedsim control API"] -->|"Updates"| S[("feedsim scenario state")]
    S -->|"Active phase"| D["feedsim OBA / GTFS endpoints"]
    D -->|"Response to Watchdog's GET"| W["Watchdog collector"]
    W --> P["Process data and update investigations"]
```

The runner controls feedsim. Watchdog independently fetches the data.

This is why changing a phase does not immediately create an investigation. Watchdog must make another collection request and process the response.

## 6. How does Watchdog actually receive the simulated data?

Watchdog uses a **pull-based collection model**.

It does not receive data pushed to it by feedsim. Instead, Watchdog periodically sends HTTP requests to the configured OBA and GTFS URLs.

The sequence looks like this:

```mermaid
sequenceDiagram
    participant Runner as E2E Runner
    participant Sim as feedsim
    participant WD as Watchdog
    participant DB as PostgreSQL

    Runner->>Sim: Activate healthy phase
    Note over Sim: Scenario now serves healthy data

    WD->>Sim: Fetch OBA / GTFS data
    Sim-->>WD: Healthy data
    WD->>DB: Process and persist results

    Runner->>Sim: Activate faulty phase
    Note over Sim: Scenario now serves faulty data

    Note over WD: Wait for next collection cycle
    WD->>Sim: Fetch OBA / GTFS data
    Sim-->>WD: Faulty data
    WD->>WD: Evaluate data
    WD->>DB: Record investigation and evidence
```

The important detail is the timing between phase activation and the next collection cycle.

For example, if the fetch interval is five seconds:

- At 10:00:00, Watchdog fetches healthy data.
- At 10:00:02, the runner activates the faulty phase.
- At approximately 10:00:05, Watchdog makes its next collection request.
- It receives the faulty data and processes it.

The exact time depends on where the phase change falls relative to the collection schedule and how long the request and processing take.

### 6.1 What does the five-second fetch interval mean?

The fetch interval controls how frequently Watchdog attempts to collect data.

The E2E environment uses:

```text
--fetch-interval 5
```

The normal default is 30 seconds.

A shorter interval reduces the time tests spend waiting for Watchdog's next collection cycle.

It does not mean:

- Watchdog checks the simulator exactly every five seconds under all circumstances.
- Every request succeeds.
- Every response is processed successfully.
- An investigation is guaranteed to appear within five seconds.

It only makes the collection cycle more frequent.

## 7. How does the test runner know what to verify?

The test runner and Watchdog operate independently.

The runner changes the simulator's state, while Watchdog collects and processes data on its own schedule.

The runner then checks the public Watchdog API to verify the expected behavior.

This means the runner does not directly inspect Watchdog's internal processing or database state for every assertion. It verifies the behavior exposed through the API.

The general flow is:

```mermaid
flowchart TD
    A["Wait until Watchdog is ready<br/>(once per run)"] --> B["Reset the scenario"]
    B --> C["Resolve server and agency IDs<br/>(retries until the first collection is recorded)"]
    C --> D["Start step: activate its phase, if it sets one"]
    D --> E["Request the API and evaluate the response"]
    E --> F{"Expected result?"}
    F -->|"No"| G{"Timeout reached?"}
    G -->|"No"| H["Wait 1 second"]
    H --> E
    F -->|"Yes"| I["Keep the last response<br/>and save values if needed"]
    G -->|"Yes"| J["Keep the last response<br/>and record the failure"]
    I --> K{"More checks in this step?"}
    J --> K
    K -->|"Yes"| E
    K -->|"No"| L{"More steps?"}
    L -->|"Yes"| D
    L -->|"No"| M["Report the case result"]
```

### 7.1 Why does the runner wait for readiness first?

The runner first calls `waitReady` and waits for Watchdog's health check.

This confirms that Watchdog has started and is ready to accept requests.

However, **readiness does not mean that Watchdog has already collected data from every configured agency**.

That is why the runner performs additional steps after readiness.

### 7.2 Why does it resolve server and agency IDs?

The test cases refer to a scenario by name and use its configured base URL to identify the corresponding Watchdog server and agency.

The runner needs the actual IDs returned by Watchdog before it can make API requests for that agency.

The scenario name is a simulator concept. The server and agency IDs are Watchdog concepts.

They are related through the configured base URL and agency configuration, but they are not interchangeable.

### 7.3 Why wait for the first collection?

Starting Watchdog does not guarantee that its first collection has completed.

The runner waits for the initial collection before activating the next phase. This gives the test a known starting point.

Without this step, the runner could activate the faulty phase before Watchdog has collected the healthy baseline.

The resulting test would then have an unclear starting state.

## 8. How are test cases defined?

The E2E runner is a generic Go execution engine. The individual test cases are defined in YAML.

This separation allows the suite to describe different scenarios and expected results without implementing a new Go test function for every case.

A test case can describe:

- Which scenario to use.
- Which phase to activate.
- Which Watchdog API endpoint to check.
- What response or value is expected.
- How long to retry a check.
- Which values should be saved for later checks.

The runner reads the YAML and executes the defined steps.

### 8.1 What belongs in YAML and what requires Go changes?

This is an important distinction when extending the suite.

| Change | Usually requires |
|---|---|
| Change an expected value | YAML |
| Add a case using existing checks | YAML |
| Add another phase to a scenario | Scenario YAML |
| Add a new supported API check | Go runner |
| Add a new assertion operator | Go runner |
| Change global retry behavior | Go runner |
| Change how feedsim serves an endpoint | feedsim Go code |
| Change Watchdog's anomaly-detection behavior | Watchdog application code |

In other words, YAML describes **what to test**, while the Go runner defines **how to execute and verify it**.

### 8.2 Why does the runner save values?

Some tests need to use a value returned by an earlier API request in a later request.

For example, a test might first retrieve an investigation and then use its ID or URL in a subsequent check.

The runner can save values from earlier responses and reference them later.

This avoids hardcoding values that are generated dynamically by Watchdog.

## 9. How does feedsim generate its responses?

feedsim is more than a collection of static HTTP response fixtures.

It maintains scenario state and generates responses based on the selected scenario and its active phase.

Conceptually, its responsibilities can be understood as four parts:

```mermaid
flowchart TD
    A["Scenario definitions"] --> B["Load and validate"]
    B --> C["Scenario state"]
    D["Control API"] -->|"Change phase / reset"| C
    E["Incoming HTTP request"] --> F["Select scenario"]
    F --> G["Read active phase"]
    C --> G
    G --> H["Build endpoint response"]
    H --> I["Return HTTP response"]
```

### 9.1 Scenario definitions

Scenario definitions describe the static agency data, baseline state, and available phases.

Startup validation checks the scenario definitions and rejects invalid configuration, including unknown YAML fields and invalid references.

This helps catch mistakes before the tests begin.

### 9.2 Scenario state

The simulator keeps track of the current phase for each scenario.

When the runner activates a new phase, the simulator updates that state.

Subsequent requests use the updated state.

### 9.3 HTTP endpoints

feedsim serves the endpoints that Watchdog needs to collect data.

These include:

- GTFS static feed downloads.
- GTFS Realtime vehicle positions.
- GTFS Realtime trip updates.
- OBA current-time and metrics endpoints.
- OBA vehicles-for-agency endpoint.
- The v2 metadata endpoint, which currently returns 404.

The response is generated using the selected scenario and its active phase.

### 9.4 Time-dependent data

Some transit data includes timestamps.

feedsim uses timestamps relative to the current time so that test fixtures do not become stale simply because they were created on a different day.

The static GTFS ZIP is deterministic on the same day, which helps keep test data reproducible.

## 10. How are scenarios isolated when they share one container?

Each scenario has its own name and state, even though multiple scenarios are served by the same feedsim process.

Docker aliases provide the hostname used to select a scenario.

For example:

```mermaid
flowchart LR
    subgraph NET["Docker network aliases"]
        A1["baseline.sim"]
        A2["unmatched.sim"]
        A3["vehicle-anomalies.sim"]
    end
    subgraph SIM["One feedsim container"]
        S1[("baseline state")]
        S2[("unmatched state")]
        S3[("vehicle-anomalies state")]
    end

    A1 --> S1
    A2 --> S2
    A3 --> S3
```

The aliases do not represent separate containers. They are different names that resolve to the same service.

This makes it possible to run multiple simulated agencies without starting a separate simulator process for each one.

The current test setup uses the same agency ID, `sim`, for the simulated agencies. Their base URLs distinguish the different server configurations.

Watchdog's identity model uses the combination of the OBA base URL and agency ID, so the shared agency ID does not make these separate simulated servers the same agency.

## 11. How do the test cases run in parallel?

The runner groups test cases by scenario.

- Different scenarios can run in parallel.
- Cases that share the same scenario run sequentially.

Why?

Because changing a scenario's active phase affects every request to that scenario.

If two tests sharing one scenario ran at the same time, one could change the phase while the other was still checking its expected behavior.

That would make the test results unpredictable.

The execution model avoids this by keeping tests that share a scenario sequential while allowing independent scenarios to run concurrently.

```mermaid
flowchart TD
    A["All test cases"] --> B["Group by scenario"]
    B -->|"in parallel"| S1["Scenario: baseline"]
    B -->|"in parallel"| S2["Scenario: unmatched"]
    B -->|"in parallel"| S3["Scenario: vehicle-anomalies"]
    S1 --> C1["api-basics"]
    S2 --> C2["unmatched-stops"]
    C2 -->|"then"| C3["unmatched-trips (pending)"]
    S3 --> C4["vehicle-anomalies"]
```

## 12. Understanding the vehicle-anomalies example

The `vehicle-anomalies` scenario is a useful example because it demonstrates how the different pieces work together.

The scenario starts with healthy vehicle data and introduces three different anomalies in its faulty phase.

| Vehicle | Fault | Expected detection |
|---|---|---|
| V1 | Coordinates are `0,0` | `invalid_coordinate` |
| V2 | Position timestamp is ten minutes old | Stale vehicle |
| V3 | `STOPPED_AT` position is outside the stop bounding box | Stop-location anomaly |

The test activates the faulty phase and checks that Watchdog creates three open investigations.

It also checks the associated evidence and recovery behavior.

The intended lifecycle is:

```mermaid
sequenceDiagram
    participant Runner as E2E runner
    participant Sim as feedsim
    participant WD as Watchdog collector
    participant DB as PostgreSQL
    participant API as Investigation API

    Runner->>Sim: Reset scenario
    Note over Sim: Healthy baseline
    WD->>Sim: Fetch data
    Sim-->>WD: Healthy vehicles

    Runner->>Sim: Activate faulty phase
    WD->>Sim: Next collection
    Sim-->>WD: Three anomalous vehicles
    WD->>WD: Evaluate anomalies
    WD->>DB: Open investigations with evidence

    Runner->>API: Check open investigations
    API->>DB: Query
    DB-->>API: Three open investigations
    API-->>Runner: Three open investigations

    Runner->>Sim: Activate recovered phase
    WD->>Sim: Next collection
    Sim-->>WD: Healthy vehicles
    WD->>WD: Evaluate recovery
    WD->>DB: Close investigations

    Runner->>API: Check investigation recovery
    API->>DB: Query
    DB-->>API: Closed investigations and evidence
    API-->>Runner: Closed investigations and evidence
```

This example demonstrates the complete path from changing simulator input to observing the resulting investigation behavior.

## 13. Fault injection

feedsim can also simulate failures at the HTTP endpoint level.

This is useful when testing how Watchdog behaves when an upstream server or feed is unavailable or returns unexpected responses.

Supported fault types include:

- Returning a specific HTTP status.
- Returning an empty response body.
- Returning a truncated response body.
- Returning an invalid or garbage response body.
- Delaying a response.
- Shifting the header timestamp.

These faults let scenarios represent more than just incorrect transit data. They can also represent failures in the upstream services Watchdog depends on.

## 14. Running the E2E environment

The E2E Docker Compose setup runs:

- Watchdog.
- PostgreSQL.
- feedsim.

PostgreSQL uses a temporary filesystem (`tmpfs`) because the database only needs to persist for the lifetime of the test environment.

Watchdog runs in server mode with one configured entry per scenario.

The fetch interval is overridden to five seconds to reduce test execution time.

The environment also binds its ports to localhost.

The health check uses an explicit override because the previous `wget --spider` check sent a HEAD request, which resulted in a 405 response (#469).

Common commands:

```bash
make e2e-up
make e2e
make e2e-logs
make e2e-down
```

The feedsim web UI is available at:

```text
http://127.0.0.1:8090/
```

From the UI, you can inspect scenarios and switch between their phases.

The Watchdog API is exposed on:

```text
http://127.0.0.1:4100/
```

This is useful when manually observing how the API changes as the simulator moves from healthy to faulty and recovered states.

## 15. Current test coverage

The current E2E suite includes:

- `api-basics`
- `vehicle-anomalies`
- `unmatched-stops`
- `unmatched-trips` (pending)

The suite covers 35 of the 41 Investigation API endpoints.

The remaining six unmatched-trip endpoints are tracked in [#468](https://github.com/OneBusAway/watchdog/issues/468) and are blocked by [#157](https://github.com/OneBusAway/watchdog/issues/157).

There are also some current limitations in behavioral coverage and test reliability. These are tracked separately so that the documentation can explain the current architecture without mixing it with the work needed to improve it.

## 16. A useful mental model

If you remember only one thing about this setup, remember the responsibilities of each component:

```mermaid
flowchart TD
    Y["Test case YAML"] -->|"Describes the test"| R["E2E runner"]
    R -->|"Changes scenario state"| F["feedsim"]
    F -->|"Serves data when requested"| W["Watchdog collector"]
    W -->|"Processes and stores results"| DB[("PostgreSQL")]
    R -->|"Checks expected behavior"| API["Investigation API"]
    API -->|"Reads results"| DB
```

- **YAML** describes the test.
- **The runner** coordinates the test and verifies the result.
- **feedsim** provides controlled upstream data.
- **Watchdog** independently collects and processes that data.
- **PostgreSQL** stores the resulting investigation state.
- **The API** exposes the behavior that the test verifies.

The simulator does not tell Watchdog that a phase changed. It simply starts serving different data. Watchdog discovers that data through its normal collection process.

That is what makes this an end-to-end test: it exercises the path from an upstream data change, through Watchdog's collection and processing, to the externally visible result.

## 17. Further reading

- [Watchdog E2E reliability and behavioral coverage improvements](https://github.com/OneBusAway/watchdog/issues/467)
- [Unmatched-trip Investigation API endpoints](https://github.com/OneBusAway/watchdog/issues/468)
- [Watchdog health check issue](https://github.com/OneBusAway/watchdog/issues/469)
