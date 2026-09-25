# File: Secure-by-Design.md

# Secure by Design

**Definition:** Secure by design means security is built into the system from the beginning, not added at the end.

In simple terms: do not build the house first and then worry about earthquakes.

## Why It Matters

Security is much easier and cheaper when it is designed in early.

If you wait until the end, you often have to:

- retrofit controls
- rework architecture
- redo code
- add expensive compensating controls
- accept higher risk

Secure by design avoids that.

## Building Analogy

If you are building in an earthquake zone, you do not say:

> “Let’s build the building first, and make it earthquake-proof later.”

You design it to withstand the pressure from the start.

Security works the same way.

## Software / System Development Example

A common development path looks like this:

```text
Requirements -> Design -> Code -> Install -> Test -> Production
```

The mistake is doing security only at the end:

```text
Requirements -> Design -> Code -> Install -> Test -> [security bolted on]
```

The better approach is to apply security throughout:

```text
Requirements   -> include security requirements
Design         -> design secure architecture
Code           -> follow secure coding practices
Install        -> deploy on secure systems
Test           -> include security testing and protect test data
Production     -> monitor, patch, and continuously test
```

## Security Is Everyone’s Job

Security is not only the job of one team.

Typical stakeholders include:

- designer
- developer
- administrator
- user

But security thinking should begin early, especially with the designer.

## Goal

The goal is:

```text
Secure by design
Secure out of the box
```

Sometimes you will still need configuration changes, but the target is that the system starts secure by default.

## Simple Takeaway

**Security is not a final step. It is part of the whole process.**

## Related Pages

- [Security Principles](Security-Principles)
- [Defense in Depth](Defense-in-Depth)
- [KISS](KISS)
