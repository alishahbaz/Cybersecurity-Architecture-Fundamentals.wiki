# File: Defense-in-Depth.md

# Defense in Depth

**Definition:** Defense in depth is the practice of using multiple, independent security layers so that no single failure can compromise the entire system.

In simple terms: you build an **obstacle course for attackers**, while still allowing legitimate users to do their jobs.

## Why It Matters

If you rely on only one control, such as:

- one firewall
- one password
- one antivirus
- one locked door

then when that one control fails, your security fails too.

Defense in depth is designed to avoid that.

## The Castle Analogy

A classic way to explain defense in depth is a castle.

```text
Bad Actor
    |
    v
Moat
    |
    v
Drawbridge
    |
    v
Thick Tall Wall
    |
    v
Door / Lock
    |
    v
Guard / Dog
    |
    v
Castle Interior
```

Each layer makes it harder for an attacker:

- the moat slows movement
- the walls block direct entry
- the door adds a controlled access point
- locks, guards, and dogs add more resistance

The key idea is that **the castle is not protected by only one thing**.

## Modern Example

In a modern IT environment, defense in depth might look like this:

```text
User on Workstation / Mobile Device
    |
    |  MFA
    |  MDM
    |  EDR
    v
Network Boundary
    |
    |  Firewall
    v
Web Server
    |
    |  Vulnerability testing
    v
App Server
    |
    |  Vulnerability testing
    v
Database
    |
    |  Encryption
    |  Access controls
    v
Protected Data
```

## Example Security Layers

| Layer | Example Controls | Purpose |
|---|---|---|
| Identity | MFA | Confirm the user is who they claim to be |
| Endpoint | MDM | Enforce device policy and compliance |
| Endpoint | EDR | Detect and respond to threats on the device |
| Network | Firewall | Restrict traffic between zones |
| Application | Vulnerability testing | Find and fix weaknesses |
| Data | Encryption | Protect data if accessed or stolen |
| Data | Access controls | Limit who can read or modify data |

## Key Properties

A good defense-in-depth strategy has these characteristics:

- **No single point of failure**
- **Multiple independent controls**
- **If one layer fails, the others still help**
- **The system should fail safely**

## What This Means in Practice

Do not ask:

> “Is our firewall good enough?”

Ask:

> “If the firewall is bypassed, what next layer stops the attacker?”

That is the mindset of defense in depth.

## Common Mistakes

- relying on one security tool
- assuming segmentation means no controls inside the boundary
- protecting the network but not the data
- protecting the server but not the endpoint
- assuming authentication alone is enough

## Simple Takeaway

**Defense in depth is not about perfect security. It is about layered security.**

## Related Pages

- [Security Principles](Security-Principles)
- [KISS](KISS)
- [Secure by Design](Secure-by-Design)
