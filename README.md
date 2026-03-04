# ADHD-Attention-Architecture
ADHD-Attention-Architecture is a Clarinet smart contract project that models an intentionally chaotic work-routing system. The contracts simulate how requests can be over-prioritized, delayed by edge-case exploration, or diverted into low-impact tasks. The goal is to provide a simple but realistic on-chain structure for tracking request flow, scheduling pressure, and execution outcomes.

## Core idea
The system represents a coordination layer where:
- Requests are registered with metadata and urgency.
- A scheduler decides what should be handled next.
- Execution records keep an auditable history of what happened.
- Metrics summarize focus drift, queue health, and completion behavior.

This project keeps the implementation straightforward and avoids unnecessary abstractions.

## Design constraints
- Built entirely with Clarity contracts in `contracts/`.
- No cross-contract calls.
- No traits.
- Clear data maps and lightweight validation.
- Public read functions for visibility and debugging.

## Planned contracts (development branch)
- `shiny-new-tech-adopter`: request intake and novelty-driven prioritization model.
- `rabbit-hole-request-handler`: processing timeline and edge-case detour tracker.

## Data model overview
The contracts are designed around basic Clarity primitives:
- `uint` counters for IDs and metrics.
- `bool` status markers.
- `principal` ownership and actor attribution.
- fixed-length `string-ascii` and `string-utf8` for labels and notes.
- tuple records in maps for structured state.

This approach keeps state explicit and easy to query.

## High-level flow
1. A user submits a request with a short label and context.
2. The contract validates the input and stores a structured record.
3. Scheduler-style functions update prioritization markers.
4. Handler functions record start/completion and detour depth.
5. Read-only functions expose queue and metrics snapshots.

## Project structure
- `Clarinet.toml`: project configuration.
- `contracts/`: Clarity source files.
- `tests/`: test stubs and future test suite.
- `settings/`: network profiles for local and remote targets.
- `package.json`: test tooling and scripts.

## Local development
### Prerequisites
- Clarinet installed and available in PATH.
- Node.js tooling available for test scripts.
- Git and GitHub CLI for repository and PR workflow.

### Common commands
- Validate contracts:
  - `clarinet check`
- Create a new contract scaffold:
  - `clarinet contract new <contract-name>`
- Run tests:
  - `npm test`

## Branching strategy
- `main` contains initialization artifacts and core project documentation.
- `development` contains active contract development work.

This keeps the default branch clean and makes contract iterations easy to review through pull requests.

## Quality expectations
- Contracts must compile with `clarinet check`.
- Function naming should remain descriptive and consistent.
- Keep business logic explicit over cleverness.
- Favor deterministic behavior and clear error constants.

## Future extension points
- Add richer scoring formulas for scheduling behavior.
- Expand metrics to include per-actor completion patterns.
- Add dedicated integration tests for queue lifecycle transitions.
- Introduce stricter role-based controls if governance is required.

## License
This repository currently uses the default package metadata license field and can be updated to a preferred license policy later.
