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

This CHIP doesn't decide whether any wallet or vault puzzle should use these curves. It provides the operators, so that the choice doesn't depend on a verifier written in CLVM.

To solve this, two new operators will be added to the CLVM, one for secp384r1 and one for secp521r1.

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

CHIP-11 gave the secp operators 4-byte opcodes from the space of unknown operators, with the constant cost function: the cost is the first three bytes of the opcode plus one, whatever the arguments are. The opcode of `secp256r1_verify` is `0x1c3a8f00`, and `0x1c3a8f + 1` is `1 850 000`, the cost of the operator. A node that predates the soft fork charges the same cost as a node that verifies the signature. The only difference is that an upgraded node raises when the signature is invalid, which makes the change a soft fork.

In the [implementation](https://github.com/Chia-Network/clvm_rs/pull/303), the secp operators were enabled by a soft-fork flag, `ENABLE_SECP_OPS`, and accepted both inside and outside the `softfork` guard. (CHIP-11's text says to call them from inside the guard until its hard fork.) This CHIP follows the implementation. Its operators can be called directly.

The cost is fixed by the opcode. If a cost has to change, the opcode changes with it. This happened to `secp256k1_verify`: a week after the secp operators were merged, its cost was [raised](https://github.com/Chia-Network/clvm_rs/pull/314) from 850,000 to 1,300,000, and its opcode moved from `0x0cf84f00` to `0x13d61f00`.

### Why a 32-byte digest

As with `secp256r1_verify`, the message is the 32-byte SHA-256 digest of what was signed. The CLVM computes no other hash that a signer would use with these curves. ECDSA uses a digest that is shorter than the curve's order as it is, so a SHA-256 digest is a valid input on both curves.

The digest limits the strength of a signature to SHA-256's 128 bits of collision resistance, below the 192 and 256 bits of the curves. That is the same strength as the SHA-256 hashes that coin ids and puzzle hashes rest on.

A signer has to be able to sign a SHA-256 digest with a P-384 or P-521 key. Software keys can, and so can HSMs and security keys that sign a digest they are given. Some key services and passkeys pair P-384 with SHA-384 and P-521 with SHA-512, and sign only a digest of that hash. Their keys would need a SHA-384 or SHA-512 operator, which this CHIP doesn't add. SHA-384 written in CLVM is estimated to add about 20 million to a spend.

The operators could accept 48- and 64-byte digests as well, so that a later CHIP adding SHA-384 or SHA-512 wouldn't need new verify opcodes. This CHIP keeps the 32-byte digest of CHIP-11. Reviewers may prefer the wider choice, which costs nothing now, but it would have to be decided before activation.

### Why these costs

Each cost was set so that, on the slowest machine that runs a full node, verification is charged at least as much per microsecond as `secp256r1_verify`, and then rounded up by about 30%. A block filled with these verifications then takes no longer to validate than a block filled with `secp256r1_verify` calls, which the chain already allows. The operator cost has to be safe on its own: a block generator can repeat a call to the operator on the same key and signature without paying for their bytes again.

That machine is the Raspberry Pi 4. Chia names it as the [minimum](https://docs.chia.net/coin-set-costs/) for a full node, and the limit on a block's cost was set so that a Pi 4 can validate a full block in time. How much slower the larger curves are than P-256 depends on the processor: on Apple's cores P-521 takes 2.3 times as long as P-256, and on the Pi 4's Cortex-A72 it takes 3.6 times as long. Costs set on Apple silicon alone would charge P-521 about a fifth less than its time on a Pi 4.

The times below are for decoding the key and signature and verifying a 32-byte digest, with RustCrypto's crates (`p256`, `p384` and `p521` 0.14), built with Rust 1.93. Each is the median of three runs, each the best of seven, for the slower of the compressed and uncompressed key. The two Pis and the Intel machine were running a full node at the time. The ratios agreed between runs, and between the two Pis at different clock speeds.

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

In these crates P-384 verifies more slowly than P-521 on every machine measured, and the costs follow the measurements rather than the sizes of the curves. Whatever implementation nodes use, each operator has to verify within the time its cost allows.

These costs are a proposal. Before activation, they should be checked with the CLVM's own cost benchmarks, as was done for the secp operators.

For scale, a spend pays 12,000 cost for each byte of the block generator:

| Curve | Public key (compressed) | Signature | Cost of their bytes | Cost of the operator |
|:--|--:|--:|--:|--:|
| secp256r1 | 33 | 64 | 1,164,000 | 1,850,000 |
| secp384r1 | 49 | 96 | 1,740,000 | 10,000,000 |
| secp521r1 | 67 | 132 | 2,388,000 | 9,000,000 |

A vault member like `secp256r1_member` would cost about 18.4 million with P-384 and about 18.1 million with P-521, estimated from its 9.7 million with the operator's cost and the extra bytes of key and signature.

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
* A changed bit in the key, the digest and the signature
* A point that isn't on the curve, the point at infinity, and each tag that isn't accepted
* `r` or `s` equal to 0 or to n
* Keys, digests and signatures one byte too short and one byte too long
* Calls with too few and too many arguments, and with a pair in place of an atom

The vectors will be cross-checked against NIST's ECDSA signature-verification vectors for P-384 and P-521 with SHA-256, against [Project Wycheproof](https://github.com/C2SP/wycheproof)'s ECDSA vectors, and against a second implementation.

## Reference Implementation

The implementation hasn't been written yet. It will consist of:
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

The sketch was tested on keys and signatures of both curves, alongside clvm_rs's own `secp256r1_verify`. It returned `nil` at the operator's cost for a valid signature, with a compressed or an uncompressed key, and for the twin with `n − s`. It raised for a changed bit in the signature, another digest, a key with a changed tag, a 31-byte digest, a signature one byte short, and a missing argument. In each case `secp256r1_verify` behaved the same way. The signature decoder rejects `r` or `s` equal to 0 or to n on both curves, and accepts n − 1. A real implementation may give the larger curves an error of their own in place of `Secp256Failed`.

## Security

P-384 and P-521 offer about 192 and 256 bits of security against the discrete logarithm. With a SHA-256 digest, a signature's strength against collisions is 128 bits, as for the rest of Chia.

The main risk to consensus is disagreement between implementations. Every node must accept exactly the same keys and signatures. Two points need care:
* **The compact key form.** The `elliptic-curve` crate accepts the compact form, tag `0x05`, and `secp256r1_verify` accepts it today. OpenSSL rejects it: through pyca/cryptography 51, it refused the compact form of a key on both curves. This CHIP specifies it for consistency with `secp256r1_verify`. A review may prefer to reject it in the new operators, but the specification has to name the accepted forms either way
* **The twin with `n − s`.** Both signatures are accepted, as with `secp256r1_verify`. A spend's signature can be replaced by its twin, which changes the spend bundle's id but not what it does

Before activation, the implementation must be tested against the vectors listed above and against a second, independent implementation, including on invalid and malformed inputs.

The code involved with this CHIP will need a security review before activation.

## Additional Assets

* [CHIP-11](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0011.md), which added the secp256 operators, and the clvm_rs pull requests that implemented them: [303](https://github.com/Chia-Network/clvm_rs/pull/303) and [314](https://github.com/Chia-Network/clvm_rs/pull/314)
* [FIPS 186-5: Digital Signature Standard](https://csrc.nist.gov/pubs/fips/186-5/final), which specifies ECDSA
* [SP 800-186: Recommendations for Discrete Logarithm-based Cryptography: Elliptic Curve Domain Parameters](https://csrc.nist.gov/pubs/sp/800/186/final), which specifies P-384 and P-521
* [SEC 1](http://www.secg.org/sec1-v2.pdf) and [SEC 2](http://www.secg.org/sec2-v2.pdf)
* The [`p384` and `p521`](https://github.com/RustCrypto/elliptic-curves) crates

## Copyright
Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
