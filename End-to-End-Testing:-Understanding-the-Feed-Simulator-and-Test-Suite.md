This page explains how Watchdog's end-to-end (E2E) test suite works, why it exists, how its components interact, and how to extend it with new test cases.

The suite was introduced in [PR #471](https://github.com/OneBusAway/watchdog/pull/471), following the original proposal in [#467](https://github.com/OneBusAway/watchdog/issues/467).

## 1. Why do we need end-to-end testing?

Watchdog monitors OneBusAway servers and their transit data. When it detects an anomaly, it records an incident (called an *episode*), stores the supporting evidence, and eventually records how that incident was resolved.

The investigation API exposes this information to clients.

Before the E2E suite, we could test individual components, but we couldn't reliably test the complete path from receiving faulty transit data to exposing a resolved incident through the API.

Testing against real agencies has several problems:

- We cannot control when an agency experiences an anomaly.
- Reproducing the same incident is difficult.
- Testing recovery requires waiting for the underlying problem to disappear.
- Real agency credentials and access cannot be shared with every contributor.

The solution is to simulate an agency that we can deliberately break and recover whenever we want.

This gives us a repeatable environment in which we can test the actual Watchdog application, its database interactions, and its public investigation API.

## 2. How the architecture works

The suite has three main components, each with a separate responsibility.

### feedsim (`tools/feedsim`)

A standalone Go server that behaves like a OneBusAway agency.

It serves static GTFS data, realtime vehicle positions, trip updates, and the OBA API responses Watchdog consumes.

It also lets us control the simulated agency's state and inject faults into its data or HTTP responses.

feedsim does not depend on Watchdog's implementation. It simulates the upstream system rather than reproducing Watchdog's internal behavior.

### Test stack (`test/e2e/docker-compose.yml`)

Docker Compose runs three services together:

- feedsim, providing the simulated agencies.
- Watchdog, running the actual application.
- PostgreSQL, storing investigation history.

Watchdog runs in server mode with one configuration entry per simulated scenario. Its fetch interval is reduced to five seconds so that tests don't have to wait long for anomalies to appear.

PostgreSQL uses temporary in-memory storage because the test database does not need to survive the run.

### Test runner (`test/e2e`)

A Go test runner, enabled with the `e2e` build tag, coordinates the scenarios and verifies Watchdog's API responses.

The runner reads YAML test cases, changes simulator phases, sends HTTP requests to the Investigation API, evaluates assertions, and retries checks until they pass or time out.

The runner does not create episodes or access Watchdog's database directly. It controls the simulated input and observes the resulting behavior through the public API.

### How they work together

```mermaid
flowchart TD
    R["E2E test runner"]
    F["feedsim<br/>simulated agencies"]
    subgraph WD["Watchdog"]
        W["Collector<br/>fetches and evaluates data"]
        API["Investigation API"]
    end
    DB[("PostgreSQL")]

    R -->|"1. Change scenario phase"| F
    F -->|"2. GTFS and realtime data"| W
    W -->|"3. Store episodes and evidence"| DB
    R -->|"4. HTTP requests"| API
    DB -->|"5. Investigation records"| API
    API -->|"6. JSON to check"| R
```

The important distinction is that the runner never tells Watchdog to open or close an episode.

It changes what the simulated agency returns. Watchdog must independently detect the problem, persist the investigation, and expose the expected result.

This makes Watchdog a black box from the test runner's perspective.

## 3. Understanding feedsim

### Scenarios and phases

A **scenario** represents a simulated agency and its configuration.

A **phase** represents a particular state of that agency.

For example, a scenario might have these phases:

```text
healthy -> faulty -> recovered
```

The healthy phase represents the baseline data. The faulty phase introduces selected changes, and the recovered phase restores the baseline.

A scenario file describes the agency's static data and its available phases.

For example:

```yaml
- name: faulty
  vehicles:
    V1:
      lat: 0
      lon: 0
    V2:
      timestamp_offset: -10m

- name: recovered
```

Phases only describe what differs from the healthy baseline. They don't need to repeat the entire agency configuration.

This makes it easier to define multiple faults without duplicating the static data.

### Why does VehicleState use pointers?

Vehicle overrides use pointers to distinguish between an absent override and an explicit zero value.

For example:

- `nil` means leave the original value unchanged.
- A pointer to `0` means explicitly set the value to zero.
- A pointer to another number means use that number.

Without pointers, a zero-value latitude could be confused with a field that was never overridden.

### What does feedsim serve?

feedsim provides two main types of transit data:

**Static GTFS data**

Describes the transit network:

- Stops
- Routes
- Trips

**Realtime data**

Describes current activity:

- Vehicle positions
- Trip updates

It also implements the OBA API calls Watchdog needs, including current time, metrics, vehicles for an agency, and v2 metadata (always a `404`, like a backend without static-hash metadata).

Timestamps are generated relative to the current time so that healthy data does not become stale simply because a test has been running for a while.

The generated static GTFS ZIP is deterministic for the same scenario on the same day. This avoids unnecessary content-hash changes when the underlying static data has not changed.

### Multiple scenarios, one simulator

Docker network aliases allow different scenario hostnames to point to the same feedsim container.

For example:

```text
baseline.sim
unmatched.sim
vehicle-anomalies.sim
```

feedsim reads the requested hostname and selects the corresponding scenario.

This lets us run several simulated agencies without starting a separate simulator container for each one.

### Controlling scenarios and injecting faults

Phases can be changed through the simulator's control API or its web interface.

The simulator also supports HTTP-level fault injection, including:

- Error status codes.
- Empty, truncated, or invalid response bodies.
- Delayed responses.
- Incorrect GTFS-Realtime header timestamps.

This allows us to simulate both bad transit data and upstream server failures.

## 4. Understanding the test runner

The runner is a generic engine. The YAML files define the actual test cases.

Its responsibilities are:

1. Wait for Watchdog to become ready.
2. Group cases by scenario.
3. Reset the scenario to its healthy state.
4. Resolve the scenario's server and agency IDs.
5. Switch phases as required by each test.
6. Send HTTP requests and evaluate responses.
7. Retry checks until they pass or time out.
8. Save values from responses for use in subsequent checks.

### Execution flow

```mermaid
flowchart TD
    A["Start E2E suite"] --> B["Wait for Watchdog readiness"]
    B --> C["Group cases by scenario"]
    C --> D["Reset scenario to its first phase"]
    D --> E["Resolve server and agency IDs<br/>(retries until the first collection is recorded)"]
    E --> G["Start step: switch phase if the step sets one"]
    G --> I["Send request and evaluate assertions"]
    I --> J{"Assertions pass?"}
    J -->|"Yes"| N["Save response values"]
    J -->|"No"| K{"Timeout reached?"}
    K -->|"No"| L["Wait 1 second"]
    L --> I
    K -->|"Yes"| M["Record failure"]
    N --> O{"More checks in this step?"}
    M --> O
    O -->|"Yes"| I
    O -->|"No"| P{"More steps?"}
    P -->|"Yes"| G
    P -->|"No"| Q["Report case result"]
    Q --> T{"More cases on this scenario?"}
    T -->|"Yes"| D
    T -->|"No"| U["Finish scenario"]
```

A failed check does not stop the case. The runner records the failure, continues with the remaining checks, and reports every failure at the end of the case.

### Readiness is not the same as initial collection

The runner first checks Watchdog's healthcheck.

This only establishes that Watchdog is running and its servers are configured. It does not guarantee that the first data collection has completed.

That is why the runner subsequently resolves the database identifiers and waits for the initial collection before executing the case.

### Why cases sharing a scenario run sequentially

Cases that use different scenarios can run in parallel because their simulator states are independent.

Cases sharing a scenario must run sequentially because they modify the same phase.

Running them concurrently could cause one case to change the simulator state while another case is still checking its results.

### Why poll instead of using fixed sleeps?

Watchdog collects data periodically, so changing a simulator phase does not mean the resulting episode will appear immediately.

Instead of sleeping for an arbitrary duration, the runner repeatedly checks the API until the expected response appears or the timeout is reached.

This avoids unnecessary waiting and makes the tests more resilient to different execution speeds.

The last response is saved under `test/e2e/out/` to help investigate failures.

### Saved values

A response can contain identifiers or links that subsequent checks need.

The runner can save these values and substitute them into later requests.

For example, it can retrieve an episode, save its link, and follow that link to inspect the episode's evidence.

This allows the tests to exercise the API as a real client would.

### Why YAML?

The runner implements the execution and assertion logic once. YAML describes the scenarios and expected results.

This allows contributors to add many test cases without writing new Go test code.

The trade-off is that the project maintains a small assertion language, including variable substitution and type handling.

The E2E build tag keeps this Docker-dependent suite out of ordinary `go test ./...` execution.

## 5. Example: testing vehicle anomalies

The `vehicle-anomalies` case demonstrates the complete lifecycle.

It introduces three independent problems:

| Vehicle | Injected fault | Expected anomaly |
|---|---|---|
| V1 | Coordinates `(0, 0)` | `invalid_coordinate` |
| V2 | Timestamp 10 minutes old | `stale_source_timestamp` |
| V3 | Position outside the stops' bounding box | `stopped_out_of_bounds` |

### How the test works

**Step 1: Healthy**

The runner resets the scenario and checks the initial investigation state.

**Step 2: Fault injection**

The runner activates the faulty phase.

Watchdog's next collection receives the three faulty vehicle positions and evaluates them against its anomaly rules.

**Step 3: Episode verification**

The runner queries the Investigation API and verifies that exactly three episodes have opened.

It also follows the related records to check their evidence, responses, rule versions, vehicle information, and bounding-box information.

The exact count is important because it also checks that unrelated rules don't incorrectly trigger.

For example, V1's invalid coordinates should not also produce an out-of-bounds anomaly.

**Step 4: Recovery**

The runner activates the recovered phase, restoring healthy vehicle data.

Watchdog detects that the problems have disappeared and closes the episodes.

The runner checks that the episodes have the expected resolution reasons:

| Vehicle | Resolution reason |
|---|---|
| V1 | `coordinates_valid_again` |
| V2 | `fresh_source_timestamp` |
| V3 | `inside_bounding_box` |

The test therefore verifies more than anomaly detection. It verifies that Watchdog records the complete incident lifecycle, including the evidence explaining why each incident was resolved.

### Lifecycle

```mermaid
sequenceDiagram
    participant R as E2E runner
    participant F as feedsim
    participant W as Watchdog
    participant DB as PostgreSQL
    participant API as Investigation API

    R->>F: Activate faulty phase
    W->>F: Fetch realtime data
    F-->>W: Three faulty vehicles
    W->>W: Evaluate anomaly rules
    W->>DB: Store episodes and evidence

    R->>API: Request open episodes
    API->>DB: Query investigation records
    DB-->>API: Three episodes
    API-->>R: JSON response
    R->>R: Verify episodes and evidence

    R->>F: Activate recovered phase
    W->>F: Fetch realtime data
    F-->>W: Healthy vehicles
    W->>W: Evaluate recovery conditions
    W->>DB: Close episodes and store resolutions

    R->>API: Request closed episodes
    API->>DB: Query investigation records
    DB-->>API: Three closed episodes
    API-->>R: JSON response
    R->>R: Verify resolution reasons
    R->>API: Request open episodes
    API->>DB: Query investigation records
    DB-->>API: No open episodes
    API-->>R: JSON response
    R->>R: Verify nothing is left open
```

## 6. Other test cases

The suite includes several cases, each covering a different aspect of the Investigation API.

### api-basics

Checks general API behavior, including servers, agencies, static versions, sources, anomaly types, rule versions, cluster schemes, episode counts, and error responses.

### vehicle-anomalies

Checks vehicle anomaly detection, investigation evidence, and episode recovery.

### unmatched-stops

Checks how Watchdog records stops that OBA reports as unmatched, using one stop that exists in the static GTFS bundle and one that does not.

It verifies `static_stop_found` in the static context and checks that the episodes close when the unmatched reports disappear.

### unmatched-trips

The simulator and YAML case are prepared, but the case is marked pending because Watchdog does not yet retain unmatched-trip observations for historical investigation.

This work is tracked separately in [#468](https://github.com/OneBusAway/watchdog/issues/468), which depends on [#157](https://github.com/OneBusAway/watchdog/issues/157).

A pending case is intentionally different from a normal skipped test: it still runs, and an unexpected pass causes the suite to fail so that the pending marker cannot be forgotten.

## 7. Current limitations and next steps

The suite provides a foundation for testing the complete investigation lifecycle, but there are still areas to improve.

Some checks need stronger behavioral assertions. For example, the initial healthy-state check should establish that no episodes appear across multiple collection cycles, and the cluster test should verify the actual returned clusters rather than only the HTTP status.

The simulator also has a `feed-outage` scenario that does not yet have an E2E case.

There are additional reliability improvements to make, including bounded HTTP request timeouts and correcting the V3 vehicle fixture so its `STOPPED_AT` data references a valid stop sequence.

Finally, the suite should eventually run in a dedicated Docker-capable CI workflow so that changes to Watchdog are continuously checked against the complete investigation lifecycle.

These improvements are tracked in [#496](https://github.com/OneBusAway/watchdog/issues/496).

One separate limitation is trip-update consumption: feedsim serves trip updates, but Watchdog currently does not fetch the configured trip-update endpoint. This is a gap in the application behavior, not something that can be solved by adding assertions alone.

For the remaining unmatched-trip API endpoints, see [#468](https://github.com/OneBusAway/watchdog/issues/468). For the Docker healthcheck behavior, see [#469](https://github.com/OneBusAway/watchdog/issues/469).

## 8. Running the suite

The E2E suite requires Docker and Go.

Build and start the stack, then run every case:

```bash
make e2e
```

The stack stays up afterwards so you can inspect it. To start it without running the tests:

```bash
make e2e-up
```

Inspect the stack logs:

```bash
make e2e-logs
```

Stop the stack and remove its temporary database:

```bash
make e2e-down
```

The simulator web interface is available at:

```text
http://127.0.0.1:8090/
```

The suite's README contains the detailed instructions for writing cases and understanding the assertion format:

[`test/e2e/README.md`](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/README.md)

The simulator also has its own README:

[`tools/feedsim/README.md`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/README.md)

## 9. Where to contribute

When adding a new E2E case, prefer extending the existing scenario definitions and YAML assertions rather than introducing custom Go logic.

A good test should:

1. Start from a known healthy state.
2. Introduce a controlled problem.
3. Verify that Watchdog detects and persists it.
4. Inspect the relevant investigation data through the public API.
5. Restore healthy data.
6. Verify that the episode closes with the correct resolution reason.

The goal is not simply to increase the number of API requests in the suite. It is to verify that the information exposed by the Investigation API accurately represents what Watchdog observed and how it handled it.

See [#467](https://github.com/OneBusAway/watchdog/issues/467) for the original E2E suite proposal and [#496](https://github.com/OneBusAway/watchdog/issues/496) and [#468](https://github.com/OneBusAway/watchdog/issues/468) for the remaining work.
