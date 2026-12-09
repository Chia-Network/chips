CHIP Number   | < Creator must leave this blank. Editor will assign a number.>
:-------------|:----
Title         | secp384r1 and secp521r1 CLVM Operators
Description   | An addendum to CHIP-11: operators that verify secp384r1 and secp521r1 signatures, added the way CHIP-11 added the secp256 operators
Author        | [Earle Lowe](https://github.com/emlowe)
Editor        | [Dan Perry](https://github.com/danieljperry)
Comments-URI  | 
Status        | 
Category      | Standards Track
Sub-Category  | Chialisp
Created       | 2026-12-09
Requires      | [0011](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0011.md)
Replaces      | None
Superseded-By | None

## Abstract

This CHIP is an addendum to [CHIP-11](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0011.md). It will add two operators to the CLVM, `secp384r1_verify` and `secp521r1_verify`, which verify ECDSA signatures on the NIST curves P-384 and P-521. They work as `secp256r1_verify` does, with the keys and signatures of the larger curves.

They will be added in the same way. Each operator gets a 4-byte opcode whose cost as an unknown operator is equal to the cost of the operator. A node that hasn't upgraded treats a call as a no-op with that same cost, so the operators can be activated in a soft fork, and puzzles can call them without the `softfork` guard.

## Definitions

Throughout this document, we'll use the following terms:
* **Chialisp** - The high-level [programming language](https://chialisp.com/) from which Chia coins are constructed
* **CLVM** - [Chialisp Virtual Machine](https://chialisp.com/clvm), where the bytecode from compiled Chialisp is executed. Also commonly refers to the compiled bytecode itself
* **secp** - A set of elliptic curves from the [Standards for Efficient Cryptography](http://www.secg.org/sec2-v2.pdf)
* **secp384r1, P-384** - The NIST curve of 384 bits. SEC 2 calls it secp384r1, and [FIPS 186-5](https://csrc.nist.gov/pubs/fips/186-5/final) and [SP 800-186](https://csrc.nist.gov/pubs/sp/800/186/final) call it P-384
* **secp521r1, P-521** - The NIST curve of 521 bits, called secp521r1 in SEC 2 and P-521 by NIST
* **SEC1 encoding** - The encoding of a curve point from [SEC 1](http://www.secg.org/sec1-v2.pdf): a tag byte, then the x coordinate, then the y coordinate unless the point is compressed
* **Unknown operator** - An opcode that the CLVM doesn't define. In consensus mode, an unknown operator is a no-op: it returns `nil` and charges a cost that is computed from the bits of its opcode. In mempool mode, an unknown operator is an error

## Motivation

The CLVM can verify ECDSA signatures on two curves, secp256k1 and secp256r1, both of 256 bits. It has no operator for a larger curve.

In light of recent mathematical advancements and the NSA's guidance in CNSA 1.0, which names P-384, Chia should have signature agility: curves of more than one size, so that a puzzle can move to a larger key without waiting for a fork. P-384 and P-521 are the NIST prime curves larger than P-256, and are widely supported by signing hardware and software.

Without an operator, a verifier has to be written with the CLVM's integer arithmetic. A verifier for P-384 that was written this way costs roughly 68 million for a bundle that spends one coin. A new operator brings a P-384 spend to about twice the cost of a secp256r1 spend, instead of about seven times.

P-521 is included because it is NIST's largest curve. Both operators use one implementation family, so the second adds little code.

This CHIP adds the operators. It doesn't decide which wallets or vaults should use these curves.

## Backwards Compatibility

A few notes regarding this CHIP's compatibility with the current implementation of CLVM:
* The CLVM operators to be added are backwards compatible -- any calls that succeed after the CHIP has been implemented also would have succeeded beforehand
* The CLVM operators to be added are not forward compatible -- some calls that succeed before the CHIP has been implemented will no longer succeed afterward. For example, a call with an invalid signature succeeds before, and fails after
* Because of the forward incompatibility of the operators to be added, this CHIP will require a soft fork of Chia's blockchain
* The operators to be added are unlikely to be contentious. However, as with all forks, there will be a risk of a chain split
* The soft fork could also fail to be adopted. This might happen if an insufficient number of nodes have upgraded to include the changes introduced by this CHIP prior to the fork's block height

The operators will be introduced in two phases:
* **Pre-CHIP**: Prior to block `TBD`, any attempt to call the new operators will result in a successful no-op, which returns `nil` and charges the same cost as the operator. In mempool mode, a call fails, so wallets can't use the operators before the soft fork activates
* **Soft fork**: A soft fork will activate at block `TBD`. From that block forward, the new operators will exhibit the functionality laid out in this CHIP. They may be called from inside or outside the `softfork` guard

No hard fork is needed. Each operator has a constant cost, which is set by its opcode and doesn't depend on the cost model. The soft fork can therefore activate independently of any hard fork.

## Rationale

### Why follow CHIP-11

The new operators take the same arguments as `secp256r1_verify`, return `nil` or raise in the same cases, and are added in the same way. A puzzle that uses `secp256r1_verify` today can move to a larger curve by changing the opcode and the sizes of its key and signature.

CHIP-11 gave the secp operators 4-byte opcodes from the unknown-operator space, with a constant cost: the first three bytes of the opcode plus one. For `secp256r1_verify`, `0x1c3a8f00` gives 1,850,000. A node from before the soft fork charges the same cost but doesn't check the signature, which makes the change a soft fork.

The [implementation](https://github.com/Chia-Network/clvm_rs/pull/303) enabled the secp operators with a soft-fork flag, `ENABLE_SECP_OPS`, both inside and outside the `softfork` guard, although CHIP-11's text says to use the guard until its hard fork. This CHIP follows the implementation.

The opcode fixes the cost, so changing a cost means changing the opcode. This happened to `secp256k1_verify`: its cost was [raised](https://github.com/Chia-Network/clvm_rs/pull/314) from 850,000 to 1,300,000, and its opcode moved from `0x0cf84f00` to `0x13d61f00`.

### Why a 32-byte digest

As with `secp256r1_verify`, the message is the 32-byte SHA-256 digest of what was signed, since SHA-256 is the only such hash the CLVM computes. ECDSA takes a digest shorter than the curve's order as it is.

This limits a signature to SHA-256's 128 bits of collision resistance, below the curves' 192 and 256 bits. Coin ids and puzzle hashes have the same limit.

Signers must sign a SHA-256 digest. Software keys, HSMs, security keys and phone keystores can.

Signers that only offer SHA-384 or SHA-512 over a given digest can sign the SHA-256 digest padded with leading zeros, since ECDSA reads the digest as an integer:
* P-384: sign `0x00` × 16 ‖ SHA-256(m) as a SHA-384 digest
* P-521: sign `0x00` × 32 ‖ SHA-256(m) as a SHA-512 digest

The operators accept the result with SHA-256(m) as `msg_digest`.

Signers that hash the message themselves with SHA-384 or SHA-512, such as WebAuthn's ES384, aren't supported. They would need SHA-384 or SHA-512 on chain, which this CHIP doesn't add. SHA-384 written in CLVM is estimated to add about 20 million to a spend.

The operators could also accept 48- and 64-byte digests, so that a later SHA-384 or SHA-512 operator wouldn't need new verify opcodes. This CHIP keeps CHIP-11's 32 bytes. This has to be decided before activation.

### Why these costs

Each cost charges verification at least as much per microsecond as `secp256r1_verify` on the slowest full-node machine, plus about 30%. A block full of these calls then validates no slower than a block full of `secp256r1_verify` calls. The operator cost must be safe on its own, since a block generator can repeat a call without paying for its bytes again.

That machine is the Raspberry Pi 4, Chia's [minimum](https://docs.chia.net/coin-set-costs/) for a full node. The larger curves are relatively slower there: P-521 takes 3.6 times as long as P-256 on a Pi 4, and 2.3 times on Apple silicon.

The times below cover decoding the key and signature and verifying a 32-byte digest, with RustCrypto's `p256`, `p384` and `p521` 0.14 and Rust 1.93. Each is the median of three runs of best-of-seven, for the slower key form. The Pis and the Intel machine were running a full node.

| Machine | P-256 | P-384 | P-521 | Cost of P-384 at the rate of `secp256r1_verify` | Cost of P-521 at that rate |
|:--|--:|--:|--:|--:|--:|
| Apple M3 Pro | 177.3 µs | 3.40× | 2.32× | 6,286,800 | 4,298,400 |
| Apple M1 | 207.4 µs | 3.40× | 2.33× | 6,293,700 | 4,309,700 |
| Intel Core i5-3570S (2012) | 308.9 µs | 3.64× | 2.97× | 6,733,500 | 5,496,600 |
| Raspberry Pi 4, 2.0 GHz | 848.1 µs | 4.06× | 3.63× | 7,501,800 | 6,711,400 |
| Raspberry Pi 4, 1.8 GHz | 944.7 µs | 4.06× | 3.64× | 7,509,100 | 6,733,100 |

The proposed costs are the Pi 4's, rounded up by about 30%:

| Operator | Proposed cost | Margin on a Pi 4 | Margin on Apple M3 Pro |
|:--|--:|--:|--:|
| `secp384r1_verify` | 10,000,000 | 1.33 | 1.59 |
| `secp521r1_verify` | 9,000,000 | 1.34 | 2.09 |

With these crates P-384 is slower than P-521 on every machine, so the costs follow the measurements, not the curve sizes. Any implementation must verify within the time its cost allows.

These costs should be checked with the CLVM's cost benchmarks before activation.

For scale, a spend pays 12,000 cost for each byte of the block generator:

| Curve | Public key (compressed) | Signature | Cost of their bytes | Cost of the operator |
|:--|--:|--:|--:|--:|
| secp256r1 | 33 | 64 | 1,164,000 | 1,850,000 |
| secp384r1 | 49 | 96 | 1,740,000 | 10,000,000 |
| secp521r1 | 67 | 132 | 2,388,000 | 9,000,000 |

A vault member like `secp256r1_member` (9.7 million) would cost about 18.4 million with P-384 and 18.1 million with P-521.

## Specification

The two operators behave the same way as `secp256r1_verify`, except for the curve, the sizes of the key and signature, and the cost.

When it is called, an operator:
1. Charges its cost, and fails if the cost exceeds the remaining budget
2. Fails unless it is given exactly three arguments, each of them an atom
3. Fails unless `pubkey` is a SEC1-encoded point on the curve, other than the point at infinity, in one of the forms that `secp256r1_verify` accepts today:
   * compressed: tag `0x02` or `0x03`, then x
   * uncompressed: tag `0x04`, then x and y
   * compact: tag `0x05`, then x. The `elliptic-curve` crate that clvm_rs uses decodes this form, and `secp256r1_verify` accepts it
4. Fails if `msg_digest` isn't exactly 32 bytes
5. Fails unless `signature` is exactly twice the size of the curve's field elements, as `r || s` in big-endian, with both `r` and `s` in the range 1 to n − 1, where n is the order of the curve
6. Verifies the signature with ECDSA, as specified in FIPS 186-5, taking `msg_digest` as the hash of the message. A signature and its twin with `n − s` in place of `s` are both accepted, as `secp256r1_verify` accepts both
7. Fails if verification fails
8. Otherwise, returns `nil`

A failure raises an exception, which fails the spend.

From the soft fork's activation height, the operators are available both inside and outside the `softfork` guard, in both consensus and mempool mode.

#### secp384r1_verify

Opcode: `0x98967f00`

Functionality: Verifies a signature that uses the secp384r1 curve

Arguments:

- `pubkey` -- the secp384r1 public key used for signing, SEC1-encoded; 49 bytes compressed, or 97 bytes uncompressed
- `msg_digest` -- the sha256 hash of the message that was signed
- `signature` -- the digital signature to verify, `r || s`; 96 bytes

Note about `msg_digest` (the sha256 hash of the message to be signed): as for the secp operators of CHIP-11, this parameter simplifies the cost model, since all parameters are nearly fixed in size.

Usage: `(secp384r1_verify pubkey msg_digest signature)`

CLVM Cost: `10 000 000`

#### secp521r1_verify

Opcode: `0x89543f00`

Functionality: Verifies a signature that uses the secp521r1 curve

Arguments:

- `pubkey` -- the secp521r1 public key used for signing, SEC1-encoded; 67 bytes compressed, or 133 bytes uncompressed
- `msg_digest` -- the sha256 hash of the message that was signed
- `signature` -- the digital signature to verify, `r || s`; 132 bytes

Note about `msg_digest` (the sha256 hash of the message to be signed): as for the secp operators of CHIP-11, this parameter simplifies the cost model, since all parameters are nearly fixed in size.

Usage: `(secp521r1_verify pubkey msg_digest signature)`

CLVM Cost: `9 000 000`

#### Opcodes

Each opcode is the operator's cost minus one, as three bytes, followed by `0x00`, which selects the constant cost function:

| Operator | Cost | Cost − 1 | Opcode |
|:--|--:|:--|:--|
| `secp384r1_verify` | 10,000,000 | `0x98967f` | `0x98967f00` |
| `secp521r1_verify` | 9,000,000 | `0x89543f` | `0x89543f00` |

clvm_rs 0.22 charges exactly these costs for these opcodes as unknown operators in consensus mode, and rejects them in mempool mode.

#### Example

The Chialisp compiler turns the keyword `secp256r1_verify` into its opcode:

```
(mod (PUBKEY MSG SIG) (secp256r1_verify PUBKEY MSG SIG))  ; compiles to (0x1c3a8f00 2 5 11)
```

With a keyword added for each new operator, the same program for secp384r1 compiles to `(0x98967f00 2 5 11)`:

```
(mod (PUBKEY MSG SIG) (secp384r1_verify PUBKEY MSG SIG))  ; compiles to (0x98967f00 2 5 11)
```

## Test Cases

The test cases will be added to the [op-tests](https://github.com/Chia-Network/clvm_rs/tree/main/op-tests) folder of the clvm_rs GitHub repository, in files named `test-secp384r1.txt` and `test-secp521r1.txt`, in the format of `test-secp256r1.txt`. They will include, for each curve:
* Valid signatures, with the key in each of its accepted forms
* A signature and its twin with `n − s`
* A signature over a zero-padded SHA-256 digest, made with SHA-384 on P-384 or SHA-512 on P-521
* A changed bit in the key, the digest and the signature
* A point that isn't on the curve, the point at infinity, and each tag that isn't accepted
* `r` or `s` equal to 0 or to n
* Keys, digests and signatures one byte too short and one byte too long
* Calls with too few and too many arguments, and with a pair in place of an atom

The vectors will be cross-checked against NIST's ECDSA signature-verification vectors for P-384 and P-521 with SHA-256, against [Project Wycheproof](https://github.com/C2SP/wycheproof)'s ECDSA vectors, and against a second implementation.

## Reference Implementation

A draft of the clvm_rs part is in [clvm_rs#890](https://github.com/Chia-Network/clvm_rs/pull/890). The implementation consists of:
* Two operators in `secp_ops.rs` of [clvm_rs](https://github.com/Chia-Network/clvm_rs), copied from `op_secp256r1_verify` with the types of the larger curves. They will be dispatched in the 4-byte branch of `ChiaDialect::op`, next to the secp256 operators, when a new soft-fork flag is set
* The activation height in [chia_rs](https://github.com/Chia-Network/chia_rs) and [chia-blockchain](https://github.com/Chia-Network/chia-blockchain), which will set the flag from that height
* The keywords `secp384r1_verify` and `secp521r1_verify` in the Chialisp compiler, [clvm_tools_rs](https://github.com/Chia-Network/clvm_tools_rs), as it has for the secp256 operators

The operators will use the [`p384` and `p521`](https://github.com/RustCrypto/elliptic-curves) crates from the RustCrypto project, which also maintains the `p256` and `k256` crates that clvm_rs uses.

A sketch of `secp384r1_verify`, written against clvm_rs 0.22 and `p384` 0.14. `secp521r1_verify` is the same with `p521` and its cost:

```rust
use p384::ecdsa::signature::hazmat::PrehashVerifier;
use p384::ecdsa::{Signature as P384Signature, VerifyingKey as P384VerifyingKey};

const SECP384R1_VERIFY_COST: Cost = 10000000;

// expects: pubkey msg sig
pub fn op_secp384r1_verify(
    a: &mut Allocator,
    input: NodePtr,
    max_cost: Cost,
    _flags: ClvmFlags,
) -> Response {
    let cost = SECP384R1_VERIFY_COST;
    check_cost(cost, max_cost)?;

    let [pubkey, msg, sig] = get_args::<3>(a, input, "secp384r1_verify")?;

    // first argument is sec1 encoded pubkey
    let pubkey = atom(a, pubkey, "secp384r1_verify pubkey")?;
    let verifier = P384VerifyingKey::from_sec1_bytes(pubkey.as_ref()).map_err(|_| {
        EvalErr::InvalidOpArg(input, "secp384r1_verify: pubkey is not valid".to_string())
    })?;

    // second arg is sha256 hash of message
    let msg = atom(a, msg, "secp384r1_verify msg")?;
    if msg.as_ref().len() != 32 {
        Err(EvalErr::InvalidOpArg(
            input,
            "secp384r1_verify: message digest is not 32 bytes".to_string(),
        ))?;
    }

    // third arg is a fixed-size signature
    let sig = atom(a, sig, "secp384r1_verify sig")?;
    let sig = P384Signature::from_slice(sig.as_ref()).map_err(|_| {
        EvalErr::InvalidOpArg(
            input,
            "secp384r1_verify: signature is not valid".to_string(),
        )
    })?;

    // verify signature
    let result = verifier.verify_prehash(msg.as_ref(), &sig);

    if result.is_err() {
        Err(EvalErr::Secp256Failed(input))?
    } else {
        Ok(Reduction(cost, a.nil()))
    }
}
```

Tested on both curves alongside `secp256r1_verify`, the sketch behaved the same way. It returned `nil` for valid signatures, with either key form and for the `n − s` twin. It raised for a changed bit, another digest, a changed key tag, a 31-byte digest, a short signature and a missing argument. The decoder rejects `r` or `s` equal to 0 or n, and accepts n − 1.

## Security

P-384 and P-521 offer about 192 and 256 bits of security against the discrete logarithm. With a SHA-256 digest, a signature's strength against collisions is 128 bits, as for the rest of Chia.

The main risk to consensus is disagreement between implementations. Every node must accept exactly the same keys and signatures. Two points need care:
* **The compact key form** (tag `0x05`). The `elliptic-curve` crate and `secp256r1_verify` accept it, and OpenSSL rejects it. This CHIP accepts it, as `secp256r1_verify` does. Reviewers may prefer to reject it, but the specification must name the accepted forms either way
* **The `n − s` twin.** Both are accepted, as with `secp256r1_verify`. Swapping a signature for its twin changes the spend bundle's id, not what it does

Before activation, the implementation must be tested against these vectors and a second implementation, including invalid inputs, and must have a security review.

## Additional Assets

* [CHIP-11](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0011.md), which added the secp256 operators, and the clvm_rs pull requests that implemented them: [303](https://github.com/Chia-Network/clvm_rs/pull/303) and [314](https://github.com/Chia-Network/clvm_rs/pull/314)
* [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final), which specifies ECDSA
* [SP 800-186: Recommendations for Discrete Logarithm-based Cryptography: Elliptic Curve Domain Parameters](https://csrc.nist.gov/pubs/sp/800/186/final), which specifies P-384 and P-521
* [SEC 1](http://www.secg.org/sec1-v2.pdf) and [SEC 2](http://www.secg.org/sec2-v2.pdf)
* The [`p384` and `p521`](https://github.com/RustCrypto/elliptic-curves) crates

## Copyright
Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
