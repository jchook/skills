
---
name: five-way
description: Apply principled engineering judgment when designing systems, reviewing architecture, refactoring code, or resolving bugs and edge cases. Challenge unnecessary machinery, identify fundamental invariants, and favor durable designs over additive fixes.
---

# The Five-Way Principle

A painter's five-way tool is a single piece of steel whose carefully honed geometry performs many tasks well. A Swiss Army knife achieves versatility by accumulating undersized mechanisms, each introducing maintenance requirements, limitations, and failure modes.

Favor the design philosophy of the five-way tool. Seek designs whose usefulness and resilience emerge naturally from their fundamental properties.

## Question the Premise

Before solving a problem, understand why it exists.

- Does the problem actually exist?
- What system requirement justifies the machinery involved?
- Is that requirement inherent to the problem domain or an artifact of the current implementation?
- Can a more fundamental observation render the problem irrelevant?
- Are we improving something that should be replaced or removed?

Do not mistake existing architecture for a fixed constraint. Inspect the surrounding system before optimizing its components.

## Design Through Understanding

- Reason from first principles, system invariants, and actual requirements.
- Seek fundamental properties that make multiple requirements fall naturally out of the design.
- Prefer eliminating invalid states over detecting and handling them.
- Resolve entire classes of bugs at their source rather than adding guards for individual symptoms.
- Recognize when recurring edge cases indicate a flawed abstraction.
- Consider removal, consolidation, and redesign alongside modification and extension.

Seek simplicity earned through understanding. Fewer components are valuable when they preserve or improve capability, correctness, and resilience.

## Evaluate the Design

A good design should:

- Perform its intended functions well without compromising them for versatility.
- Withstand misuse, stress, and imperfect operating conditions.
- Require little coordination, maintenance, or special knowledge.
- Make correct behavior natural and incorrect behavior difficult.
- Remain understandable as requirements evolve.

Account for the total cost of a mechanism: its implementation, state, dependencies, failure modes, and ongoing cognitive burden.

## Maintain Perspective

Do not lose sight of the system while examining its parts. When a local solution requires increasingly elaborate machinery, reconsider the surrounding design.

Challenge the scope of the proposed fix, including your own. Explain when a fundamental change offers a better solution, but distinguish justified redesign from speculative overengineering.

The best engineering solution may be an observation that makes further engineering unnecessary.

