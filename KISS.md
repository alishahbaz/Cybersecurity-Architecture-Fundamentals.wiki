# File: KISS.md

# KISS

**KISS** stands for **Keep It Simple, Stupid**.

In security, this means: make doing the right thing as easy as possible.

## Why It Matters

If security is too complicated, people will find workarounds.

And workarounds are often less secure than the official process.

## The Core Rule

```text
If you make the right thing harder than the wrong thing,
people will do the wrong thing.
```

That is a major security risk.

## Example: Password Rules

Imagine an organization creates extremely complex password rules:

- must start with uppercase
- must include lowercase
- must include special characters
- must include numbers
- must be very long
- must be different on every system
- must be changed very frequently

To the security team, this looks like a “maze of protection.”

To the user, it looks like:

```text
Login
  |
  v
Complex portal
  |
  v
More portals
  |
  v
Confusion
  |
  v
Dead end
  |
  v
Workaround
```

The likely user response is:

> “This is too annoying. I’ll just use one password everywhere and write it down.”

That is worse security.

## What Good Looks Like

A good security control is:

- strong enough to stop attackers
- simple enough that users can follow it without frustration

In other words:

```text
Complexity for attackers
Simplicity for users
```

## Relationship to Defense in Depth

You might ask:

> “Isn’t defense in depth the opposite of simplicity?”

Not necessarily.

Defense in depth is about making it hard for attackers.  
KISS is about making it easy for legitimate users.

The goal is:

```text
Hard path for bad actors
Easy path for good actors
```

## Simple Takeaway

**Security should not be so complex that people stop using it correctly.**

## Related Pages

- [Security Principles](Security-Principles)
- [Defense in Depth](Defense-in-Depth)
- [Secure by Design](Secure-by-Design)
