# Problem Statement · Inventory & Warehouse Management

## Workflow constraint

Transfers disappear from view between dispatch and receipt, and partial receiving can inflate availability.

The key handoff is **dispatcher → receiver → controller**. The system must preserve enough context after each transition for the next operator to validate what happened.

## Where failure matters

Double receiving, negative stock, projection drift, inconsistent transfer balance can affect authoritative records or operator trust. In a role play, ask users to perform a recovery scenario before approving the interaction design.

## Acceptance outcome

A controller can trace 12 dispatched units to 8 received and 4 in transit without counting the same units twice.
