---
name: how
description: "Use for \"how does X work\", code walkthroughs before changing something, and placement / ownership / layering questions (\"where should this live\", \"which package owns this\", \"is this the right layer\"). Explains subsystem architecture, runtime flow, onboarding mental models. Use why for motivation."
---

# How

Explore the codebase to answer how it works. If the scope is ambiguous, state your interpretation and proceed.

Trace the normal entry point, the main control and data flow, and who owns the relevant state. For placement questions, trace the existing callers and explain which boundary should own the change.

Write for a senior engineer who is new to the subsystem. Use the sections that fit: Overview, Key Concepts, How It Works, Where Things Live, and Gotchas. Cite the source files that establish the flow.
