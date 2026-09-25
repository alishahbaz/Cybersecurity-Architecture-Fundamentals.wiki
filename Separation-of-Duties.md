# File: Separation-of-Duties.md

# Separation of Duties

**Definition:** Separation of duties means splitting sensitive tasks among multiple people so that no single person has complete control.

The goal is to force **collusion** if someone wants to compromise the system.

## Why It Matters

If one person can:

- request a change
- approve the change
- implement the change
- hide the audit trail

then that person has too much power.

Separation of duties reduces that risk.

## Physical Example: Two Locks

```text
Person A has key to Lock 1
Person B has key to Lock 2

Door has two locks
   |
   v
One person alone cannot open the door
   |
   v
Both must cooperate to open it
```

This creates a simple check:

- no single point of control
- one person cannot act alone
- malicious action requires coordination

## IT Example: Access Request

A safe workflow looks like this:

```text
Requester
   |
   v
Submits request for access
   |
   v
Approver reviews request
   |
   v
If approved, provisioner grants access
   |
   v
User receives access
```

The important rule:

```text
Requester != Approver
```

If the same person can request and approve, separation of duties is broken.

## Why This Works

Separation of duties works because it is harder for multiple people to:

- coordinate secretly
- cover for each other
- manipulate every step of the process
- avoid detection

It does not make fraud or abuse impossible, but it makes it significantly harder.

## Key Principle

You are trying to avoid this:

```text
One person controls everything
```

You are trying to create this:

```text
Multiple people control different parts
```

## Simple Takeaway

**No single person should be able to create, approve, and hide a sensitive action by themselves.**

## Related Pages

- [Security Principles](Security-Principles)
- [Least Privilege](Least-Privilege)
- [Secure by Design](Secure-by-Design)
