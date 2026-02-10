# Gamestate Vulnerabilities

This document outlines known and anticipated vulnerabilities in the Alpha Fixed Ruleset
related to game state integrity, determinism, and engine-level enforcement.

## Incomplete Formalization of Game State Transitions

**Description**  
The Alpha ruleset defines turn phases but does not formally model the game as a strict
state machine with explicitly legal transitions.

**Impact**  
Illegal or unreachable game states may occur (e.g. actions performed outside the
intended phase order).

**Priority**  
High

**Mitigation**  
Define an explicit state machine and enforce transitions at the engine level.

---

## Win Condition Timing Ambiguity

**Description**  
Win conditions are evaluated after the Combat Phase and End Phase, but edge cases
involving simultaneous creature destruction are not exhaustively defined.

**Impact**  
Inconsistent match outcomes or replay divergence in rare scenarios.

**Priority**  
High

**Mitigation**  
Explicitly define win condition evaluation order and tie-breaking rules.

---

## Combat Resolution Order

**Description**  
Combat damage is simultaneous, but the sequence of destruction, discard placement,
and win checks is not fully ordered.

**Impact**  
Non-deterministic behavior and inconsistent replays.

**Priority**  
High

**Mitigation**  
Introduce a deterministic combat resolution pipeline with a fixed evaluation order.

---

## Action Validation Boundaries

**Description**  
The ruleset defines allowed actions, but lacks a centralized engine-level validation
layer for enforcing legality.

**Impact**  
Invalid actions (overspending resources, illegal targets, multiple attacks per turn)
could corrupt game state.

**Priority**  
High

**Mitigation**  
Enforce all action legality checks within the game engine, independent of UI.

---

## Deterministic Replay Fragility

**Description**  
Determinism relies on seeded randomness, but not all sources of randomness or decision
ordering are explicitly enumerated.

**Impact**  
Replays may diverge after engine changes or ruleset updates.

**Priority**  
Medium

**Mitigation**  
Enumerate and centralize all random and ordered decision sources.

---

## Game State Serialization and Versioning

**Description**  
Ruleset versioning exists, but compatibility guarantees for serialized game states and
replays are not defined.

**Impact**  
Older replays or saved games may become invalid as the engine evolves.

**Priority**  
Medium

**Mitigation**  
Version serialized game state and enforce compatibility checks.

---

## Fixed Slot Battlefield Scalability

**Description**  
Core engine logic is tightly coupled to a fixed five-slot battlefield model.

**Impact**  
Future features such as movement or variable board sizes may require refactoring
core systems.

**Priority**  
Low–Medium

**Mitigation**  
Accept as intentional Alpha scope limitation.

---

## AI Decision Observability

**Description**  
AI behavior is deterministic but lacks traceability or decision logging.

**Impact**  
Difficult to debug AI behavior or investigate replay inconsistencies.

**Priority**  
Low

**Mitigation**  
Add optional decision tracing and debug logging for AI actions.

