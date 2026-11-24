This page explains how the investigation history work is split into GitHub issues, so you can find something to work on and know where it fits.

## What we're building

Watchdog's Prometheus metrics show when something goes wrong, but not which stops, trips or vehicles were involved. OBA's `metrics.json` and the GTFS-Realtime feeds only show the current state, so by the time someone looks into an alert, the details are gone.

The fix has two parts:

1. **Record the history.** Watchdog saves each problem it sees (an unmatched stop or trip, a stale or misplaced vehicle) as an *episode* in PostgreSQL, with the context needed to investigate it later.
2. **Serve the history.** A read-only REST API lets investigators and OBACloud query those episodes.

The design is in the [investigation API design](https://github.com/OneBusAway/watchdog/blob/main/docs/investigation-api.md), the [schema document](https://github.com/OneBusAway/watchdog/blob/main/docs/historical-investigation-schema.md) and [ADR 0001](https://github.com/OneBusAway/watchdog/blob/main/docs/adr/0001-durable-historical-investigation-storage.md). The database was added in PR [#192](https://github.com/OneBusAway/watchdog/pull/192).

## How the issues are organised

```
#156 Design: Durable Historical Investigation Storage
│
├── #194 Investigation API (Retrieve stored history)
│   ├── #196–#198 API foundations
│   │   └── Shared infrastructure, authentication, and database indexes
│   │
│   ├── #206–#214 Nine endpoint groups (one per data category)
│   │   └── #215–#255 Individual endpoint issues (41 endpoints)
│
└── #195 Record Investigation History (Store historical data)
    └── #199–#205 and #157 Individual issues for storing each data type
```

- An **epic** describes one half of the work and why it matters.
- A **group** issue covers one category of endpoints: what they're for, the order to build them in, and the code they share.
- An **endpoint** issue holds the full spec for one API: parameters, response fields, status codes, tests and acceptance criteria. This is the level you pick up and implement.

Issues that only collect sub-issues have the `umbrella` label. The easier endpoints have the `good first issue` label.

## How to pick up an issue

1. Pick an endpoint or recording issue. If you're new to Watchdog, start with one labelled `good first issue`.
2. Check its **Dependencies** section. Most endpoints need the foundation issues ([#196](https://github.com/OneBusAway/watchdog/issues/196) and [#197](https://github.com/OneBusAway/watchdog/issues/197)) merged first.
3. Ask to be assigned, following the [issue assignment guidelines](Watchdog-Issue-Assignment-Guidelines).
4. For an endpoint issue, read [Investigation API: Understanding the Shared Foundation Before Implementing Endpoints](https://github.com/OneBusAway/watchdog/wiki/Investigation-API:-Understanding-the-Shared-Foundation-Before-Implementing-Endpoints) before you start. It explains the shared code every endpoint is built on and how to use it.
5. Implement it as specified. If something in the spec looks wrong or unclear, comment on the issue before changing it.

## Order of work

1. The database: PR [#192](https://github.com/OneBusAway/watchdog/pull/192). Done.
2. Foundation, done: [#196](https://github.com/OneBusAway/watchdog/issues/196) (shared plumbing) then [#197](https://github.com/OneBusAway/watchdog/issues/197) (authentication). [#198](https://github.com/OneBusAway/watchdog/issues/198) (indexes) is needed by the paginated episode lists.
3. Endpoints can then be built group by group. Tests insert their own rows, so endpoints don't wait for the recording work.
4. Recording runs in parallel. Endpoints return real data once the matching recording issue is merged.

## Epic: Investigation API ([#194](https://github.com/OneBusAway/watchdog/issues/194))

The **Status** columns below were last updated on 24 November 2026. The epic issues always show the current state.

### Foundation

| Issue | What it covers | Status |
|---|---|---|
| [#196](https://github.com/OneBusAway/watchdog/issues/196) | Shared plumbing every endpoint uses: transactions, parameters, errors, pagination, caching, `include`, metrics and test helpers | Done |
| [#197](https://github.com/OneBusAway/watchdog/issues/197) | Bearer-token authentication and route registration | Done |
| [#198](https://github.com/OneBusAway/watchdog/issues/198) | Database indexes for the episode list queries | Done |

### Entry point, servers, agencies and feeds ([#206](https://github.com/OneBusAway/watchdog/issues/206))

Before anyone can ask about history, they need a way in and the IDs everything else is keyed on. These endpoints are the starting point: the API root, the servers Watchdog monitors, their agencies, and every feed URL they've used. Clients use them to translate names they already know into the IDs the rest of the API expects.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E01 | `GET /v1/investigation` | [#215](https://github.com/OneBusAway/watchdog/issues/215) | Entry point. Lists every collection so clients can follow links. | Done |
| E02 | `GET /v1/servers` | [#216](https://github.com/OneBusAway/watchdog/issues/216) | Lists monitored servers. `?base_url=` finds a server's ID. | Done |
| E03 | `GET /v1/servers/{server_id}` | [#217](https://github.com/OneBusAway/watchdog/issues/217) | One server, with whether Watchdog still monitors it. | Done |
| E04 | `GET /v1/servers/{server_id}/agencies` | [#218](https://github.com/OneBusAway/watchdog/issues/218) | A server's agencies. `?external_agency_id=` finds an agency's ID. | Done |
| E05 | `GET /v1/agencies/{agency_id}` | [#219](https://github.com/OneBusAway/watchdog/issues/219) | One agency. | Done |
| E06 | `GET /v1/servers/{server_id}/vehicle-position-endpoints` | [#220](https://github.com/OneBusAway/watchdog/issues/220) | Every vehicle-position feed URL a server has used. | Done |
| E07 | `GET /v1/vehicle-position-endpoints/{endpoint_id}` | [#221](https://github.com/OneBusAway/watchdog/issues/221) | One feed URL, with whether it's still configured. | Open |

### Reported stops and trips ([#207](https://github.com/OneBusAway/watchdog/issues/207))

Investigations often start from a single ID someone pasted into a ticket. These endpoints find that stop or trip and list every time OBA reported it as unmatched, which is how an agency tells a one-off from a recurring problem.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E08 | `GET /v1/reported-stops` | [#222](https://github.com/OneBusAway/watchdog/issues/222) | Finds a reported stop by agency and OBA stop ID. | Done |
| E09 | `GET /v1/reported-stops/{reported_stop_id}` | [#223](https://github.com/OneBusAway/watchdog/issues/223) | One reported stop. | Done |
| E10 | `GET /v1/reported-stops/{reported_stop_id}/unmatched-stop-episodes` | [#224](https://github.com/OneBusAway/watchdog/issues/224) | Every unmatched episode of one stop (its history). | Done |
| E11 | `GET /v1/reported-trips` | [#225](https://github.com/OneBusAway/watchdog/issues/225) | Finds a reported trip by agency and OBA trip ID. | Done |
| E12 | `GET /v1/reported-trips/{reported_trip_id}` | [#226](https://github.com/OneBusAway/watchdog/issues/226) | One reported trip. | Done |
| E13 | `GET /v1/reported-trips/{reported_trip_id}/unmatched-trip-episodes` | [#227](https://github.com/OneBusAway/watchdog/issues/227) | Every unmatched episode of one trip (its history). | Done |

### Unmatched-stop episodes ([#208](https://github.com/OneBusAway/watchdog/issues/208))

Unmatched-stop alerts fire and clear on their own, often at night. By morning, OBA's `metrics.json` shows nothing and Prometheus only has a count. These endpoints bring back which stops were unmatched, when, and what the static GTFS said about them.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E14 | `GET /v1/unmatched-stop-episodes` | [#228](https://github.com/OneBusAway/watchdog/issues/228) | Lists unmatched-stop episodes by server, agency, time and status. | Done |
| E15 | `GET /v1/unmatched-stop-episodes/{episode_id}` | [#229](https://github.com/OneBusAway/watchdog/issues/229) | One unmatched-stop episode, with optional related data via `include`. | Done |
| E16 | `GET /v1/unmatched-stop-episodes/{episode_id}/static-contexts` | [#230](https://github.com/OneBusAway/watchdog/issues/230) | What Watchdog's static GTFS said about the stop during the episode. | Done |

### Unmatched-trip episodes and OBA responses ([#209](https://github.com/OneBusAway/watchdog/issues/209))

A drop in the trip-match ratio is one of the first signs that realtime data has gone wrong for an agency. These endpoints show which trips were behind it, whether they exist in the static GTFS, and the OBA responses that opened and closed each episode.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E17 | `GET /v1/unmatched-trip-episodes` | [#231](https://github.com/OneBusAway/watchdog/issues/231) | Lists unmatched-trip episodes by server, agency, time and status. | Done |
| E18 | `GET /v1/unmatched-trip-episodes/{episode_id}` | [#232](https://github.com/OneBusAway/watchdog/issues/232) | One unmatched-trip episode, with optional related data via `include`. | Done |
| E19 | `GET /v1/unmatched-trip-episodes/{episode_id}/static-contexts` | [#233](https://github.com/OneBusAway/watchdog/issues/233) | Whether the trip was in the static GTFS, and its route, service and block. | Done |
| E20 | `GET /v1/oba-metrics-responses/{response_id}` | [#234](https://github.com/OneBusAway/watchdog/issues/234) | The OBA response that opened or closed an episode, with its counts. | Done |

### Vehicles ([#210](https://github.com/OneBusAway/watchdog/issues/210))

Rider complaints and support tickets mention a vehicle number. These endpoints find that vehicle and show every anomaly it has had, so a one-off glitch can be told apart from a device that keeps failing.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E21 | `GET /v1/vehicles` | [#235](https://github.com/OneBusAway/watchdog/issues/235) | Finds a vehicle by its feed vehicle ID. | Done |
| E22 | `GET /v1/vehicles/{vehicle_entity_id}` | [#236](https://github.com/OneBusAway/watchdog/issues/236) | One vehicle. | Done |
| E23 | `GET /v1/vehicles/{vehicle_entity_id}/anomaly-episodes` | [#237](https://github.com/OneBusAway/watchdog/issues/237) | Every anomaly episode of one vehicle (its history). | Done |

### Vehicle anomaly episodes and evidence ([#211](https://github.com/OneBusAway/watchdog/issues/211))

When vehicles freeze on the map or move outside the operating boundaries, the aggregate metrics show that something is off but not which vehicles. These endpoints show the affected vehicles, the exact values the feed sent, the bounding box Watchdog checked against, and how each anomaly ended.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E24 | `GET /v1/vehicle-anomaly-episodes` | [#238](https://github.com/OneBusAway/watchdog/issues/238) | Lists vehicle anomaly episodes by type, feed, agency, time and status. | Done |
| E25 | `GET /v1/vehicle-anomaly-episodes/{episode_id}` | [#239](https://github.com/OneBusAway/watchdog/issues/239) | One vehicle anomaly episode, with optional related data via `include`. | Done |
| E26 | `GET /v1/vehicle-anomaly-episodes/{episode_id}/evidence` | [#240](https://github.com/OneBusAway/watchdog/issues/240) | The values Watchdog saw when the anomaly opened, changed and closed. | Open |
| E27 | `GET /v1/vehicle-position-evidence/{evidence_id}` | [#241](https://github.com/OneBusAway/watchdog/issues/241) | One evidence record with every stored value. | Done |
| E28 | `GET /v1/vehicle-position-responses/{response_id}` | [#242](https://github.com/OneBusAway/watchdog/issues/242) | One stored feed response: fetch time, header time, full or partial. | Open |
| E29 | `GET /v1/bounding-box-versions/{bounding_box_version_id}` | [#243](https://github.com/OneBusAway/watchdog/issues/243) | The bounding box Watchdog checked a vehicle against. | Open |

### Anomaly types and rule versions ([#212](https://github.com/OneBusAway/watchdog/issues/212))

Detection rules change over time. These endpoints show which rule and threshold flagged each anomaly and when each rule took effect, so a change in the numbers can be traced to the data or to the rules.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E30 | `GET /v1/vehicle-anomaly-types` | [#244](https://github.com/OneBusAway/watchdog/issues/244) | The vehicle anomaly types. | Done |
| E31 | `GET /v1/vehicle-anomaly-types/{anomaly_code}` | [#245](https://github.com/OneBusAway/watchdog/issues/245) | One anomaly type. | Done |
| E32 | `GET /v1/vehicle-anomaly-types/{anomaly_code}/rule-versions` | [#246](https://github.com/OneBusAway/watchdog/issues/246) | The rule history of one anomaly type. | Open |
| E33 | `GET /v1/vehicle-anomaly-rule-versions/{rule_version_id}` | [#247](https://github.com/OneBusAway/watchdog/issues/247) | The rule and threshold that flagged an episode. | Open |

### Static GTFS versions and sources ([#213](https://github.com/OneBusAway/watchdog/issues/213))

Static GTFS publications explain a lot of incidents. These endpoints show when Watchdog published each version, what it was built from, and whether a source's content actually changed.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E34 | `GET /v1/gtfs-static-versions` | [#248](https://github.com/OneBusAway/watchdog/issues/248) | The static GTFS versions Watchdog has published. | Open |
| E35 | `GET /v1/gtfs-static-versions/{gtfs_static_version_id}` | [#249](https://github.com/OneBusAway/watchdog/issues/249) | One static version, with its source files and agencies. | Done |
| E36 | `GET /v1/static-gtfs-sources/{source_id}` | [#250](https://github.com/OneBusAway/watchdog/issues/250) | One static GTFS source URL. | Open |
| E37 | `GET /v1/static-gtfs-sources/{source_id}/versions` | [#251](https://github.com/OneBusAway/watchdog/issues/251) | A source's content hash in each version, to see when it changed. | Open |

### Clusters and episode counts ([#214](https://github.com/OneBusAway/watchdog/issues/214))

Two views that summarise instead of listing: unmatched stops grouped by station and area at a given moment, and episode totals for a period. They're what agencies use for spotting hot spots and for regular data-quality reviews.

| ID | Endpoint | Issue | What it does | Status |
|---|---|---|---|---|
| E38 | `GET /v1/unmatched-stop-clusters` | [#252](https://github.com/OneBusAway/watchdog/issues/252) | Unmatched stops open at a given time, grouped by station and area. | Done |
| E39 | `GET /v1/cluster-schemes` | [#253](https://github.com/OneBusAway/watchdog/issues/253) | The rule sets used to cluster stops. | Done |
| E40 | `GET /v1/cluster-schemes/{scheme_version}` | [#254](https://github.com/OneBusAway/watchdog/issues/254) | One clustering rule set. | Done |
| E41 | `GET /v1/episode-counts` | [#255](https://github.com/OneBusAway/watchdog/issues/255) | How many episodes of each type opened, closed and are still open. | Done |

## Epic: Record investigation history ([#195](https://github.com/OneBusAway/watchdog/issues/195))

These issues make Watchdog save the history the API serves. Start with the identities and static versions, because everything else points at them.

All of them follow one rule: Watchdog keeps the open episodes in memory and compares every poll with them, so a poll where nothing opens or closes doesn't touch the database. The one exception is an open unmatched episode's last reported time, which is saved at most every 10 minutes, and also when the episode closes, when its server is removed and on clean shutdown. The reasons are in [D31](https://github.com/OneBusAway/watchdog/blob/main/docs/investigation-api.md#6-implementation-decisions).

| Issue | What it records or adds | Status |
|---|---|---|
| [#199](https://github.com/OneBusAway/watchdog/issues/199) | Identities: servers, agencies, feed URLs, vehicles, static sources, reported stops and trips | Done |
| [#200](https://github.com/OneBusAway/watchdog/issues/200) | Each published static GTFS version, with its source hashes, agencies and bounding boxes | Done |
| [#201](https://github.com/OneBusAway/watchdog/issues/201) | Unmatched-stop episodes from OBA's `metrics.json`, with stop context and cluster assignment | Open |
| [#157](https://github.com/OneBusAway/watchdog/issues/157) | Unmatched-trip episodes, with trip context | Open |
| [#205](https://github.com/OneBusAway/watchdog/issues/205) | Per-trip schedule data in memory: the trip index and the "was this trip scheduled to run?" check | Done |
| [#202](https://github.com/OneBusAway/watchdog/issues/202) | Vehicle anomaly episodes (stale timestamps, invalid coordinates, stopped out of bounds) with evidence | Open |
| [#203](https://github.com/OneBusAway/watchdog/issues/203) | Retention: deleting history older than 90 days, and handling removed servers | Open |
| [#204](https://github.com/OneBusAway/watchdog/issues/204) | Deployment: the production database, secrets, backups and an operations guide | Open |

## Finding your way around the Issues tab

The Issues tab lists every issue on its own, including all 41 endpoint issues, so the structure above is easy to lose there. A few things help:

1. **Start from the pinned issues.** The two epics, [#194](https://github.com/OneBusAway/watchdog/issues/194) and [#195](https://github.com/OneBusAway/watchdog/issues/195), are pinned at the top of the Issues tab. Each one lists its sub-issues and shows how many are done.
2. **Follow the umbrella issues.** Issues with the `umbrella` label only collect related sub-issues; they're not implemented themselves. Open one to see its parts:

| Issue | What it represents |
|---|---|
| [#156](https://github.com/OneBusAway/watchdog/issues/156) | The design: why Watchdog keeps investigation history and how. Its sub-issues are the two epics. |
| [#194](https://github.com/OneBusAway/watchdog/issues/194) | Epic: the read-only investigation API. Holds the foundation issues and the nine endpoint groups. |
| [#195](https://github.com/OneBusAway/watchdog/issues/195) | Epic: recording the history in PostgreSQL. Holds one issue per kind of data. |
| [#206](https://github.com/OneBusAway/watchdog/issues/206) | Endpoint group: entry point, servers, agencies and feeds (E01–E07) |
| [#207](https://github.com/OneBusAway/watchdog/issues/207) | Endpoint group: reported stops and trips (E08–E13) |
| [#208](https://github.com/OneBusAway/watchdog/issues/208) | Endpoint group: unmatched-stop episodes (E14–E16) |
| [#209](https://github.com/OneBusAway/watchdog/issues/209) | Endpoint group: unmatched-trip episodes and OBA responses (E17–E20) |
| [#210](https://github.com/OneBusAway/watchdog/issues/210) | Endpoint group: vehicles (E21–E23) |
| [#211](https://github.com/OneBusAway/watchdog/issues/211) | Endpoint group: vehicle anomaly episodes and evidence (E24–E29) |
| [#212](https://github.com/OneBusAway/watchdog/issues/212) | Endpoint group: anomaly types and rule versions (E30–E33) |
| [#213](https://github.com/OneBusAway/watchdog/issues/213) | Endpoint group: static GTFS versions and sources (E34–E37) |
| [#214](https://github.com/OneBusAway/watchdog/issues/214) | Endpoint group: clusters and episode counts (E38–E41) |

3. **Use these filters** to jump straight to the right list:
   - [All umbrella issues](https://github.com/OneBusAway/watchdog/issues?q=is%3Aopen%20label%3Aumbrella): the epics and groups, without the individual endpoints.
   - [Good first issues in this work](https://github.com/OneBusAway/watchdog/issues?q=is%3Aopen%20label%3A%22good%20first%20issue%22%20%22Investigation%20API%22%20in%3Atitle): the easier endpoint issues, a good place to start if you're new to Watchdog.
