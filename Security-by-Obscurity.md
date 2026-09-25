# File: Security-by-Obscurity.md

# Security by Obscurity

**Definition:** Security by obscurity is the idea that a system is safe because its details are secret.

This is the one principle you should **not** rely on.

## Why It Fails

Secrecy is not the same thing as security.

If your only protection is that “no one knows how it works,” then you are relying on ignorance, not on a strong control.

The moment the secret leaks, your security weakens badly.

## Kerckhoffs’ Principle

A key idea comes from **Kerckhoffs’ Principle**:

> A system should remain secure even if everything about it is known to the attacker, **except the key**.

In other words:

- the algorithm can be public
- the design can be known
- the only true secret should be the key

## Black Box vs Glass Box

### Black Box Security (Bad)

```text
Plaintext + Secret Algorithm + Key -> Ciphertext
```

Problem:

- the system is opaque
- you cannot independently verify it
- “unbreakable” may just mean the inventor has not found a break yet
- history shows black-box systems often fail over time

### Glass Box Security (Good)

```text
Plaintext + Public Algorithm + Key -> Ciphertext
```

Why this is better:

- the algorithm is open and reviewable
- security depends on strong design and key protection
- the system can be analyzed and trusted more responsibly

## Example

Good cryptographic systems such as:

- **AES**
- **RSA**

are based on public, well-studied algorithms.

Their security does not depend on hiding the algorithm.  
It depends on:

- correct implementation
- strong key management
- proper usage

## What This Teaches Us

Do not trust claims like:

> “It’s secure because no one knows how my algorithm works.”

Do trust systems where:

> “It remains secure even if the attacker knows everything except the key.”

## Simple Takeaway

**Secrets leak. Strong controls do not have to depend on secrecy to be secure.**

## Related Pages

- [Security Principles](Security-Principles)
- [Secure by Design](Secure-by-Design)
- [Defense in Depth](Defense-in-Depth)
