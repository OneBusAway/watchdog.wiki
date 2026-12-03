This page explains Watchdog's end-to-end (E2E) test environment: what it is for, how its parts work together, how it is built, and how to add a test to it. It starts with the idea and gets more detailed as it goes, so it reads best from top to bottom. You need to know basic software development and HTTP, but nothing about this system.

Jump to: [run the suite](#7-running-the-environment), [add a test](#8-adding-or-changing-a-test), or [see what is covered](#9-coverage-and-limitations).

## 1. The problem and the idea

Watchdog collects data from OneBusAway (OBA) servers and GTFS feeds. When something looks wrong, it opens an episode. An episode is the record of one incident: when it started, the evidence for it, and later when and why it ended. Clients read episodes through Watchdog's Investigation API.

We want to know that this works from one end to the other. If a vehicle reports an impossible position, does the right episode open, with the right evidence? When the vehicle recovers, does the episode close for the right reason?

To test that, we need upstream data that is healthy, faulty or unavailable at the moment we choose. A real agency can't give us that. We can't ask it to have an incident, choose which one, or make it recover, and we can't share its credentials with every contributor.

So we replace the agency, and only the agency. A program called feedsim pretends to be the OBA server and its feeds. Watchdog is the real application, with a real PostgreSQL database, and it doesn't know the difference.

The whole environment rests on one idea:

> We control what the upstream server serves, let Watchdog collect and process that data normally, and then verify the results through Watchdog's API.

## 2. The big picture

```mermaid
flowchart TD
    Y["YAML test cases"] -->|"Define the test"| R["Go E2E runner"]
    R -->|"Control requests"| F["feedsim"]
    R -->|"Verification requests"| API["Watchdog API"]
    W["Watchdog collector"] -->|"Data requests"| F
    W -->|"Stores results"| DB[("PostgreSQL")]
    API -->|"Reads results"| DB

    classDef test fill:#dbeafe,stroke:#1d4ed8,color:#111827
    classDef sim fill:#fef3c7,stroke:#b45309,color:#111827
    classDef app fill:#dcfce7,stroke:#15803d,color:#111827
    class Y,R test
    class F sim
    class W,API,DB app
```

Blue is the test, yellow is the simulated upstream, and green is the application under test. Each arrow points from the side that makes the request. There are three kinds of request:

- Control requests go from the runner to feedsim and change what it serves.
- Data requests go from Watchdog to feedsim, exactly as they would to a real agency.
- Verification requests go from the runner to Watchdog's API.

The runner and Watchdog's collector never talk to each other. The runner can't tell Watchdog to collect, or to open or close an episode, and it never reads the database. It changes the input and looks at the output.

A typical test goes like this:

```mermaid
sequenceDiagram
    participant R as Runner
    participant F as feedsim
    participant W as Watchdog
    participant A as Watchdog API

    R->>F: Reset to a known state
    W->>F: Collect
    F-->>W: Healthy data
    R->>A: Check that nothing is open

    R->>F: Activate the faulty phase
    W->>F: Collect again
    F-->>W: Faulty data
    Note over W: Processes it and stores episodes
    R->>A: Check the open episodes

    R->>F: Activate the recovered phase
    W->>F: Collect again
    F-->>W: Healthy data
    Note over W: Closes the episodes
    R->>A: Check that they closed, and why
```

The collections in this diagram run on Watchdog's own schedule. The runner doesn't trigger them, and section 4 explains what that means for a test.

Four words come up from here on:

- A scenario is one simulated agency in feedsim.
- A phase is the condition that agency is in, such as healthy or faulty.
- A case is one YAML test file. It uses one scenario.
- A collection is one round of Watchdog fetching and evaluating data.

## 3. The three components

### 3.1 feedsim, the simulated agency

feedsim is a small standalone Go server in [`tools/feedsim`](https://github.com/OneBusAway/watchdog/tree/main/tools/feedsim). It imports nothing from Watchdog, so it can't accidentally agree with Watchdog's own logic.

For every scenario, it serves the things Watchdog asks a real agency for:

- `/gtfs.zip`: the static GTFS feed, with stops, routes and trips.
- `/vehicle-positions.pb`: GTFS Realtime vehicle positions.
- `/trip-updates.pb`: GTFS Realtime trip updates. Watchdog doesn't fetch these today.
- `/api/where/current-time.json`, `/api/where/metrics.json` and `/api/where/vehicles-for-agency/{id}.json`: the OBA API calls.
- `/api/v2/metadata.json`: normally a `404`, like an OBA server without static-hash metadata.

API keys and feed auth headers are accepted and ignored.

Each agency is described by a YAML file in [`scenarios`](https://github.com/OneBusAway/watchdog/tree/main/tools/feedsim/scenarios): its stops, routes, trips and vehicles, and its phases. feedsim reads the files when it starts. It refuses to start on an unknown field or a bad reference, such as a trip that uses a stop that doesn't exist ([`scenario.go`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/scenario.go)).

While it runs, feedsim keeps a little state in memory for each scenario: the active phase, when that phase began, and how many times each endpoint has been requested. A restart puts every scenario back in its first phase.

#### What happens to a request

feedsim doesn't use a router library. One handler, `Simulator.ServeHTTP` in [`server.go`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/server.go), receives every request and makes three decisions:

```mermaid
flowchart TD
    A["Request arrives"] --> B{"Path is / or under /_sim?"}
    B -->|"Yes"| C["Control API or web page"]
    B -->|"No"| D["Find the scenario"]
    D --> E{"Known scenario?"}
    E -->|"No"| X["404 with the known names"]
    E -->|"Yes"| F["Match the endpoint path"]
    F --> G["Read the active phase"]
    G --> H["Build the response, with any fault"]
```

1. Is it a control request? The path decides, whatever the hostname is. [`control.go`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/control.go) handles these.
2. Which scenario is it for? `route` reads that from the URL or the hostname, as section 4.2 explains.
3. Which endpoint is it? `serveFeed` matches the path, and paths under `/api/` go to `serveOBA` in [`oba.go`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/oba.go).

The response is then built for that request. Vehicle positions, for example, take the scenario's vehicles and apply the active phase's changes ([`realtime.go`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/realtime.go)). There are no stored response files.

#### Time-dependent data

Realtime timestamps are calculated from the current time on every request, so healthy data never becomes stale on its own.

The static feed is different. Its service dates run from 30 days before today to a year after. Files in the zip carry a fixed modification time, and the zip is kept for the UTC day, so the same scenario on the same day gives the same bytes ([`static.go`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/static.go)). Watchdog therefore doesn't see a new static version that isn't really new.

The zip only stays the same within one UTC day, though. Its `feed_version` and its calendar dates are built from the current date, so a stack that keeps running serves a new static version at UTC midnight, and Watchdog records it as one.

#### Fault injection

A phase can also break an endpoint, to act like an upstream that is failing rather than one sending bad data. Faults can be set for `vehicle_positions`, `trip_updates`, `oba` and `static`:

- `status: 503` answers with that HTTP status.
- `body: empty`, `truncated` or `garbage` answers `200` with a broken body.
- `delay: 3s` waits before answering. In this stack Watchdog cancels a collection after 10 seconds, twice the fetch interval, so a delay of 10 seconds or more acts as a timeout rather than a slow answer.
- `header_timestamp_offset: -15m` shifts the GTFS Realtime header timestamp. Only the GTFS Realtime feeds have that header, so it does nothing on `oba` or `static`.

An `oba` fault applies to every path under `/api/`. The [`feed-outage`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/scenarios/feed-outage.yaml) scenario uses several of these.

### 3.2 Watchdog, the application under test

This is the real Watchdog, built from the repository. Nothing in it knows about feedsim. It has a [configuration file](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/watchdog-config.json) with one server per scenario, like this one:

```json
{
  "server_name": "sim-vehicle-anomalies",
  "oba_base_url": "http://vehicle-anomalies.sim:8080",
  "oba_api_key": "test",
  "gtfs_static_feeds": ["http://vehicle-anomalies.sim:8080/gtfs.zip"],
  "gtfs_rt_feeds": [
    {
      "trip_update_url": "http://vehicle-anomalies.sim:8080/trip-updates.pb",
      "vehicle_position_url": "http://vehicle-anomalies.sim:8080/vehicle-positions.pb"
    }
  ]
}
```

To Watchdog, these are separate OBA servers that happen to have similar names. The entries have no `agency_id`, which puts Watchdog in server mode: it works out which agencies a server has from its static feed and from `metrics.json`.

Every scenario uses the same agency ID, `sim`. That causes no mix-up, because Watchdog stores an agency under its server, and it identifies a server by its base URL. The `sim` agency at `baseline.sim` and the one at `unmatched.sim` are two agencies.

### 3.3 The E2E runner, the coordinator

The runner is a Go test in [`test/e2e/e2e_test.go`](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/e2e_test.go). It is generic: it knows how to run a case, but nothing about coordinates, stops or anomalies. The cases themselves are YAML files in [`test/e2e/cases`](https://github.com/OneBusAway/watchdog/tree/main/test/e2e/cases).

Its job is to wait until Watchdog is ready, reset the scenario, find Watchdog's IDs for it, activate phases, call the API, retry until a check passes or times out, and pass saved values on to later checks. Section 5 follows that step by step.

The file has the `e2e` build tag, so a plain `go test ./...` doesn't need Docker.

## 4. The core concepts

### 4.1 Scenario and phase

A scenario is who the agency is. A phase is how it's doing right now.

Take [`vehicle-anomalies`](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/scenarios/vehicle-anomalies.yaml). Its stops, routes and trips, and the normal state of its three vehicles, form the baseline. It moves through three phases:

```mermaid
stateDiagram-v2
    direction LR
    [*] --> healthy
    healthy --> faulty: phase request
    faulty --> recovered: phase request
    recovered --> healthy: reset
```

That is the order the test uses. feedsim itself allows a switch from any phase to any other.

A phase isn't a copy of the agency. It lists only what differs from the baseline:

```yaml
phases:
  - name: healthy
    description: Every vehicle is valid.
  - name: faulty
    vehicles:
      V1: {lat: 0, lon: 0}
      V2: {timestamp_offset: -10m}
      V3: {lat: 40.0, lon: -100.0, status: STOPPED_AT}
  - name: recovered
    description: Every vehicle is valid again, so the episodes close.
```

`healthy` and `recovered` change nothing, so both serve the baseline. They have different names so that a test can say which moment it's in. Phases don't build on each other either: `recovered` is compared with the baseline, not with `faulty`.

A phase changes vehicles, the stops and trips OBA reports as unmatched, or endpoint faults. It can't change the static stops, routes and trips.

#### Unchanged is not the same as zero

V1 above moves to latitude `0`. V2's latitude isn't mentioned, so it should stay where it was. The code has to tell "set this to zero" from "don't touch this".

That's why the fields of `VehicleState` are pointers. `nil` means unchanged, and a pointer to zero means set it to zero. With plain numbers, both would be `0`, and V2 would land at `0,0` too.

### 4.2 How a hostname selects a scenario

One feedsim container serves all the scenarios. In [`docker-compose.yml`](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/docker-compose.yml) that container has several network names, including `baseline.sim`, `unmatched.sim` and `vehicle-anomalies.sim`. They all lead to the same place.

feedsim tells them apart by the hostname in the request. It drops the port, takes everything before the first dot, and looks up the scenario with that name:

- `http://baseline.sim:8080/gtfs.zip` is the `baseline` scenario.
- `http://unmatched.sim:8080/gtfs.zip` is the `unmatched` scenario.

They share a process, but each has its own data and its own active phase. Changing one doesn't affect the others.

Those hostnames exist only inside the Docker network. From your own machine, put the scenario in the path instead: `http://127.0.0.1:8090/s/baseline/gtfs.zip`. A path like this takes priority over the hostname.

### 4.3 Selecting a scenario and changing its phase

These two are easy to mix up, so here is the difference:

- The hostname, or `/s/{scenario}`, says which scenario a data request is about. It changes nothing.
- The control API changes the phase of a scenario. It serves no feed data.

To activate a phase:

```bash
curl -X POST http://127.0.0.1:8090/_sim/scenarios/vehicle-anomalies/phase -d '{"phase": "faulty"}'
```

The name in that URL says which scenario to change. feedsim answers with the scenario's new state, and from then on every data request for `vehicle-anomalies` gets faulty data. An unknown phase is refused with a `400`.

`POST /_sim/scenarios/vehicle-anomalies/reset` goes back to the first phase and clears the request counts. `GET /_sim/scenarios`, with or without a scenario name after it, shows the current state.

```mermaid
flowchart LR
    subgraph CP["Control plane"]
        R["Runner or you"] -->|"POST phase or reset"| S[("Active phase")]
    end
    subgraph DP["Data plane"]
        W["Watchdog"] -->|"GET feed"| E["Feed endpoints"]
    end
    E -->|"Reads"| S
```

A phase change doesn't touch Watchdog. Its configuration, the base URL and the agency's identity all stay the same. As far as Watchdog can tell, the same agency simply started sending different data.

A phase can also move on by itself after a set time, with `hold: 2m` in the scenario file. None of the current scenarios use it.

### 4.4 How Watchdog gets the data

Watchdog pulls. It sends requests on its own schedule, and feedsim only ever answers. feedsim doesn't push data, and it doesn't announce that a phase has changed.

```mermaid
sequenceDiagram
    participant R as Runner
    participant F as feedsim
    participant W as Watchdog
    participant DB as PostgreSQL

    R->>F: POST phase faulty
    F->>F: Update scenario state
    F-->>R: 200
    Note over W: Nothing has changed here yet
    W->>F: Next scheduled request
    F-->>W: Data from the faulty phase
    W->>W: Evaluate
    W->>DB: Store episodes and evidence
```

So a phase change has no effect until Watchdog comes back for more data.

### 4.5 What the five-second interval means

The stack starts Watchdog with `--fetch-interval 5`. The default is 30. At 30 seconds, each phase change could leave a test waiting half a minute for the next collection.

For example, if Watchdog collects at 10:00:00:

- 10:00:00: Watchdog collects healthy data.
- 10:00:02: the runner activates `faulty`.
- 10:00:05: Watchdog collects again and gets the faulty data.
- Shortly after: the episodes are stored and the API shows them.

The interval sets how often Watchdog tries. It doesn't promise that a collection succeeds, or that its result is stored, within five seconds. A slow response delays the result, and collections never overlap. This is why the runner retries its checks instead of sleeping for a fixed time.

### 4.6 Ready doesn't mean collected

At the start, the runner waits for `/v1/healthcheck` to report that Watchdog is ready. That only means Watchdog is running with at least one server configured. It says nothing about data.

Two other things happen after startup:

1. Watchdog starts downloading the static feeds right away. When it stores a bundle, it records the server and the agency.
2. The first realtime collection comes one fetch interval later.

The runner waits for the first of these, because it needs the server and agency IDs. It doesn't wait for the second. There's no step that confirms a healthy collection before the first phase change.

For checks that expect an episode to appear, this does no harm, because they retry until it does. A check that expects nothing is weaker: "no open episodes" can pass before Watchdog has looked at any vehicle. [#496](https://github.com/OneBusAway/watchdog/issues/496) covers making that check stronger.

## 5. How the runner works

### 5.1 Running one case

```mermaid
flowchart TD
    A["Wait until Watchdog is ready<br/>(once per run)"] --> B["Reset the scenario"]
    B --> C["Find server and agency IDs<br/>(retries up to 60 seconds)"]
    C --> D["Start step: activate its phase, if any"]
    D --> E["Request the API and evaluate"]
    E --> F{"As expected?"}
    F -->|"No"| G{"Timed out?"}
    G -->|"No"| H["Wait 1 second"]
    H --> E
    F -->|"Yes"| I["Save values for later checks"]
    G -->|"Yes"| J["Record the failure"]
    I --> K{"More checks in this step?"}
    J --> K
    K -->|"Yes"| E
    K -->|"No"| L{"More steps?"}
    L -->|"Yes"| D
    L -->|"No"| M["Report the result"]
```

The IDs need a lookup because the case names a scenario, while the API uses IDs that Watchdog's database created. The scenario's base URL connects the two. The runner asks for `/v1/servers?base_url=http://vehicle-anomalies.sim:8080`, takes the server's ID, and then finds its agency.

A check retries every second for 30 seconds, unless it sets its own limit with `within`. A failed check doesn't end the case. The runner carries on and reports every failure at the end. Checks that use a value from the failed one usually fail too, so start with the first failure in the list.

Setup failures are different. If feedsim refuses a reset or a phase change, or Watchdog's server and agency IDs can't be found within 60 seconds, the case stops at once, since nothing after it could run.

The last response of every check is written to `test/e2e/out/{case}/`.

### 5.2 What the runner can and can't see

The runner sees what any API client sees: the status, the headers and the JSON body. It doesn't see Watchdog's memory, its logs or the database, and it doesn't know when a collection happens.

It therefore can't tell "not yet" from "never". It keeps asking until the answer is right or time runs out.

That also limits what a pass proves. It proves that the API gave the expected answer at some moment during the wait. It doesn't prove that the answer stayed that way, or that it came from the phase the step activated (section 6.1).

### 5.3 What a case looks like

This is the start of the faulty step in [`vehicle-anomalies.yaml`](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/cases/vehicle-anomalies.yaml):

```yaml
- name: faulty
  phase: faulty
  checks:
    - name: one open episode per anomaly
      get: /v1/vehicle-anomaly-episodes?server_id={server_id}&status=open
      expect:
        body:
          - {path: items, count: 3}
          - {path: items, contains: {anomaly_type: invalid_coordinate, vehicle_id: V1}}
          - {path: items, contains: {anomaly_type: stale_source_timestamp, vehicle_id: V2}}
          - {path: items, contains: {anomaly_type: stopped_out_of_bounds, vehicle_id: V3}}
      save:
        invalid_episode: "items[vehicle_id=V1].links.self"
        stale_episode: "items[vehicle_id=V2].links.self"
        oob_episode: "items[vehicle_id=V3].links.self"
```

`phase` is activated before the checks run. `{server_id}` is the ID the runner looked up. `expect` describes the response, and a status of `200` is assumed unless it says otherwise.

`save` keeps values from the response. A later check in the same case can then use `get: "{invalid_episode}"` to follow that link, the way a real client would. The IDs are new in every database, so they can't be written into the file.

The [E2E README](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/README.md) lists every field, assertion and variable.

### 5.4 What is YAML and what is Go

YAML says what to test. Go says how testing works.

| Change | Where |
|---|---|
| Change an expected value | Case YAML |
| Add a case that uses the existing assertions | Case YAML |
| Wait longer for one check | Case YAML (`within`) |
| Add a phase, or a vehicle fault that already exists | Scenario YAML |
| Add a new kind of assertion | Runner Go |
| Change how all checks retry | Runner Go |
| Add or change a simulated endpoint | feedsim Go |
| Change what Watchdog detects | Watchdog Go |

### 5.5 Parallel and sequential cases

The runner groups cases by scenario. Different scenarios run in parallel. Cases on the same scenario run one after another.

A scenario has only one active phase, and everyone who asks for it gets that phase. If two cases shared it at the same time, one could activate `cleared` while the other was still checking `reporting`.

```mermaid
flowchart TD
    A["All cases"] -->|"in parallel"| S1["Scenario: baseline"]
    A -->|"in parallel"| S2["Scenario: unmatched"]
    A -->|"in parallel"| S3["Scenario: vehicle-anomalies"]
    S1 --> C1["api-basics"]
    S2 --> C2["unmatched-stops"]
    C2 -->|"then"| C3["unmatched-trips"]
    S3 --> C4["vehicle-anomalies"]
```

### 5.6 Pending cases

A case can be marked `pending`, with the issue that must be fixed before it can pass. It still runs. If a check fails, the case is reported as skipped. If every check passes, the suite fails, so that nobody forgets to remove the marker.

### 5.7 A complete example: vehicle-anomalies

Now follow one case from start to finish.

**The baseline.** Three vehicles, V1 to V3, each on its own trip, all with valid positions near the agency's four stops.

**The healthy step.** The runner resets the scenario and activates `healthy`. It checks that no vehicle anomaly episodes are open. This also gives episodes left over from an earlier run time to close.

**The faulty step.** The runner activates `faulty`, and feedsim starts serving three different problems:

- V1 moves to `0,0`. Real vehicles send this when they have no position, so Watchdog should open `invalid_coordinate`.
- V2 keeps a valid position, but its timestamp is ten minutes old. Watchdog should open `stale_source_timestamp`.
- V3 is stopped at `40, -100`, far from the bounding box of the agency's stops. Watchdog should open `stopped_out_of_bounds`.

At its next collection, Watchdog receives all three, evaluates them and stores the episodes. The runner has been asking for open episodes since it changed the phase, and at some point it gets three.

It expects exactly three, one per vehicle. A fourth would mean that a rule fired when it shouldn't have. For example, V1 at `0,0` must not also count as out of bounds.

Then it follows the links from the episodes. The opening evidence for V1 must contain the zero position, marked invalid as `placeholder_zero_coordinate`. V2's evidence must have the vehicle's source time, and V3's must point to a bounding box. The response, rule version, vehicle and feed endpoint are requested too.

**The recovered step.** The runner activates `recovered`, and the next collection brings healthy data. The runner waits until all three episodes are closed, each for its own reason:

- V1: `coordinates_valid_again`
- V2: `fresh_source_timestamp`
- V3: `inside_bounding_box`

It also checks that nothing is left open, that V1's episode now has resolution evidence next to the opening evidence, and that the episode counts agree. To ignore episodes from earlier runs, it asks only for those opened since `{case_start}`.

That is the whole path: YAML told the runner to change a phase, feedsim served different data, Watchdog noticed it by itself, and the API showed the result.

## 6. Phase synchronization

> Section 6.1 describes a problem the suite has on `main` today. The rest of this section is the fix, tracked in [#506](https://github.com/OneBusAway/watchdog/issues/506). **It's implemented in [#510](https://github.com/OneBusAway/watchdog/pull/510) to [#513](https://github.com/OneBusAway/watchdog/pull/513), but not merged yet.** Sections 3 to 5 describe how the suite works on `main`.

### 6.1 The problem: the runner can move ahead of Watchdog

Section 4.6 showed a gap at the start of a run. The same gap exists at every phase change. The runner controls which data feedsim serves, and Watchdog fetches that data on its own schedule (section 4.4). Nothing tells the runner when Watchdog has fetched the data for a particular phase.

Suppose a case moves through three phases:

```text
healthy → faulty → recovered
```

If the runner switches faster than Watchdog collects, Watchdog may only ever fetch the recovered data. The faulty phase was active, but Watchdog never saw it. And a check that already holds before a switch, such as "nothing is open", can pass on the previous phase's data.

So a test can pass or fail depending on timing, and a pass doesn't prove that the behavior it was written for happened. Retrying checks (section 5.1) doesn't fix this. It helps a check wait for a result, but it can't tell which phase the result came from.

### 6.2 The idea: confirm collection before checking

To fix this, the runner has to know that Watchdog fetched the current phase's data before it checks the result or moves on.

Watchdog shouldn't change for this. It should keep collecting on its own schedule, with no hooks for tests. But feedsim sees every request Watchdog makes, so it can record which resources it has served for the current phase, and the runner can ask feedsim.

That splits every step into two stages:

1. Collection: did Watchdog fetch the data served by the current phase?
2. Processing: did Watchdog process that data and produce the expected result?

feedsim can answer the first question, because it served the data. It can't answer the second. A served response only proves that Watchdog received the data, not that it parsed or used it. The Investigation API stays the source of truth for processing.

The runner moves to the next phase only after both stages succeed. The next sections explain the pieces this needs, each starting with the problem it solves.

### 6.3 Activation IDs: which visit to a phase?

To confirm collection for "the current phase", feedsim and the runner have to agree on what "current" means. A phase name isn't enough. The same phase can be activated more than once in a test, for example after a reset, and a confirmation from an earlier visit would look like a confirmation for the new one.

So each activation gets a unique ID. The runner chooses it and sends it with the phase:

```bash
curl -X POST http://127.0.0.1:8090/_sim/scenarios/vehicle-anomalies/phase \
  -d '{"phase": "faulty", "activation_id": "run-1-faulty"}'
```

feedsim tracks requests per activation and reports the activation ID with its status. The runner ignores status for any other activation.

An activation started without an ID, from the feedsim page or a manual request, gets one generated by feedsim, so every activation can still be told apart. So does a `hold` transition, since the data changes just as it does on a manual switch.

The ID is only a correlation ID. It isn't a security feature.

### 6.4 Request tracking: what was served, and did it work?

feedsim already counts requests per scenario (section 3.1), but those counts can't confirm collection. They aren't tied to a phase, they're taken before the response is written, and all OBA calls share one counter.

Instead, for each activation, feedsim keeps the state of every resource Watchdog can request:

- `pending`: not requested yet in this activation.
- `served`: served the response the phase defines, fully written. An injected fault counts, because it's what the phase is meant to serve.
- `failed`: requested, but feedsim couldn't serve what the phase defines, because of its own error or because the response couldn't be fully written. The status and error are kept, so a failure can be diagnosed.

Each OBA call is tracked as its own resource, so a ping isn't confused with a `metrics.json` request. The [feedsim README](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/README.md) lists the resource names.

Not every phase needs every resource, so each phase lists the ones it needs in `requires`. A scenario can set it once for all its phases, and a phase can override it.

`requires` is mandatory, and feedsim refuses to start without it. Every phase exists to be checked, and a check only means something once Watchdog has read the data the phase is about. That's true for healthy and recovered phases too: "nothing is open" and "it closed" depend on that read as much as "it opened" does. A default would be a guess that nobody notices going stale.

A phase that breaks a resource on purpose requires that resource. In `feed-outage`, `vehicle-positions-500` is only useful once Watchdog has received the error, which is why an injected fault counts as served.

Only resources Watchdog fetches on every collection can be required: vehicle positions and the OBA calls. Watchdog fetches the static feed only at startup and on refreshes, and doesn't fetch trip updates, so a phase that required them would never complete collection.

There's one race to be careful of. A phase can change while a request is in flight, and the response could then be counted for the wrong activation. To prevent that, when a request arrives feedsim takes one snapshot of the active phase and activation ID, builds the response from it, and records the outcome against that same activation. A request that started before a switch counts for the old activation, never for the new one.

### 6.5 Waiting for status

The runner reads the status with `GET /_sim/scenarios/{name}/requests`. It returns the current activation, the required resources, whether they're all `served` (`complete`), and the state of each resource. If the runner asks about an activation that isn't current, feedsim answers `409` with the current one.

Asking every second would download the same answer again and again, and add up to a second to every step. So the endpoint supports long polling. The runner sends the last `version` it saw and how long it's willing to wait, and feedsim holds the request until the status changes or the wait runs out, at most 30 seconds. The runner hears about each served request as soon as it happens, with one request per change.

ETag conditional requests were the other option. They save the response body, but the runner would still ask on an interval, so it would still learn about a change late.

### 6.6 The flow

Put together, a step looks like this:

```mermaid
sequenceDiagram
    participant R as Runner
    participant F as feedsim
    participant W as Watchdog
    participant A as Watchdog API

    R->>F: Activate phase + activation_id
    F->>F: Start tracking for this activation

    W->>F: Fetch a required resource
    F->>F: Snapshot phase and activation_id
    F-->>W: Serve response
    F->>F: Record outcome for that activation

    R->>F: Wait for request status (activation_id)
    F-->>R: Required resources served

    loop Until expected outcome or timeout
        R->>A: Check expected investigation state
        A-->>R: Current investigation state
    end

    R->>F: Activate next phase + new activation_id
```

Compared with section 5.1, each step gains a collection wait before its checks.

Failures change too. Today a failed check is recorded and the runner carries on, so one real failure is often followed by several that are only its side effects. With the fix:

- In the failed step, checks that use a value the failed check should have saved are skipped. The others still run.
- The case stops after the failed step, and its later steps are reported as not run. Later steps depend on earlier ones, through saved values and because a recovered phase checks that the faulty phase's episodes closed.
- A case that stops early resets its scenario to the first phase and waits for Watchdog to process it, before the next case starts. Otherwise the episodes its last phase opened would stay open, and the next case on the scenario would see them close during its own time window.
- Other cases keep running. Other scenarios run in parallel, and the next case on the same scenario starts from a reset.

### 6.7 Timeouts: which stage failed?

Today a check has one timeout, so a failure can't say whether Watchdog never fetched the data or fetched it and didn't produce the result. With two stages, each gets its own deadline:

- A collection timeout means the required resources weren't all served in time. The failure lists each resource with its state. A step sets it with `collect_within`, and the default is 30 seconds.
- A processing timeout means the resources were served, but the expected result didn't appear. It starts only once collection is complete. A check sets it with `within`, and the default is 30 seconds.

A slow machine shouldn't fail the suite, but slowness shouldn't be hidden either. When a check hits its processing timeout, the runner extends it once while the phase stays active. A check that passes only after the extension is reported as slow, not as an ordinary pass.

### 6.8 Work items

The work is split into sub-issues of [#506](https://github.com/OneBusAway/watchdog/issues/506), each with its pull request:

- Activation IDs ([#507](https://github.com/OneBusAway/watchdog/issues/507)) and request tracking ([#508](https://github.com/OneBusAway/watchdog/issues/508)): [#510](https://github.com/OneBusAway/watchdog/pull/510)
- The status endpoint ([#509](https://github.com/OneBusAway/watchdog/issues/509)): [#511](https://github.com/OneBusAway/watchdog/pull/511)
- Runner synchronization ([#499](https://github.com/OneBusAway/watchdog/issues/499)): [#512](https://github.com/OneBusAway/watchdog/pull/512)
- Timeouts ([#500](https://github.com/OneBusAway/watchdog/issues/500)): [#513](https://github.com/OneBusAway/watchdog/pull/513)

When they're merged, this section moves into sections 3 to 5, and the note at the top goes away.

## 7. Running the environment

You need Docker and Go. From the root of the repository:

```bash
make e2e
```

This builds and starts the stack and runs every case. The stack stays up afterwards.

```bash
make e2e-up     # start the stack without running the cases
make e2e-logs   # follow the Watchdog and feedsim logs
make e2e-down   # stop the stack and discard the database
```

To run one case with every check logged, while the stack is up:

```bash
cd test/e2e && go test -tags=e2e -count=1 -v -run 'TestCases/vehicle-anomalies' .
```

The name after `TestCases/` is the scenario. Add the case to pick one of several: `TestCases/unmatched/unmatched-stops`.

### 7.1 Try it by hand

This is the quickest way to understand the system.

1. Open the feedsim page at <http://127.0.0.1:8090/>. It shows every scenario, with buttons to switch phases.
2. Switch `vehicle-anomalies` to `faulty` and wait about ten seconds.
3. Ask Watchdog what it found:

```bash
curl -H 'Authorization: Bearer e2e-test-token' 'http://127.0.0.1:4100/v1/vehicle-anomaly-episodes?status=open'
```

You should see three episodes. Switch to `recovered`, wait again, and they're gone from the open list.

### 7.2 What the stack contains

[`docker-compose.yml`](https://github.com/OneBusAway/watchdog/blob/main/test/e2e/docker-compose.yml) starts three services:

- feedsim, on <http://127.0.0.1:8090/>, with one network alias per scenario.
- Watchdog, on <http://127.0.0.1:4100/>, with the API token `e2e-test-token`.
- PostgreSQL, which isn't reachable from your machine. Its data is in memory (`tmpfs`), because it only has to last as long as the stack.

Both published ports are bound to localhost, so other machines can't reach them.

Watchdog's health check is overridden to send a `GET`. The one in the image uses `wget --spider`, which sends `HEAD`, and `/v1/healthcheck` answers `HEAD` with `405` ([#469](https://github.com/OneBusAway/watchdog/issues/469)). Without the override, the container would never become healthy.

### 7.3 When a check fails

1. Read its last response in `test/e2e/out/{case}/`.
2. Look at the scenario with `GET /_sim/scenarios/{name}`. Is it in the phase you expect? Are the request counts going up?
3. Look for errors with `make e2e-logs`.
4. Check for old data. Episodes are kept between runs until `make e2e-down`.

An empty API can be correct. Watchdog stores realtime data when an episode opens, changes or closes. An agency that has always been healthy has no vehicles, vehicle-position endpoints or responses to show.

## 8. Adding or changing a test

A good case starts healthy, introduces one clear problem, checks that the right episodes open and no others, follows the links to the evidence, restores healthy data, and checks the close reason.

To add a case to an existing scenario:

1. Pick the scenario, and add a phase to it if none of its phases does what you need.
2. Add a file in `test/e2e/cases` with a `name`, the `scenario` and its `steps`. An existing case is the best template.
3. Filter on `opened_from={case_start}&opened_to={hour_ahead}` where old episodes could get in the way, so that the case passes on a second run too.
4. Run `make e2e-down` and then `make e2e`. feedsim and Watchdog read their files at startup, so a changed scenario needs a restart. A changed case doesn't.

To add a scenario, create its file in `tools/feedsim/scenarios` and tell the rest of the stack about it:

1. Add its hostname to feedsim's `aliases` in `test/e2e/docker-compose.yml`.
2. Add its server to `test/e2e/watchdog-config.json`.

Without both, Watchdog never fetches it. The [feedsim README](https://github.com/OneBusAway/watchdog/blob/main/tools/feedsim/README.md) lists every scenario field.

Before you start on an issue, read the [issue assignment guidelines](https://github.com/OneBusAway/watchdog/wiki/Watchdog-Issue-Assignment-Guidelines).

## 9. Coverage and limitations

This section describes `main` at commit [88f22cf](https://github.com/OneBusAway/watchdog/commit/88f22cf), before the work in section 6 was merged. The issues have the current state.

### What is covered

- `api-basics`: servers, agencies, static versions, sources, anomaly types, rule versions, cluster schemes, episode counts and error responses, on a healthy agency.
- `vehicle-anomalies`: three anomaly types, from opening to closing.
- `unmatched-stops`: two stops that OBA reports as unmatched, one in the static feed and one not. Both open, then close as `not_reported`.
- `unmatched-trips`: written, but pending.

The passing cases call 35 of the 41 Investigation API endpoints. The other six are the unmatched-trip endpoints. Calling an endpoint isn't the same as checking its behaviour fully, as the next list shows.

### Known limitations

In the suite, tracked in [#506](https://github.com/OneBusAway/watchdog/issues/506):

- The runner doesn't wait for Watchdog to fetch a phase before checking it or moving on, as section 6.1 explains. The rest of section 6 describes the fix, which isn't merged yet.

In the suite, tracked in [#496](https://github.com/OneBusAway/watchdog/issues/496):

- The healthy check runs once, as section 4.6 explains.
- The cluster check only looks at the status code.
- The `feed-outage` scenario has no case.
- V3 in `vehicle-anomalies` reports a stop that isn't on its trip, and no stop sequence.
- Test requests have no timeout.
- CI type-checks the suite with `make vet`, but doesn't run it.

In Watchdog:

- It doesn't record unmatched trips ([#157](https://github.com/OneBusAway/watchdog/issues/157)), so the six endpoints can't be tested yet ([#468](https://github.com/OneBusAway/watchdog/issues/468)).
- It doesn't fetch trip updates, so feedsim's trip updates are unused (noted in [#496](https://github.com/OneBusAway/watchdog/issues/496)).
- `/v1/healthcheck` rejects `HEAD` ([#469](https://github.com/OneBusAway/watchdog/issues/469)).

Not covered, and without an issue yet:

- Opening an `invalid_timestamp` episode.
- Episodes that close because an agency, server or feed was removed.

The suite was proposed in [#467](https://github.com/OneBusAway/watchdog/issues/467) and added in [PR #471](https://github.com/OneBusAway/watchdog/pull/471).
