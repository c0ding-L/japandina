# Foundation

Part of the [Japandina V1 scope](index.md).

### 1. Foundation · M1 · R3 · in-progress · needs a decision
The ground every feature stands on: stack, data model of the whole domain, the
admin and seller roles with personal accounts, the trail of admin actions, the
French only interface, the visual base, and a walking skeleton proving the
layers are connected.
**Done when:** the stack and data model are recorded in an Accepted spec; one
admin account and one seller account exist as separate accounts with no link
between them; every admin action is stored with its author and time; a thin
real slice runs end to end through every layer.
**Decisions:** D1, D11, D48, D143, D144, D145, D146, D149, D150, D152.
**Depends on:** nothing. **External:** none. **Open:** OQ22 (business, non
blocking); gap G-a (who creates accounts) in [index](index.md).
**Progress:** grilling report validated (G1).
- [x] Grilling report validated (G1): `docs/specs/0001-foundation/bilan-grilling.md`
- [ ] Write the spec: `/to-spec` (run by the founder)
- [ ] Design it (spec): `/architect foundation`, in a new session

### 2. Dev and test seed · M1 · R1
A technical tool that fills the development and throwaway test databases with
realistic data, so features and end to end tests can run. Never run in
production, and distinct from the sample data of feature 17.
**Done when:** one command fills an empty development or test database; it
refuses to run against a database that holds real data.
**Decisions:** none (technical; rules from `docs/coding-standards.md`).
**Depends on:** 1. **External:** none.
**Progress:** not started.
- [ ] Build it: `/develop dev and test seed`
