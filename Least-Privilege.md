# File: Least-Privilege.md

# Least Privilege

**Definition:** The principle of least privilege means giving people and systems only the access rights they need, only when they need them, and only for as long as they need them.

In simple terms: **if you do not need it, do not give it.**

## Why It Matters

Every extra permission increases risk.

Extra access can lead to:

- accidental mistakes
- insider abuse
- account takeover damage
- privilege escalation
- broader breach impact

If an attacker compromises one account, they get everything that account can do.

With least privilege, that “everything” is much smaller.

## Core Rules

1. Grant access only when there is a justified business need
2. Grant only the access needed for the job
3. Review access regularly
4. Remove access when it is no longer needed
5. Harden systems by removing unneeded services and accounts

## Access Control Example

```text
User A: no business need  -> no access
User B: valid need        -> access granted
User C: valid need        -> access granted
```

But even for users who receive access:

```text
Access is not permanent
   |
   v
Periodic review
   |
   v
Still needed?  -> keep
Not needed?    -> remove
```

## Hardening Example: Web Server

A server often ships with more enabled than it should.

```text
Default / Out-of-Box Web Server
+----------------------------------+
| HTTP   | FTP   | SSH             |
+----------------------------------+

Question: Do we really need all of these?
```

A hardened system removes what is not needed.

```text
Hardened Web Server
+--------------------------+
| Required web service only |
+--------------------------+
```

Other hardening actions include:

- removing unnecessary services
- removing unused user IDs
- renaming default administrator accounts
- changing default passwords
- disabling unneeded features

## Privilege Creep

Privilege creep happens when people keep old permissions after their role changes.

```text
Initial state:
User A: [Old job access]
User B: [Old job access]

User B gets promoted and changes role.

After promotion + "just in case":
User B: [Old job access]
       + [New job access]
       + [Extra access]

After annual recertification:
User B: [Only access still needed]
```

The bad habit is giving extra access “just in case.”

That is the opposite of least privilege.

## Just-in-Case Is an Anti-Pattern

Do **not** say:

> “I’ll give them extra access now so they don’t have to ask later.”

Do say:

> “I’ll grant what they need now, and they can request more later if the need is real.”

## Recertification

At least once a year, organizations should review:

- who still needs access
- whether that access is still appropriate
- whether old roles still match current responsibilities

If access is no longer justified, remove it.

## Simple Takeaway

**Least privilege is about limiting exposure, not making work impossible.**

## Related Pages

- [Security Principles](Security-Principles)
- [Separation of Duties](Separation-of-Duties)
- [Secure by Design](Secure-by-Design)
