CHIP Number   |
:-------------|:----
Title         | CLVM `verify` operator
Description   | Add a CLVM operator for checks that later soft forks can define, with a cost the caller declares.
Author        | [Richard Kiss](https://github.com/richardkiss)
Editor        |
Comments-URI  |
Status        |
Category      | Standards Track
Sub-Category  | CLVM
Created       | 2026-12-16
Requires      | None
Replaces      | None
Superseded-By | None

## Abstract

This CHIP proposes a CLVM operator, `(verify COST INDEX ARG ...)`, at opcode 37. The caller supplies the cost and names a check by its index. A check returns nil on success or raises an error. The proposal assigns no indices. For a well-formed call to an unknown index, consensus charges the declared cost and returns nil. Strict mode rejects the call. A later soft fork can define a check while preserving the cost of every successful call.

## Motivation

I want to add checks by soft fork even when their costs depend on the arguments in ways the existing unknown-operator cost formulas can't express. A puzzle can already run a subprogram under `softfork`. For a single check, I'd like to pass values in scope directly to an operator.

Suppose a future soft fork defines a check that compares a message's digest with an expected value. Its cost could depend on the number of chunks in the message. A Chialisp puzzle could use this expression, where `cost` is the charge specified by that future fork.

```
(verify cost "check-digest" message expected-digest)
```

An upgraded node would check the declared cost and the digest. A node that knows `verify` but predates the new check would accept a well-formed call under consensus rules. Both would charge the same amount for a successful call. The puzzle supplies the expected digest because `verify` can only return nil. This example leaves the index unassigned.

## Backwards Compatibility

Opcode 37 is unassigned today. It runs under the unknown operator rules: in consensus mode it returns nil and costs 1, and under `NO_UNKNOWN_OPS` it fails.

Activating `verify` changes what opcode 37 costs and when it fails, outside the `softfork` guard. Block cost is part of consensus, so old and new nodes would compute different costs for the same block. Activation therefore needs a hard fork, and its height has to be coordinated. This CHIP doesn't set one.

After activation, a new check can be introduced by soft fork. A defined check only adds ways to fail, and its cost equals the declared `COST` that old nodes already charge.

## Rationale

### Why not the `softfork` operator?

`softfork` works, but it is awkward for a single check. The puzzle has to build and quote a subprogram, pass arguments into it and declare the cost of the whole subprogram. `verify` is one operator with normally evaluated arguments.

### Why not existing unknown operators?

Unknown operators already return nil and cost something in consensus mode, so a soft fork could give one of them a meaning. But their cost comes from the opcode bytes: a 2-bit cost function and a multiplier. The cost of a new check has to fit that formula, which is coarse, and some cost functions also depend on argument sizes. With `verify`, the caller states the cost, and the check defines which costs it accepts.

### Cost

`COST` is the operator's total charge. No base or per-byte cost is added. Argument evaluation is charged separately, as for every operator.

The minimum of 500 covers the cost of parsing and dispatching a call even when its index is unknown. The upper bound is 2⁶⁴ − 1 so the cost fits a `u64`.

`COST` must be canonical. A soft fork defines a check's cost as a number, and a canonical encoding means that each number has exactly one valid atom.

### Index

`INDEX` is matched as raw bytes. Short readable names such as `"secp256k1"` work, and no number encoding rules apply. No prefix is reserved, because nothing in this proposal needs one.

### Mempool policy

Under `NO_UNKNOWN_OPS`, an unknown index fails. This catches mistakes such as a misspelled index before a spend reaches a block. Consensus accepts unknown indices so that nodes that haven't upgraded can validate blocks after a soft fork adds a check.

## Specification

Opcode 37 is `verify` in the main operator table. Its arguments are evaluated normally before the operator runs. It requires at least two arguments, `COST` and `INDEX`. Any further arguments are passed to the check unchanged and may be atoms or pairs.

Let `remaining` be the cost budget left when the operator runs.

1. If there are fewer than two arguments, fail.
2. `COST` must be an atom that encodes a non-negative integer as a canonical signed big-endian CLVM integer:
   * If the first byte has its high bit set, the number is negative. Fail.
   * If the first byte is `00`, it must be followed by a byte with its high bit set. Otherwise the zero is redundant. Fail. This includes the single byte `00`.
   * After removing such a sign byte, the magnitude can be at most 8 bytes. Otherwise fail.
   * Nil encodes 0.
3. If `COST` is less than 500, fail.
4. If `COST` is greater than `remaining`, fail.
5. If `INDEX` is a pair, fail. Otherwise compare its bytes exactly against the indices defined by consensus. Any atom is allowed, including nil.
6. If the index is not defined:
   * Under `NO_UNKNOWN_OPS`, fail.
   * Otherwise, return nil and charge `COST`.

This CHIP defines no indices.

A future soft fork that defines an index must specify the arguments the check accepts, the costs it accepts and when the check passes. A defined check must return nil and charge exactly `COST` when it passes. It must fail if the arguments or declared cost violate its rules or if the check fails.

A puzzle must wait for the check to activate before relying on it. Until then, consensus accepts a well-formed call without enforcing the intended check.

## Test Cases

These cases give the evaluated arguments of `verify`. Atoms are in hex, `()` is nil, and `(a . b)` is a pair. "Consensus" means `NO_UNKNOWN_OPS` is not set and "strict" means it is set. The budget is large enough unless stated. The charge is the cost of the operator itself.

### Cost encoding

| `COST` | `INDEX` | Mode | Result |
|---|---|---|---|
| `01f4` | `()` | consensus | nil, charge 500 |
| `01f4` | `()` | strict | fail (unknown index) |
| `01f5` | `()` | consensus | nil, charge 501 |
| `008000` | `()` | consensus | nil, charge 32768 (sign byte needed) |
| `00ffffffffffffffff` | `()` | consensus | nil, charge 2⁶⁴ − 1 |
| `01f3` | `()` | consensus | fail (below 500) |
| `()` | `()` | consensus | fail (0 is below 500) |
| `00` | `()` | consensus | fail (redundant zero) |
| `0001` | `()` | consensus | fail (redundant zero) |
| `0001f4` | `()` | consensus | fail (redundant zero) |
| `00008000` | `()` | consensus | fail (redundant zero) |
| `80` | `()` | consensus | fail (negative) |
| `ff` | `()` | consensus | fail (negative) |
| `010000000000000000` | `()` | consensus | fail (more than 8 bytes) |
| `(() . ())` | `()` | consensus | fail (not an atom) |

### Budget

These cases use a nil index in consensus mode.

| `COST` | Budget | Result |
|---|---|---|
| `01f4` | 500 | nil, charge 500 |
| `01f4` | 499 | fail |
| `01f5` | 500 | fail |

### Arguments

| Arguments | Mode | Result |
|---|---|---|
| none | consensus | fail |
| `01f4` | consensus | fail (missing `INDEX`) |
| `01f4`, `(() . ())` | consensus | fail (`INDEX` is not an atom) |
| `01f4`, `()`, `()` | consensus | nil, charge 500 |
| `01f4`, `()`, `(() . ())`, `01` | consensus | nil, charge 500 |

### Indices

Each of these is an unknown index. With `COST` `01f4`, each returns nil and charges 500 in consensus mode, and each fails in strict mode.

`()`, `00`, `0001`, `80`, `ff`, `fffe`, `00ffff`, `ffff`, `ffff01`, `010000000000000000`, `736563703235366b31` (`"secp256k1"`)

`ffff` is allowed here. It is not reserved as it is for unknown opcodes.

### Before activation

Before activation, opcode 37 follows the unknown operator rules. `(37 (q . 500) (q))` returns nil in consensus mode, and the operator costs 1. In strict mode it fails.

## Reference Implementation

[clvm_rs PR #896](https://github.com/Chia-Network/clvm_rs/pull/896), verified at commit `0656dda703ae32532b4459b9e6dd4090cbc27e3f`. The `ENABLE_VERIFY` flag enables `verify`. See the [operator and its unit tests](https://github.com/Chia-Network/clvm_rs/blob/0656dda703ae32532b4459b9e6dd4090cbc27e3f/src/verify_op.rs).

## Security

* Nodes that implement `verify` agree on the cost of a successful call even if only some of them recognize its index.
* The minimum cost of 500 limits how many `verify` no-ops fit in a block.
* Strict mode rejects unknown indices, so the mempool doesn't relay spends that use checks it doesn't know.
* A puzzle that uses a check before activation is not protected by it. Wallets and puzzle authors must wait for activation.
* Each future check is responsible for choosing a cost that covers its work. The caller's declared `COST` is only valid if the check accepts it.

## Additional Assets

None.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
