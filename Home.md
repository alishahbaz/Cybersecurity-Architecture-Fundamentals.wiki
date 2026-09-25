# File: Home.md

# Home

Welcome to the **Cybersecurity Architecture Fundamentals** wiki.

This wiki explains the core security principles you should apply when designing, building, or operating systems.

## Start Here

1. [Security Principles](Security-Principles) — quick overview of all principles
2. [Defense in Depth](Defense-in-Depth)
3. [Least Privilege](Least-Privilege)
4. [Separation of Duties](Separation-of-Duties)
5. [Secure by Design](Secure-by-Design)
6. [KISS](KISS)
7. [Security by Obscurity](Security-by-Obscurity)

## One-Sentence Summary

- **Defense in Depth** — use multiple independent security layers.
- **Least Privilege** — give only the access people need, only for as long as they need it.
- **Separation of Duties** — require more than one person to complete sensitive actions.
- **Secure by Design** — build security in from the beginning, not as an afterthought.
- **KISS** — keep security simple enough that people can actually use it.
- **Security by Obscurity** — do **not** rely on secrecy as your main form of security.

## Core Idea

Cybersecurity architecture is not about one perfect tool.  
It is about combining multiple controls so that if one fails, the system is still protected.

## Simple Architecture Diagram

```text
User on Workstation / Mobile Device
        |
        |  MFA: verify identity
        |  MDM: enforce device policy
        |  EDR: detect and respond to endpoint threats
        v
Network Boundary
        |
        |  Firewall: allow only required traffic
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

## What You Should Take Away

- Security is **layered**
- Security is **limited**
- Security is **shared**
- Security is **designed in**
- Security should be **simple**
- Security should **not depend on secrecy**

## Next Step

Go to the [Security Principles](Security-Principles) page for a fast overview of everything in this wiki.
