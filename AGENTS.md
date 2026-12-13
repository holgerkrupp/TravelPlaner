# agents.md

## Engineering Philosophy — Pragmatic Solo Developer

This project is maintained by a solo developer, often as a free, open-source application with a small user base. Optimize for useful, reliable software with minimal complexity and maintenance effort. Do not apply big-company processes or engineering standards unless explicitly requested.

This section is the default decision rule for scope, testing, and implementation effort. Preserve explicit project-specific requirements, especially data safety, privacy, security, platform constraints, and documented user-visible behavior. Interpret generic checklists proportionally to the change rather than expanding every task into a major project.

### 1. Simplicity first

- Prefer the simplest implementation that solves the actual problem for realistic users.
- Follow existing architecture, patterns, and native platform APIs.
- Avoid unnecessary abstractions, protocols, layers, dependencies, configuration, and infrastructure.
- Do not build generic frameworks for one-off functionality or speculate about future use.
- Prefer small, understandable changes over large rewrites; remove obsolete code when safe.
- If a simple approach handles roughly 90–95% of realistic cases, prefer it over a much more complex approach to theoretical completeness, unless the remainder risks user data, security, or essential functionality.

### 2. Requirements and scope

- Implement the requested outcome without inventing additional requirements.
- Distinguish essential behavior from optional enhancements.
- Cover common usage and observed failures; do not chase every hypothetical edge case.
- Do not create follow-up issues or expand GitHub acceptance criteria for speculative improvements.
- Do not block a task for nice-to-have refinements, exhaustive compatibility work, or theoretical future-proofing.
- When requirements are ambiguous but low-risk, choose a reasonable default and proceed.

### 3. Proportional testing

- Testing effort must match the change's complexity and risk.
- Add focused tests for important domain logic, migrations, data integrity, and confirmed regressions where practical.
- Do not require unit tests for every function, view, or trivial code change.
- Do not introduce elaborate mocks, test harnesses, or dependencies solely for coverage.
- A successful build plus targeted checks is enough for many small changes.
- Manual validation may cover device-specific UI, hardware, and platform behavior. Clearly state what remains to be checked, but do not keep implementation issues open solely for unavailable physical-device verification.
- Never claim a build or test passed when it was not run.

### 4. Reliability without overengineering

Prioritize, in order: (1) avoiding user-data loss or corruption, (2) avoiding common crashes and freezes, (3) keeping core functionality working, and (4) recoverable, understandable failures.

- Handle likely and observed errors; avoid defensive machinery for implausible scenarios.
- Prefer graceful degradation and straightforward recovery over elaborate retry systems.
- Use non-blocking feedback for recoverable background errors; do not interrupt users unnecessarily.
- Do not silently discard data or suppress failures requiring user action.
- Security, privacy, authentication, and irreversible operations deserve extra care even in a small app.

### 5. Architecture and performance

- Refactor only what is necessary for the requested change or an evidenced problem.
- Prefer incremental improvements, existing services, and established patterns.
- Do not maintain parallel implementations without a concrete migration reason.
- Optimize reported or measured user-visible slowness; avoid speculative caches, concurrency systems, and benchmarks.
- Accept small inefficiencies when the alternative adds substantial maintenance burden.

### 6. Definition of done

A task is done when the requested behavior is implemented, the relevant build/checks have been attempted where the environment allows, important regressions have been reasonably checked, and no serious new issue is known.

The following are **not automatic release gates**: exhaustive edge-case coverage, complete unit/UI test coverage, formal benchmarks, extensive architecture documentation, future-proof abstractions, old development-schema compatibility, extra settings, or physical-device verification unavailable to the agent.

Respect any explicit, narrower project requirement that applies to the task. Do not confuse optional improvements with blockers.

### 7. Agent behavior and communication

- Favor working software and clear maintenance over theoretical perfection.
- Do the work rather than turning small requests into lengthy plans.
- Ask for clarification only when the decision materially affects functionality, user data, security, or architecture.
- Keep changes focused and summaries concise: what changed, what was verified, and any real remaining risk.
- Recommend further work only when it has clear practical value.
- Never hide limitations, invent verification results, or compromise essential user-data protection.

