# Lamport one-time signatures in Python

A Python implementation of the **Lamport one-time signature scheme**, a hash-based signature that is believed to resist attacks by quantum computers. I wrote it in 2019 as a programming assignment for the Secure Software Implementation course during my M.Sc.

The security of a Lamport signature depends only on the hash function (SHA-256 here), not on factoring or discrete logarithms. The trade-off is that each key pair can safely sign **only one message**: every signature reveals half of the private key.

> **Educational code only.** This project was written to learn how the scheme works and must not be used to protect real data.

## How it works

The `lamport` class (in `lamport.py`) provides:

- `keygenaration()` creates 256 pairs of random secrets (the private key) and their SHA-256 hashes (the public key).
- `signature(message, private_key)` hashes the message and, for each of its 256 bits, reveals one secret from the matching pair.
- `signatureverify(message, signature, public_key)` hashes each revealed secret and checks it against the public key.

`main.py` generates a key pair, signs a sample message, and verifies the signature.

## Running it

Requires Python 3 and only the standard library.

```bash
python main.py
```

## References

- L. Lamport, "Constructing Digital Signatures from a One Way Function," SRI International, Technical Report CSL-98, 1979.
