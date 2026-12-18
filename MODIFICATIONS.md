# Modifications to DDDSample

This fork (`kdavenpo/dddsample-core`) is the starting system of the main study, Cargo Tracking, for a CS 8674 master's project. The analysis, data and decisions are in [kdavenpo/cs8674-project](https://github.com/kdavenpo/cs8674-project). Numbers such as "DECISIONS 47" refer to that repository's `docs/DECISIONS.md`.

Upstream: [citerus/dddsample-core](https://github.com/citerus/dddsample-core), MIT License (see `LICENSE.md`). Every change below is on top of upstream commit `d8b896254ed4e18ba8117dcd5bf9a54708bdeaaf` (Merge pull request #197, 2025-06-02). The `master` branch is upstream, unchanged.

## Branches

| Branch | What it is |
|---|---|
| `subject-system` | The starting system (C0) that was analyzed: DDDSample with pathfinder as its own app, plus request IDs and an access log for the data-collection run |
| `c0-deployment` | `subject-system` with one fix so it runs with the broker in its own container. The baseline for the deployment |
| `c3-deployment` | `subject-system` with the code and scripts that deploy a decomposition as separate services. Used to deploy C3 |

## Commits

| Commit | Branch | Change |
|---|---|---|
| `257299b` | all three | Pathfinder split into its own app, called over HTTP |
| `4c65403` | all three | Request IDs and a `subject` profile for the data-collection run |
| `8f430b1` | `c0-deployment` | Queue messages trust `java.time` |
| `6d5fa9a` | `c3-deployment` | Deploy a decomposition: one jar wired per service, router, seed step |
| `db55f9a` | `c3-deployment` | Queue messages trust `java.time`. Wait for every service before a run |
| `1d67474` | `c3-deployment` | A ping for the call cost. One measured run per script |

## 1. Pathfinder as its own app (`257299b`, DECISIONS 24 and 47)

DDDSample's own notes describe `com.pathfinder` as a separate application kept in the source tree for convenience. It now runs as one.

- **Added** `pathfinder/`: its own Spring Boot app on port 8081, with `internal/` and `config/` moved unchanged and one endpoint, `GET /paths`.
- **Added** `PathfinderClient`, which implements `GraphTraversalService` over HTTP, at the address in `pathfinder.url` (`application.yml`). `ExternalRoutingService` is unchanged.
- `TransitPath` and `TransitEdge` gain `@JsonCreator` so they can be read from JSON.
- **Tests:** `ExternalRoutingServiceTest` uses a fixed path instead of pathfinder's internal classes. A new `PathControllerTest` checks the endpoint. Cargo's tests give the same result as on `master` (131 run, 0 failures, 3 skipped), with pathfinder running.

## 2. Request IDs and the `subject` profile (`4c65403`, DECISIONS 37 and 54)

- **Added** `RequestIds` in both apps. Each request gets an ID, or keeps the one it arrives with, and cargo's pathfinder client passes it on. This separates calls between the two apps from requests from outside.
- **Added** `application-subject.yml` in both apps (`--spring.profiles.active=subject`). It writes a Tomcat access log to `logs/`, one line per request with the endpoint template and request ID, and turns off SQL and debug logging on the console.
- Both are configuration classes, which the static extractor leaves out, so the analyzed code is the same as after step 1.

## 3. Deployment fixes and code (`c0-deployment`, `c3-deployment`, DECISIONS 65)

- **Both branches:** `InfrastructureMessagingJmsConfig` adds `java.time` to the trusted packages. With the broker in its own container, a queued message is deserialized, and its dates are `java.time` types.
- **`c3-deployment` only:** the package `se.citerus.dddsample.split` runs each service from the same jar, with its own `split-service-<n>.properties`. A bean another service owns is replaced by an HTTP client of the same type. Queue listeners and the upload scanner run only in the service that owns them.
- **`c3-deployment` only, changes to existing code:** the booking facade gets its itinerary assembler injected instead of creating it. The sample data can be switched off (`dddsample.sample-data`). The pom compiles in pathfinder's `internal` package and adds Jackson's Hibernate module.
- **`c3-deployment` only:** `deploy/` holds the Dockerfile, the Compose files for C0 and C3, the router settings and the PowerShell scripts. See `deploy/README.md`.

## What is unchanged

- No domain class was changed. The database, the queues and the web pages are upstream's.
- On `subject-system`, cargo keeps its in-memory database, embedded broker, port 8080 and `/dddsample` path.

## Run (`subject-system`)

Pathfinder first, then cargo, from the repository root:

```
.\mvnw -f pathfinder\pom.xml spring-boot:run
.\mvnw spring-boot:run
```

For a data-collection run, build the jars and start each with `--spring.profiles.active=subject`. To deploy C0 or C3, see `deploy/README.md` on `c3-deployment`.