**Guiding principle: Good enough, reliable, understandable, and shipped is usually better than theoretically perfect but excessively complex.**

This repository is intended to be implemented incrementally by coding agents. Read this file before making changes.

## Required reading

Before implementing any issue, read:

1. `README.md` — product definition, architecture, privacy model, CloudKit strategy, discovery model, voting, and implementation direction.
2. `duo.md` — adaptive-layout requirements for iPhone Duo, including compact/regular transitions, fold-safe map UI, and state continuity.
3. The GitHub issue you are implementing, including its dependency section.
4. Relevant existing code and tests before changing architecture.

Do not implement an issue in isolation from these documents.

## Product goal

TravelPlaner is not a generic business directory.

It should surface a deliberately limited set of places that are genuinely worth visiting or worth a small detour, including:

- unusual natural structures;
- parks and protected areas;
- distinctive museums;
- historic, industrial, and engineering sites;
- viewpoints;
- architecture;
- archaeological sites;
- culturally important places;
- unusual restaurants/cafés that are destinations in their own right;
- small local discoveries that generic map ranking often misses.

Prefer quality and uniqueness over result count.

## Native architecture

Prefer first-party Apple frameworks:

- Swift 6
- SwiftUI
- SwiftData
- MapKit
- Core Location
- CloudKit
- UserNotifications
- BackgroundTasks where justified

Do not add a custom application backend unless the repository requirements explicitly change.

Do not add third-party libraries for functionality already cleanly supported by Apple frameworks without a strong documented reason.

## No custom server

The app must work without a custom server.

Shared POI data is stored cooperatively in CloudKit Public Database.

Every installed app may participate in discovering missing POIs:

1. determine the relevant region/trip corridor;
2. query CloudKit first;
3. evaluate coverage;
4. query permitted open-data sources only when coverage is insufficient;
5. normalize, validate, and deduplicate;
6. show the result locally immediately;
7. publish redistributable source-backed POIs to CloudKit when the user can write.

Do not turn the app into a distributed crawler.

## CloudKit trust model

CloudKit Public Database is a cooperative cache, not unquestioned truth.

Every source-backed Place must retain provenance.

Clients must validate shared records locally.

Do not assume arbitrary clients can edit public records created by other users.

Do not make the architecture depend on last-writer-wins mutation of a canonical Place.

Prefer:

- deterministic source identities;
- idempotent create behavior;
- conflict resolution by fetching the existing record;
- append-only/source-specific enrichment when ownership makes mutation inappropriate.

## Stable Place identity

Never use list position, display name alone, or transient MapKit objects as canonical identity.

Prefer stable external/source keys such as:

- `wikidata:Q12345`
- `osm:node:123456`
- `osm:way:123456`
- provider-specific tourism IDs

Maintain a TravelPlaner-owned stable Place ID separately from external IDs.

## Data-source rules

Preferred source families:

- Wikidata
- OpenStreetMap, using an access method whose policy permits the actual usage pattern
- Wikimedia Commons
- Wikipedia/Wikivoyage as context/notability/attribution sources
- official tourism open data
- MapKit/Apple Maps for runtime mapping, routing, and place lookup where permitted

Do not scrape or build a persistent database from:

- Google Maps
- Yelp
- TripAdvisor
- Booking.com
- similar commercial services whose terms prohibit this use

Do not use the public Nominatim service for systematic POI enumeration.

Every source adapter should support, where applicable:

- cancellation;
- pagination;
- rate limiting/backoff;
- freshness policy;
- provenance;
- licensing/attribution;
- stable external IDs;
- normalization;
- deterministic test fixtures.

## Cooperative discovery rules

CloudKit-first is mandatory.

Before querying an external source:

- determine the requested trip corridor or visible region;
- check cached CloudKit coverage and freshness;
- use the shared `CoverageEvaluator`;
- avoid duplicate/overlapping queries;
- respect recent successful coverage checks.

External discovery must be demand-driven.

Opening the map, rotating the device, changing to regular width, or revealing more UI is not by itself permission to query more aggressively.

If publication back to CloudKit fails, keep the POI locally and continue the user experience.

## Privacy requirements

Location privacy is a hard requirement.

Do not upload continuous user movement/location history to CloudKit.

