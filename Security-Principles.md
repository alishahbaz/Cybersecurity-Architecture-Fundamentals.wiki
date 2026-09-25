# File: Security-Principles.md

# Security Principles

The source material describes **five security principles you should always use** and **one principle you should never rely on**.

## Quick Reference

| Principle | Short Rule | Main Goal | Details |
|---|---|---|---|
| Defense in Depth | Use multiple layers | Avoid single points of failure | [Defense in Depth](Defense-in-Depth) |
| Least Privilege | Give only needed access | Reduce abuse and attack surface | [Least Privilege](Least-Privilege) |
| Separation of Duties | Split sensitive tasks | Force collusion, prevent single-person compromise | [Separation of Duties](Separation-of-Duties) |
| Secure by Design | Build security in early | Prevent problems before they exist | [Secure by Design](Secure-by-Design) |
| KISS | Keep it simple | Make secure behavior easy to follow | [KISS](KISS) |
| Security by Obscurity | Never rely on secrecy | Secrecy is not a reliable security control | [Security by Obscurity](Security-by-Obscurity) |

## The Big Picture

```text
                    Good Security Architecture
                              |
   ----------------------------------------------------------------
   |             |               |                 |               |
Defense in    Least         Separation        Secure by         KISS
 Depth        Privilege     of Duties         Design
   |             |               |                 |               |
No single     Limited        Shared          Security built    Simple enough
failure point access          controls        in early          to use
```

## What to Remember

- Do **not** depend on one control
- Do **not** grant more access than needed
- Do **not** let one person control every sensitive step
- Do **not** add security only at the end
- Do **not** make secure use so hard that people work around it
- Do **not** assume secrecy alone will protect the system

## Best Next Step

If you only read one more page, read [Defense in Depth](Defense-in-Depth), because it is the foundation for layered security architecture.