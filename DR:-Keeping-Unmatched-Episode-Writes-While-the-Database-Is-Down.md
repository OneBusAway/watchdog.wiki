> **Status: pending.** This document compares the current design in [#596](https://github.com/OneBusAway/watchdog/pull/596) with an alternative. The goal is to decide whether to change the approach. The alternative isn't implemented yet.

## Context

Watchdog polls each OBA server's `/api/where/metrics.json` every 30 seconds by default and tracks unmatched stops and trips as episodes.

- A stop appearing in the response opens an episode.
- A stop disappearing closes it.
- While it remains unmatched, only its last-reported time is updated. This is saved every 10 minutes.

Open episodes are kept in memory and loaded from the database when Watchdog starts.

Before [#590](https://github.com/OneBusAway/watchdog/issues/590), failed writes were lost. The next successful poll recorded the changes using its own timestamp. This meant incorrect opening and closing times, and episodes that opened and closed during the outage were never recorded.

[#596](https://github.com/OneBusAway/watchdog/pull/596) fixes this by keeping failed work and retrying it when the database is back.

There are two approaches.

## Option 1: Keep the polls (current #596 design)

When a write fails, Watchdog queues the entire poll response with its original timestamp.

When retrying, it reloads the open episodes from the database and replays the queued polls in order.

```text
10:00  Stop 1 becomes unmatched  → poll queued
10:05  Stop 1 becomes matched    → poll queued

10:10  Database is back

       Reload open episodes
       Replay polls:
       10:00 → Open Stop 1
       10:05 → Close Stop 1
```

**Compaction:** Consecutive polls reporting the same unmatched IDs don't change anything, so only polls that change the IDs and the newest poll are kept.

**Queue limit:** The queue holds at most 100 polls per server. When full, the oldest poll is dropped. This can lose episodes that opened and closed entirely within the dropped period.

**Timeouts:** A poll is dropped after three write timeouts, so one poll cannot block the queue indefinitely. See [#597](https://github.com/OneBusAway/watchdog/issues/597).

**Safe retries:** Before replaying, Watchdog reloads open episodes from the database. If a previous attempt already committed, replaying it produces no changes.

## Problems with keeping the polls

**1. Two entries on the same server prevent compaction.**

A server-scoped entry and an agency entry can share the same episodes. A poll from one can affect what the other would write.

Because the compaction logic cannot safely compare polls across these entries, every poll stays in the queue. With both polling every 30 seconds, the 100-poll limit covers only about 25 minutes.

**2. Compaction is complex.**

Both review rounds on #596 found bugs in the compaction logic. They've been fixed, but the rules are still easy to break.

**3. Polls are expensive to store.**

Each queued entry contains the entire OBA response, even if only one stop changed. This makes increasing the queue limit or storing it on disk expensive.

## Option 2: Keep the writes (proposed alternative)

Instead of keeping entire polls, Watchdog keeps only the database writes they produce.

It continues comparing each poll with the open episodes in memory, even while the database is down. Memory is updated normally, but the resulting writes go into a queue instead of the database.

```text
10:00  Stop 1 becomes unmatched
       Memory: Open Stop 1
       Queue: Open at 10:00

10:00:30  Stop 1 still unmatched
          Nothing changes, nothing queued

10:05  Stop 1 becomes matched
       Memory: Close Stop 1
       Queue: Close at 10:05

10:10  Database is back
       Write both changes in order
```

There is no compaction. If nothing changes, nothing is queued.

This approach needs three changes.

### 1. Identify stops using OBA IDs

Today, closing an episode requires its database row ID. But an episode opened during an outage doesn't have a database ID yet.

Instead, queued writes identify stops using their server, agency, and OBA stop ID. The database ID is looked up when the write is executed.

A close simply means: close the open episode for this stop.

This works with the existing `unmatched_stop_one_open_per_entity` constraint, which allows only one open episode per stop.

### 2. Make writes safe to repeat

A write can commit successfully while Watchdog receives an error. Retrying it must not create duplicates.

The existing unique index handles duplicate episode opens with `ON CONFLICT DO NOTHING`.

However, the response associated with the write could still be stored twice. To prevent this, each write gets a generated ID, stored with a unique constraint in the database. A repeated write with the same ID is skipped.

This requires a migration. The response table has no natural unique key today.

### 3. Handle missing in-memory state

Normally, Watchdog loads open episodes from the database at startup.

But if it starts or restarts while the database is down, it doesn't know which episodes are already open.

The first queued write must therefore be a **full sync**, not a normal difference.

It says:

"These are the unmatched stops at this time."

When the database is back, Watchdog:
- Opens episodes for stops in the list that aren't already open.
- Closes episodes belonging to the relevant agencies that aren't in the list.

After that, memory and the database are in sync, and normal difference writes can continue.

### Queue limit and timeouts

The queue still needs a limit. When full, the two oldest writes are merged into one at the later timestamp.

As with dropping old polls, this can lose episodes that opened and closed entirely within the merged period.

However, writes contain only the IDs that changed, so increasing the limit is much cheaper.

The three-timeout limit also remains necessary to prevent a write from blocking the queue indefinitely.

## Comparison

| | Keep the polls | Keep the writes |
|---|---|---|
| Queued data | Entire responses | Only changes |
| Two entries on one server | No compaction | No special impact |
| Compaction | Complex rules | Not needed |
| Safe retries | Reload before replay | Unique write IDs |
| Starts while DB is down | Reload during retry | Requires full sync |
| Increasing queue limit | Expensive | Cheap |
| Disk storage later | Large responses | Small records |
| Restart during outage | Queue lost | Queue lost |
| Remaining work | Already merged in #596 | Rewrite + migration |

## Open questions

The decision is whether to replace the poll queue merged in #596 with the write queue. Both designs record history exactly until their queue fills. They differ in how long an outage they can cover before that happens.

Both queues grow only when something changes, so their reach is measured in changes, not time. With the current limit of 100:

- The poll queue holds about 50 changes, since each change keeps the poll that made it and the newest unchanged poll before the next one.
- The write queue holds 100 changes, one per poll that changed something.

The bigger difference is the cost of raising the limit. A queued poll holds a whole response, so a limit in the thousands would hold thousands of responses. A queued write holds only the IDs that changed, so a much larger limit costs little. For example, a server with 20 changes an hour is covered for about two and a half hours by the poll queue. The write queue covers it for five hours at a limit of 100, and for more than ten days at 5,000.

1. **How long should the history stay exact through a database outage?** If minutes to a couple of hours is enough, the current design already covers it and we'd keep it. If it should survive longer outages, the write queue is the way to get there.

2. **If the write queue is worth it, should it be done together with storing the queue on disk?** That's the question I asked separately. Both change how the queue is stored, so doing them together would avoid a second rewrite.