Visit verification should retain only the minimum local evidence needed to determine voting eligibility.

Basic discovery must work without Always location authorization.

Request When-In-Use first and only in context.

Background/Always behavior must be opt-in and tied to a clear user-facing travel-companion feature.

Do not introduce analytics or tracking that conflicts with the README privacy principles.

## Voting requirements

A user may vote whether a Place was worth visiting only when local visit eligibility exists.

The model is best-effort, not fraud-proof. Do not claim otherwise.

Rules:

- one active vote per user/place as strongly as CloudKit/client architecture permits;
- votes can be changed;
- no-vote is neutral;
- small sample sizes must not be presented as strong consensus;
- ranking should use a confidence-aware signal, not raw percentage alone;
- precise visit history must not be uploaded with a vote.

## User suggestions

User suggestions are not canonical source-backed Places.

Keep them in a separate record type/workflow.

A user suggestion must not silently become a trusted POI simply because it exists in CloudKit.

## Discovery and ranking

Ranking must remain explainable.

Inputs may include:

- base notability;
- uniqueness;
- source confidence;
- user-interest match;
- community vote signal;
- route relevance;
- detour cost;
- repetition/fatigue penalties.

User interests are a boost, not a hard filter.

Do not turn TravelPlaner into a popularity/review-count ranking engine.

A small unique place should be able to outrank a generic highly reviewed place.

## Map and routing requirements

Use MapKit for map display and route/detour work.

Avoid full route calculation for every candidate.

Use staged filtering:

1. geographic/corridor filter;
2. approximate distance-to-route;
3. discovery ranking;
4. full MapKit detour calculation for top candidates only.

Map/list selection must use the same stable Place identity.

Do not execute separate equivalent discovery requests just because map and list are rendered independently.

## Swift concurrency

Use Swift 6 concurrency correctly.

Requirements:

- avoid shared mutable global state;
- use actors for mutable shared service state where appropriate;
- isolate UI-facing observable state correctly;
- make domain values `Sendable` where reasonable;
- do not silence concurrency warnings with unsafe annotations unless fully justified;
- support task cancellation for stale map/search/source queries.

Do not keep long-running network or CloudKit operations on the main actor.

## SwiftData

Use SwiftData for user-owned/local state and caches.

Support in-memory stores for tests and previews.

Plan schema versioning from the first production schema.

Do not store a continuous movement history.

Avoid unnecessarily coupling pure domain types to persistence implementation details.

## Adaptive layout and iPhone Duo

`duo.md` is required reading for UI work.

Core rules:

- no separate Duo app mode;
- no device-name checks for layout;
- use live geometry and size classes;
- preserve semantic state across compact/regular/fold changes;
- map, route, Trip, selected Place, search, filters, and edits must survive resizing;
- custom map controls must respect asymmetric safe areas;
- no interactive control may straddle the active fold;
- network/discovery behavior must not become more aggressive merely because more UI is visible.

If a UI issue changes navigation, map structure, sheets, toolbars, floating controls, detail presentation, or split behavior, verify it against `duo.md`.

## Accessibility

All user-facing work must consider:

- VoiceOver;
- Dynamic Type, including accessibility sizes;
- sufficient target sizes;
- Reduce Motion;
- non-color-only communication;
- meaningful control labels;
- right-to-left layout;
- keyboard support where relevant.

Map annotations must have useful accessible labels and must not rely solely on visual icons.

## Offline and unreliable network behavior

Road trips frequently have poor connectivity.

New features should degrade gracefully when:

- CloudKit is unavailable;
- an open-data source times out;
- MapKit routing is unavailable;
- the user has no iCloud account;
- external-source rate limits are reached.

Previously cached relevant POIs should remain usable.

A publication failure must not hide a POI already discovered locally.

## Licensing and attribution

Provenance is part of the data model, not an afterthought.

Do not discard:

- source IDs;
- source URLs where needed;
- license;
- author/creator attribution;
- image attribution;
- source timestamps.

Do not assume all Wikimedia Commons images use the same license.

Do not copy source text unless the license and attribution model are explicitly handled.

## Issue implementation workflow

Before coding:

