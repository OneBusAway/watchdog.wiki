This page explains how Watchdog's end-to-end (E2E) suite works, how to run it, and how to add a case to it. It starts with the big picture and gets more detailed as it goes. You don't need to have read the code first.

If you only want to run the suite, go to [section 2](#2-run-it-first). If you want to know what's covered and what's still missing, go to [section 10](#10-what-is-done-and-what-is-not).

The suite was proposed in [#467](https://github.com/OneBusAway/watchdog/issues/467) and added in [PR #471](https://github.com/OneBusAway/watchdog/pull/471).

## 1. What are we trying to test?

Watchdog collects data from OneBusAway (OBA) servers and GTFS feeds. When it sees a problem, it opens an episode: a record of one incident, with a start, the evidence behind it and, once the problem goes away, an end. Clients read episodes through the Investigation API.

We want to test that whole path, from bad transit data coming in to a correct episode coming out. Real agencies make that hard:

- We can't choose when an agency has a problem, or which one.
- We can't make it recover on demand.
- We can't share agency credentials with every contributor.

So the suite uses a simulated agency server called feedsim, which we can break and repair whenever we want. Watchdog itself is not mocked. The suite runs the real application with a real PostgreSQL database, and only the upstream agency is simulated.

```mermaid
flowchart TD
    R["E2E test runner"]
    F["feedsim"]
    subgraph WD["Watchdog"]
        W["Collector"]
        API["Investigation API"]
    end
    DB[("PostgreSQL")]

    R -->|"Changes the simulated data"| F
    W -->|"Fetches OBA and GTFS data"| F
    W -->|"Stores episodes"| DB
    R -->|"Checks the results"| API
    API -->|"Reads episodes"| DB
```

In short, feedsim controls the input, Watchdog processes it, and the runner checks the output. The runner never tells Watchdog to open or close an episode, and it never reads the database.

| Part | Where it lives | What it does |
|---|---|---|
| feedsim | [`tools/feedsim`](https://github.com/OneBusAway/watchdog/tree/main/tools/feedsim) | Pretends to be OBA agencies: serves static GTFS, GTFS Realtime and the OBA API calls Watchdog makes |
| Test stack | [`test/e2e/docker-compose.yml`](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/docker-compose.yml) | Starts feedsim, Watchdog and PostgreSQL together |
| Runner | [`test/e2e/e2e_test.go`](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/e2e_test.go) | Switches the simulated data and checks the API |
| Cases | [`test/e2e/cases`](https://github.com/OneBusAway/watchdog/tree/main/test/e2e/cases) | YAML files that say what to switch and what to expect |

## 2. Run it first

You need Docker and Go. From the repository root:

```bash
make e2e
```

This builds and starts the stack, then runs every case. The stack stays up afterwards so you can look around:

- The feedsim page at <http://127.0.0.1:8090/> lists every scenario and lets you switch phases by hand.
- The Watchdog API is at <http://127.0.0.1:4100/>, with the token `e2e-test-token`.

Try it once by hand: open the feedsim page, switch `vehicle-anomalies` to `faulty`, wait a few seconds, and ask Watchdog what it found.

```bash
curl -H 'Authorization: Bearer e2e-test-token' 'http://127.0.0.1:4100/v1/vehicle-anomaly-episodes?status=open'
```

You should see three open episodes. Switch the scenario to `recovered` and they close. The suite automates exactly this.

Other commands:

| Command | What it does |
|---|---|
| `make e2e-up` | Starts the stack without running the cases |
| `make e2e-logs` | Follows the Watchdog and feedsim logs |
| `make e2e-down` | Stops the stack and discards the database |

## 3. The words you need

| Word | Meaning |
|---|---|
| Scenario | One simulated agency: its stops, routes, trips and vehicles, plus its phases |
| Phase | The condition the scenario is in right now, such as `healthy` or `faulty` |
| Baseline | The scenario's normal data, before a phase changes anything |
| Case | One YAML test file. It uses one scenario and has a list of steps |
| Step | One part of a case. It can switch the phase, then it runs checks |
| Check | One API request and what its response should contain |
| Episode | Watchdog's record of one incident |
| Collection | One round of Watchdog fetching and evaluating data |

A scenario belongs to feedsim and a case belongs to the runner. Several cases can use the same scenario.

## 4. Scenarios and phases

A scenario usually moves through phases like these:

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

A phase lists only what differs from the baseline, so nothing is repeated. This is from [`vehicle-anomalies.yaml`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/scenarios/vehicle-anomalies.yaml):

```yaml
phases:
  - name: healthy
  - name: faulty
    vehicles:
      V1: {lat: 0, lon: 0}
      V2: {timestamp_offset: -10m}
      V3: {lat: 40.0, lon: -100.0, status: STOPPED_AT}
  - name: recovered
```

`recovered` overrides nothing, so every vehicle goes back to its baseline.

A field the phase leaves out keeps its baseline value, while a field set to `0` becomes zero. V1 above really does move to `0,0`. The Go code uses pointers to tell the two apart: `nil` means unchanged.

A phase can also break an endpoint instead of changing the data:

| Fault | Effect |
|---|---|
| `status` | Answers with that HTTP status |
| `body` | Answers with an `empty`, `truncated` or `garbage` body |
| `delay` | Waits before answering |
| `header_timestamp_offset` | Shifts the GTFS Realtime header timestamp |

Feed timestamps are relative to the current time, so the data never goes stale by itself. feedsim checks scenario files when it starts and rejects unknown fields and bad references.

## 5. How feedsim picks what to serve

One feedsim container serves every scenario. Docker gives it one hostname per scenario, such as `baseline.sim` or `vehicle-anomalies.sim`, and all of them point to that same container. feedsim reads the first part of the hostname to choose the scenario, then applies the active phase.

```mermaid
flowchart TD
    A["HTTP request arrives"] --> B["Read request hostname"]
    B --> C{"First hostname label"}
    C -->|"baseline"| D["Baseline scenario"]
    C -->|"unmatched"| E["Unmatched scenario"]
    C -->|"vehicle-anomalies"| F["Vehicle anomalies scenario"]
    D --> G["Apply the active phase"]
    E --> G
    F --> G
    G --> H["Return OBA or GTFS data"]
```

So the hostname selects the agency, and the phase selects the condition that agency is in. When hostnames aren't practical, such as on your own machine, `/s/{scenario}/...` in the URL works too.

Every scenario uses the agency ID `sim`. They stay separate because Watchdog identifies an agency by its OBA base URL together with its agency ID.

feedsim answers two kinds of requests:

| Request | Who sends it | Example |
|---|---|---|
| Control | The runner, or you | `POST /_sim/scenarios/vehicle-anomalies/phase` with `{"phase": "faulty"}` |
| Data | Watchdog | `GET /vehicle-positions.pb` |

`POST /_sim/scenarios/{name}/reset` puts a scenario back in its first phase. A control request changes what feedsim will serve next. It doesn't tell Watchdog anything.

## 6. How Watchdog notices a change

Watchdog pulls its data. It asks feedsim on its own schedule, so a phase change is only noticed at the next collection.

```mermaid
sequenceDiagram
    participant Runner as E2E runner
    participant Sim as feedsim
    participant WD as Watchdog
    participant DB as PostgreSQL

    WD->>Sim: Fetch data
    Sim-->>WD: Healthy data
    Note over WD: No problem, so no episode

    Runner->>Sim: Activate faulty phase
    Note over Sim: Now serves faulty data
    Note over WD: Not aware of the change yet

    WD->>Sim: Fetch data (next collection)
    Sim-->>WD: Faulty data
    WD->>WD: Evaluate
    WD->>DB: Open episode with evidence
```

The stack sets `--fetch-interval 5`, so a collection is due about every five seconds instead of the default 30. That doesn't guarantee a result within five seconds, because fetching and processing take time too. This is why checks retry instead of sleeping for a fixed time.

A healthy agency writes very little history. Realtime data is stored when an episode opens, changes or closes, so an agency that has never had a problem has no vehicles, vehicle-position endpoints or responses in the API.

## 7. What the runner does

The runner is generic Go code. It knows how to run a case, and the YAML says what the case is.

```mermaid
flowchart TD
    A["Wait until Watchdog is ready<br/>(once per run)"] --> B["Reset the scenario"]
    B --> C["Look up server and agency IDs<br/>(retries until Watchdog has recorded them)"]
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

A few points that are easy to miss:

- Ready only means that Watchdog is running with at least one server configured. It doesn't mean Watchdog has collected anything.
- The runner knows a scenario by name, but the API needs Watchdog's own IDs. It finds them through the scenario's base URL, and retries because they exist only once Watchdog has recorded that server and agency. It doesn't wait for a realtime collection.
- A check retries for 30 seconds unless it sets `within`. A failed check doesn't stop the case. The runner reports every failure together at the end.
- A check can save a value from a response, such as an episode's link, and a later check can use it. That's how cases follow links the way a real client would.
- The last response of every check is kept in `test/e2e/out/{case}/`.

### Which cases run at the same time

Cases on different scenarios run in parallel. Cases on the same scenario run one after another, because switching the phase for one would change the data under the other.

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

### Pending cases

A case marked `pending` names the issue that has to land before it can pass. It still runs. If its checks fail, it's reported as skipped. If they all pass, the suite fails, so nobody forgets to remove the marker.

## 8. A full example: vehicle-anomalies

This case puts sections 4 to 7 together. Three vehicles each get a different problem, then recover.

| Vehicle | What feedsim changes | Episode that opens | Close reason |
|---|---|---|---|
| V1 | Coordinates become `0,0` | `invalid_coordinate` | `coordinates_valid_again` |
| V2 | Timestamp becomes ten minutes old | `stale_source_timestamp` | `fresh_source_timestamp` |
| V3 | Stopped far outside the bounding box of the stops | `stopped_out_of_bounds` | `inside_bounding_box` |

```mermaid
sequenceDiagram
    participant Runner as E2E runner
    participant Sim as feedsim
    participant WD as Watchdog
    participant API as Investigation API

    Runner->>Sim: Reset, then healthy phase
    Runner->>API: Check that nothing is open

    Runner->>Sim: Activate faulty phase
    WD->>Sim: Next collection
    Sim-->>WD: Three faulty vehicles
    WD->>WD: Open three episodes
    Runner->>API: Check episodes and evidence

    Runner->>Sim: Activate recovered phase
    WD->>Sim: Next collection
    Sim-->>WD: Healthy vehicles
    WD->>WD: Close three episodes
    Runner->>API: Check close reasons
```

The case expects exactly three episodes, so it also fails if an extra rule fires. For example, V1 at `0,0` must not open a `stopped_out_of_bounds` episode as well. It follows the links to the evidence, responses, vehicle, rule version and bounding box too.

## 9. Add or change a case

Start with the smallest change that does the job:

| You want to | Change |
|---|---|
| Change an expected value, or add a check or case | A file in `test/e2e/cases` |
| Simulate a new condition for an existing agency | A phase in `tools/feedsim/scenarios` |
| Simulate a new agency | A new scenario file, plus the two entries below |
| Compare a response in a way no assertion supports | `test/e2e/e2e_test.go` |
| Serve something feedsim can't serve yet | The Go code in `tools/feedsim` |
| Change what Watchdog detects | Watchdog itself, not the suite |

A new scenario also needs a hostname alias in `test/e2e/docker-compose.yml` and an entry in `test/e2e/watchdog-config.json`. Without them, Watchdog never fetches it.

A good case:

1. Starts from a healthy state.
2. Introduces one controlled problem.
3. Checks that the right episode opens, and only that one.
4. Follows its links to check the evidence.
5. Restores healthy data.
6. Checks that the episode closes for the right reason.

A check looks like this:

```yaml
- name: one open episode per anomaly
  get: /v1/vehicle-anomaly-episodes?server_id={server_id}&status=open
  expect:
    body:
      - {path: items, count: 3}
      - {path: items, contains: {anomaly_type: invalid_coordinate, vehicle_id: V1}}
  save:
    invalid_episode: "items[vehicle_id=V1].links.self"
```

The [E2E README](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/README.md) lists every assertion and variable, and the [feedsim README](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/README.md) lists every scenario field and fault.

Run just your case, with every check logged:

```bash
cd test/e2e && go test -tags=e2e -count=1 -v -run 'TestCases/vehicle-anomalies' .
```

This expects the stack to be up already. The part after `TestCases/` matches the scenario name first, so to pick one case of a shared scenario, use `TestCases/unmatched/unmatched-stops`.

When a check fails:

1. Read its saved response in `test/e2e/out/{case}/`.
2. Look at the scenario on the feedsim page: is it in the phase you expect, and have the request counts gone up?
3. Follow `make e2e-logs` for Watchdog errors.
4. History is kept between runs. If an old episode is in the way, run `make e2e-down` to start clean, and filter on `opened_from={case_start}&opened_to={hour_ahead}` in the case.
5. feedsim and Watchdog read their files at startup. After you change a scenario or the Watchdog config, run `make e2e-down` and then `make e2e`.

## 10. What is done and what is not

As of December 2026. The linked issues have the current state.

### Done

| Case | What it checks |
|---|---|
| `api-basics` | Servers, agencies, static versions, sources, anomaly types, rule versions, cluster schemes, counts and error responses |
| `vehicle-anomalies` | Three anomaly types open with evidence and close with the right reason |
| `unmatched-stops` | One stop in the static bundle and one outside it open, then close as `not_reported` |

Together these cover 35 of the 41 Investigation API endpoints. Covered means that a case calls the endpoint. Some of those checks still need to be stronger, as listed below.

CI type-checks the suite through `make vet`, but doesn't run it.

### Not done yet

| Gap | Tracked in |
|---|---|
| The six unmatched-trip endpoints. `unmatched-trips` is written but pending, because Watchdog doesn't record unmatched trips yet | [#468](https://github.com/OneBusAway/watchdog/issues/468), blocked by [#157](https://github.com/OneBusAway/watchdog/issues/157) |
| The healthy check runs once, and can pass before Watchdog has collected any realtime data | [#496](https://github.com/OneBusAway/watchdog/issues/496) |
| The cluster check only looks at the HTTP status | [#496](https://github.com/OneBusAway/watchdog/issues/496) |
| The `feed-outage` scenario has no case | [#496](https://github.com/OneBusAway/watchdog/issues/496) |
| V3 reports a stop that its trip doesn't visit, with no stop sequence | [#496](https://github.com/OneBusAway/watchdog/issues/496) |
| Test requests have no timeout | [#496](https://github.com/OneBusAway/watchdog/issues/496) |
| CI doesn't run the suite | [#496](https://github.com/OneBusAway/watchdog/issues/496) |
| Watchdog doesn't fetch the trip updates feedsim serves. Watchdog has to support that before a test can cover it | Noted in [#496](https://github.com/OneBusAway/watchdog/issues/496) |
| `/v1/healthcheck` rejects `HEAD`, so the image's own health check fails. The stack overrides it with a `GET` | [#469](https://github.com/OneBusAway/watchdog/issues/469) |
| No case opens an `invalid_timestamp` episode | No issue yet |
| No case covers episodes that close because an agency, server or feed was removed (`agency_unlisted`, `agency_removed`, `feed_removed`) | No issue yet |

To work on one of these, follow the [issue assignment guidelines](https://github.com/OneBusAway/watchdog/wiki/Watchdog-Issue-Assignment-Guidelines).
