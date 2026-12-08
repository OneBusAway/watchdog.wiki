Welcome to the Watchdog wiki. Watchdog monitors OneBusAway servers and their GTFS feeds and exports the results as Prometheus metrics. These pages cover how we work on it and the design decisions behind it.

## Contributing

- [Watchdog Issue Assignment Guidelines](Watchdog-Issue-Assignment-Guidelines): how to ask for an issue, and how many you can take at a time.
- [Watchdog Investigation History: What We're Building and How to Contribute](https://github.com/OneBusAway/watchdog/wiki/Watchdog-Investigation-History:-What-We're-Building-and-How-to-Contribute): the investigation history work, how its issues are organised, and where to start.
- [Investigation API: Understanding the Shared Foundation Before Implementing Endpoints](https://github.com/OneBusAway/watchdog/wiki/Investigation-API:-Understanding-the-Shared-Foundation-Before-Implementing-Endpoints): the shared code every Investigation API endpoint is built on, why it exists, and how to use it.
- [End-to-End Testing: Understanding the Feed Simulator and Test Suite](https://github.com/OneBusAway/watchdog/wiki/End-to-End-Testing:-Understanding-the-Feed-Simulator-and-Test-Suite): how the end-to-end suite tests Watchdog against simulated agencies, how to run it, and how to add a case.

## Design records

- [ADR 0001: Durable Historical Investigation Storage](https://github.com/OneBusAway/watchdog/blob/main/docs/adr/0001-durable-historical-investigation-storage.md): why Watchdog keeps investigation history in PostgreSQL instead of Prometheus, what it stores, and the decisions behind it.
- [DR (pending): Keeping Unmatched-Episode Writes While the Database Is Down](https://github.com/OneBusAway/watchdog/wiki/DR:-Keeping-Unmatched-Episode-Writes-While-the-Database-Is-Down): two ways to keep failed investigation history writes until the database is back, and the question that decides between them.

## Elsewhere

- [README](https://github.com/OneBusAway/watchdog#readme): setup and running Watchdog.
- [Metrics guide](https://github.com/OneBusAway/watchdog/blob/main/docs/METRICS.md): every metric Watchdog exports and how to read it.