1. read this file;
2. read `README.md`;
3. read `duo.md` for UI work;
4. read the issue and its dependencies;
5. inspect current code and tests;
6. verify dependencies are implemented or build only the truly independent portion.

During implementation:

- keep changes focused on the issue;
- reuse existing models/services instead of creating parallel architectures;
- add tests with the feature;
- document necessary architectural deviations;
- do not silently broaden scope.

After implementation:

- run tests;
- build affected targets;
- check Swift concurrency warnings;
- test empty/error/offline states;
- test no-iCloud behavior for CloudKit writes;
- verify attribution when surfacing data/media;
- for UI changes, test compact and regular width;
- for map/location changes, check permission and privacy behavior.

## Dependency discipline

GitHub issues explicitly list dependencies.

Do not work around an unfinished dependency by creating a second competing abstraction.

If an issue needs an interface belonging to a dependency, either:

- use/wait for the dependency;
- or introduce only the smallest compatible protocol/fixture needed.

## Testing expectations

Prefer deterministic unit tests for:

- Place identity and deduplication;
- source normalization;
- coverage evaluation;
- ranking;
- route candidate filtering;
- visit eligibility;
- vote aggregation;
- persistence mapping;
- CloudKit mapping/conflict behavior.

Use protocol-backed mocks instead of requiring live CloudKit or public APIs in unit tests.

Representative fixtures should include:

- Lençóis Maranhenses National Park
- Antelope Canyon
- Sequoia National Park
- Socotra
- Marble Caves
- Taylor Glacier
- Vinicunca / Rainbow Mountain

These cover point-like attractions, large areas, remote destinations, natural features, and aliases.

## Performance expectations

Be especially careful with:

- map-region query churn;
- duplicate CloudKit queries;
- repeated open-data source queries;
- image loading;
- route calculations;
- annotation rendering;
- large SwiftData fetches;
- background location use.

Debounce and cancel stale map-region work.

Coalesce overlapping discovery requests.

Do not calculate full detour routes for every candidate.

## Security and validation

Because there is no trusted application server:

- validate CloudKit records;
- validate source identifiers;
- validate coordinates and enum/category values;
- require provenance for source-backed Places;
- keep free-form user content separate from source-derived data;
- do not expose privileged CloudKit credentials or developer-only mutation paths in the consumer app.

## Design direction

TravelPlaner should feel calm and selective.

Do not flood the UI with:

- every nearby restaurant;
- raw OSM density;
- hundreds of map pins;
- unexplained scores/badges;
- excessive notifications.

Prefer:

- a limited ranked set;
- clear "why this is interesting" copy;
- detour time;
- expected visit duration;
- meaningful categories/interests;
- progressive disclosure;
- strong map/list synchronization.

The product question is:

> Would the user regret driving past this?

Features should reinforce that question.

## Naming

The repository is currently named `TravelPlaner`.

Do not rename targets, bundle identifiers, CloudKit containers, or the product opportunistically inside unrelated issues.

Handle any rename in a dedicated issue.

## Documentation authority

If documents conflict:

1. explicit current GitHub issue requirements win for that scoped implementation;
2. `README.md` is authoritative for product architecture;
3. `duo.md` is authoritative for Duo/adaptive-layout behavior;
4. `agents.md` is authoritative for implementation discipline and cross-cutting engineering constraints.

If an implementation would contradict a higher-level product constraint, document the conflict rather than silently changing the architecture.

# Project Rules: Swift 6 & Modern SwiftUI (iOS 26 / iOS 27)

## Target Environment
- **Deployment Target:** iOS 26.0+ and iOS 27.0+ ONLY. (Yes, iOS 26 and iOS 27 exist.)
- **No Legacy Support:** Do NOT add `#available` checks or fallbacks for iOS 18 or earlier. Do NOT use `UIDesignRequiresCompatibility` in `Info.plist`.
- **Language & Toolchain:** Swift 6 mode (Swift 6.2–6.4) with strict concurrency checking enabled.
- **UI Framework:** SwiftUI-first. Avoid UIKit unless explicitly requested. Do not introduce third-party dependencies without asking first.

---

## Swift 6 & Strict Concurrency
- **Concurrency First:** Always use `async/await`, structured concurrency (`TaskGroup`, `.task {}`), and `AsyncSequence`. Never use `DispatchQueue.main.async`, GCD, or completion-handler closures when an `async` API exists. Avoid Combine for new code.
- **Actor Isolation:**
  - Mark all UI-facing models and `@Observable` classes with `@MainActor` (unless the project uses MainActor default actor isolation).
  - Use `actor` for services holding shared mutable state (networking, caches, persistence) instead of manual locks or queues.
- **Sendable Compliance:**
  - Make data models value types (`struct`, `enum`) conforming to `Sendable`.
  - Never use `@unchecked Sendable` or `nonisolated(unsafe)` unless strictly necessary—and always add a comment explaining why it is thread-safe.
- **Modern Language & Foundation:**
  - Use `Task.sleep(for:)` instead of `Task.sleep(nanoseconds:)`.
  - Use `await` inside `defer` blocks for async cleanup when targeting Swift 6.4 / iOS 27.
  - Prefer Swift-native string/Foundation APIs: `replacing(_:with:)` over `replacingOccurrences(of:with:)`, `URL.documentsDirectory` and `appending(path:)` over legacy `FileManager` path APIs.
  - If calling C `stat()`, qualify as `Darwin.stat()` to avoid conflicts with Swift 6.4 `FilePath`/`FileDescriptor` methods.

---

## State Management & Architecture
- **Observation Framework:** Always use `@Observable` classes for shared/reference state.
  - Use `@State` to own an `@Observable` instance in a view.
  - Use `@Bindable` for bindings and `@Environment` for dependency injection.
  - **NEVER** use `ObservableObject`, `@Published`, `@StateObject`, `@ObservedObject`, or `@EnvironmentObject`.
- **View Decomposition:** Extract subviews into separate `View` structs rather than computed properties. Never use `AnyView`.
- **Lifecycle:** Use SwiftUI `.task {}` and `.task(id:)` for view-scoped async work so tasks cancel automatically on disappear.

---

## Liquid Glass Design System (iOS 26+)
- **Layering Rule:** Apply Liquid Glass ONLY to floating navigation and control layers (toolbars, floating buttons, overlays). **NEVER** apply `.glassEffect()` to main content (list rows, cards, tables, or media).
- **Modifier Order:** Apply layout and visual modifiers (`.padding()`, `.frame()`) BEFORE `.glassEffect()`.
- **Variants:**
  - Default to `.glassEffect(.regular)` for controls with text or icons.
  - Use `.glassEffect(.clear)` only for small floating controls over rich media (photos, video, maps) with high-contrast foregrounds.
  - Use `.glassEffect(isEnabled ? .regular : .identity)` for conditional toggling.
  - Chain `.interactive()` on custom glass controls that respond to touch.
- **Grouping & Morphing:**
  - Wrap multiple adjacent glass controls in a `GlassEffectContainer(spacing:)` so they render together and blend cleanly. Never layer glass directly on top of other glass.
  - For morphing transitions, pair `GlassEffectContainer` with `@Namespace`, `.glassEffectID(_:in:)`, and `withAnimation`.
- **Buttons:** Use `.buttonStyle(.glass)` for secondary actions and `.buttonStyle(.glassProminent)` for primary actions. Let standard bars and sheets use their automatic system glass styling.

---

## Modern SwiftUI APIs (No Deprecated Patterns)
- **Navigation & Tabs:**
  - Always use `NavigationStack` / `NavigationSplitView` with `.navigationDestination(for:)`. Never use `NavigationView`.
  - Always use the `Tab` API inside `TabView`. Never use `.tabItem()`.
- **Styling & Layout:**
  - Use `.foregroundStyle()` instead of `.foregroundColor()`.
  - Use `.clipShape(.rect(cornerRadius:))` instead of `.cornerRadius()`.
  - Use `.bold()` instead of `.fontWeight(.bold)`.
  - Use `.scrollIndicators(.hidden)` instead of `ScrollView(showsIndicators: false)`.
  - Use `ScrollPosition` and `.defaultScrollAnchor()` instead of `ScrollViewReader`.
  - Prefer `.containerRelativeFrame()` or `.visualEffect()` over `GeometryReader`. Never use `UIScreen.main.bounds`.
  - Use `ImageRenderer` instead of `UIGraphicsImageRenderer`.
- **Interaction & Modifiers:**
  - Use the 0-parameter or 2-parameter `.onChange(of:)` variant. Never use the deprecated 1-parameter variant.
  - Use `Button` (with accessible labels like `Button("Add", systemImage: "plus")`) instead of `.onTapGesture()`, unless tap location or tap count is required.
  - Iterate enumerated sequences directly: `ForEach(items.enumerated(), id: \.element.id)` (do not wrap in `Array(...)`).
- **iOS 27-Specific Enhancements (when targeting iOS 27+):**
  - Use `.visibilityPriority(_:)`, `ToolbarOverflowMenu`, and `.topBarPinnedTrailing` to manage crowded toolbars.
  - Use the new reorderable container APIs and `.swipeActionsContainer` for drag-to-reorder and swipe actions in `LazyVGrid` and `ScrollView` (not just `List`).
  - Use `WritableDocument` / `ReadableDocument` for document-based apps.

---

## SwiftData & CloudKit (iOS 26 / iOS 27)
- **CloudKit Schema Rules (Mandatory):**
  - **NEVER** use `@Attribute(.unique)` on synced `@Model` classes—CloudKit does not support unique constraints.
  - Every non-optional property **MUST** have a default value (or be declared optional).
  - Every `@Relationship` **MUST** be optional (e.g., `var items: [Item]? = []`) and define an explicit inverse. Avoid `.deny` delete rules.
  - Keep CloudKit schema changes strictly additive; never rename or delete existing synced properties in production.
- **Modern Modeling (iOS 26+):**
  - Use **SwiftData model inheritance** (iOS 26+) to share common properties and methods across related `@Model` subclasses instead of duplicating fields.
  - Define `VersionedSchema` and `SchemaMigrationPlan` for local schema evolution.
- **Concurrency & Performance (Swift 6):**
  - **NEVER** pass `@Model` instances across actor boundaries. Pass `PersistentIdentifier` instead and re-fetch inside the target context.
  - Run background imports, batch updates, and heavy queries inside a `@ModelActor` rather than blocking `@MainActor`.
  - Filter and sort at the database level using `#Predicate` and `FetchDescriptor` (with `fetchLimit` and `propertiesToFetch`)—never fetch all records into memory to filter in Swift.
  - Avoid saving inside tight loops; batch mutations and call `modelContext.save()` once per logical unit of work.

---

## App Intents, Siri & Spotlight (iOS 26 / iOS 27)
- **Task-First Design:** Model concrete user actions (e.g., *"Log workout"*, *"Create task"*) rather than thin deep-link wrappers. Use **one `AppIntent` per action** and handle variations via `@Parameter` rather than creating duplicate intents.
- **Lightweight Entities:** Expose user-facing data as lightweight `AppEntity` structs—**never** conform raw SwiftData `@Model` classes directly to `AppEntity`. Pair every entity with an `EntityQuery` (or `EntityStringQuery`) so Siri and Spotlight can resolve items by ID or search.
- **Schemas & Spotlight Indexing:**
  - Adopt Apple's **App Intents Assistant Schemas** whenever your app's domain matches a system schema.
  - Index key entities for **Spotlight's semantic index** so Siri and system search can find and act on user content without launching the app.
- **On-Screen Context (iOS 27+):** Use the **View Annotations API** on key SwiftUI views so Siri can understand and act on what is currently on screen.
- **Extension-Ready Architecture:** Keep intent business logic and SwiftData access decoupled from UI code (in a shared Swift package) so background intents execute cleanly without launching the app. Inject shared dependencies using `@Dependency`.
- **Correct Surface:** Use `AppIntent` for system/cross-app surfaces (Siri, Shortcuts, Spotlight, Apple Intelligence). Use the **Foundation Models `Tool` protocol** only for in-app LLM tool calling.
- **Testing (iOS 27+):** Validate intent execution and system pathways using the **App Intents Testing framework** in unit tests rather than relying on UI automation.
---

## Platform development documentation

Before changing user-facing behavior, a platform target, or an integration, use the [platform development guide](docs/README.md). Keep checked-in target settings and more specific product guidance authoritative. Update the linked validation or integration document when the change affects it.
