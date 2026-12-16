# CHIP-0057: Procedures of Version 0

This file gives the procedures of [CHIP-0057](../../CHIPs/chip-0057.md) with the changes of its Extension to CATs applied, as an implementation of version 0 runs them. It is informative: the CHIP defines the procedures, and where this file differs from the CHIP, the CHIP governs. Notation, types and section names are those of the CHIP.

**SpendUnlabeled**, **SpendLabeled** and **DeriveSettlementOutputs** are not changed by the extension and are not repeated here.

## eligible_spend

Inputs:
- *spend*: `CoinSpend` — a coin spend, with its puzzle reveal and solution

Procedure **eligible_spend**, returning (*A*: `G1`, *W*: `Wrapper` or none), or none:
* If *spend*.puzzle_reveal is the standard puzzle: return (its synthetic public key, none)
* Unless *spend*.puzzle_reveal is exactly `cat_v2` — its uncurried module has tree hash `CAT_MOD_HASH`; it has exactly three curried arguments, the first equal to `CAT_MOD_HASH`, the second a 32-byte atom *asset_id*, and the third a puzzle *inner*; and its tree hash equals wrap((*asset_id*, none), tree_hash(*inner*)) — return none
* If *inner* is the standard puzzle: return (its synthetic public key, (*asset_id*, none))
* Unless *inner* is exactly the revocation layer — its uncurried module has tree hash `REVOCATION_MOD_HASH`; it has exactly three curried arguments, each a 32-byte atom, the first equal to `REVOCATION_MOD_HASH`; and its tree hash equals the tree hash of the revocation layer curried with those three atoms — return none
* Let *hidden_ph*: `bytes32` and *inner_ph*: `bytes32` be the second and third curried arguments of *inner*
* Let *hidden_flag* and *revealed* be the first two elements of the CAT layer's inner solution, which is the first element of *spend*.solution; if the solution does not have this shape, return none
* If *hidden_flag* is not nil: return none
* If tree_hash(*revealed*) != *inner_ph*: return none
* If *revealed* is the standard puzzle: return (its synthetic public key, (*asset_id*, *hidden_ph*))
* Return none

A puzzle is the standard puzzle when it uncurries to the `p2_delegated_puzzle_or_hidden_puzzle` module (tree hash `e9aaa49f45bad5c889b86ee3341550c155cfdd10c3a6757de618d20612fffd52`) curried with exactly one argument, the synthetic public key, a 48-byte atom that is the serialization of an element of the prime-order G1 subgroup.

## puzzle_hash_for_pk

Inputs:
- *P*: `G1` — a one-time public key

Procedure **puzzle_hash_for_pk**, returning `bytes32`:
* Let *offset*: `scalar` = int(SHA256(serialize(*P*) || `DEFAULT_HIDDEN_PUZZLE_HASH`), signed=True) mod *r*
* Let *synthetic_pk*: `G1` = *P* + *offset* · *G*
* Return tree_hash(curry(`p2_delegated_puzzle_or_hidden_puzzle`, *synthetic_pk*))

## SendSilentPayment

Inputs:
- *sender_sks*: `list[scalar]` — synthetic secret keys, one per coin in the spend group (n >= 1)
- *coin_ids*: `list[bytes32]` — coin IDs of all coins in the spend group
- *coin_wrappers*: `list[Wrapper or none]` — the wrapper of each coin in the spend group, in the order of *coin_ids* (none for an XCH coin)
- *recipients*: `list[(G1, G1, Wrapper or none)]` — (*B*<sub>scan</sub>, *B*<sub>m</sub>, *W*) entries, where *B*<sub>m</sub> is the second key of the recipient's address and *W* is the asset the entry is paid in (none for XCH). The same entry may appear more than once.
- *amounts*: `list[int]` — the amount paid to each entry, in the order of *recipients*

Procedure **SendSilentPayment**:
* Fail if any *B*<sub>scan</sub> or *B*<sub>m</sub> in *recipients* is the identity element *O*.
* Fail if the *W* of any entry is not in *coin_wrappers*.
* Group *recipients* by *B*<sub>scan</sub>, keeping their order; entries of different assets share a group. Fail if any group has more than *K*<sub>max</sub> entries.
* Let *a*<sub>sum</sub>: `scalar` = (*sender_sks*[0] + *sender_sks*[1] + ... + *sender_sks*[n-1]) mod *r*
* Fail if *a*<sub>sum</sub> == 0
* Let *A*<sub>sum</sub>: `G1` = *a*<sub>sum</sub> · *G*
* Let *coin_id*<sub>L</sub>: `bytes32` = min(*coin_ids*) (lexicographic comparison as raw bytes)
* Let *input_hash*: `scalar` = int(tagged_hash("Chia_SP/Inputs", *coin_id*<sub>L</sub> || serialize(*A*<sub>sum</sub>))) mod *r*
* Fail if *input_hash* == 0
* For each group with scan key *B*<sub>scan</sub>:
  * Let *S*: `G1` = (*input_hash* · *a*<sub>sum</sub>) · *B*<sub>scan</sub>
  * Let *shared_secret*: `bytes32` = SHA256(serialize(*S*))
  * For *k* = 0, 1, ... for each (*B*<sub>scan</sub>, *B*<sub>m</sub>, *W*) entry in the group:
    * Let *t*<sub>k</sub>: `scalar` = int(tagged_hash("Chia_SP/SharedSecret", *shared_secret* || ser<sub>32</sub>(*k*))) mod *r*
    * Fail if *t*<sub>k</sub> == 0
    * Let *P*<sub>k</sub>: `G1` = *B*<sub>m</sub> + *t*<sub>k</sub> · *G*
    * Let *puzzle_hash*: `bytes32` = puzzle_hash_for_pk(*P*<sub>k</sub>)
* For each entry and its derived *puzzle_hash*, have a coin of the spend group whose wrapper is the entry's *W* output CREATE_COIN(*puzzle_hash*, *amount*), where *amount* is the entry's amount in *amounts*, with the memo list (*puzzle_hash*) when *W* is not none. The coin created has puzzle hash wrap(*W*, *puzzle_hash*).
* If n > 1, have each coin in the spend group output its `ASSERT_CONCURRENT_SPEND` condition as described in Inputs for Shared Secret Derivation.

## ScanForSilentPayment

Inputs:
- *b*<sub>scan</sub>: `scalar` — recipient's scan secret key
- *B*<sub>spend</sub>: `G1` — recipient's spend public key
- *A*<sub>sum</sub>: `G1` — sum of the keys of all coins in the group
- *coin_ids*: `list[bytes32]` — coin IDs of all coins in the group
- *outputs*: `list[Coin]` — the additions of the block that were created by a coin spend
- *wrappers*: `list[Wrapper]` — the wrapper list of the block
- *labels*: `map[G1 -> int]` — registered label public keys mapped to label index *m*

Procedure **ScanForSilentPayment**:
* If *A*<sub>sum</sub> == *O*: skip this group
* Let *coin_id*<sub>L</sub>: `bytes32` = min(*coin_ids*) (lexicographic comparison as raw bytes)
* Let *input_hash*: `scalar` = int(tagged_hash("Chia_SP/Inputs", *coin_id*<sub>L</sub> || serialize(*A*<sub>sum</sub>))) mod *r*
* If *input_hash* == 0: skip this group
* Let *S*: `G1` = *b*<sub>scan</sub> · (*input_hash* · *A*<sub>sum</sub>)
* Let *shared_secret*: `bytes32` = SHA256(serialize(*S*))
* For *k* = 0, 1, 2, ..., *K*<sub>max</sub> - 1:
  * Let *t*<sub>k</sub>: `scalar` = int(tagged_hash("Chia_SP/SharedSecret", *shared_secret* || ser<sub>32</sub>(*k*))) mod *r*
  * If *t*<sub>k</sub> == 0: stop scanning this group
  * Let *P*<sub>k</sub>: `G1` = *B*<sub>spend</sub> + *t*<sub>k</sub> · *G*
  * Let *base_ph*: `bytes32` = puzzle_hash_for_pk(*P*<sub>k</sub>)
  * If one or more coins in *outputs* have a puzzle hash among the candidates wrap(*W*, *base_ph*) for *W* in [none] followed by *wrappers*:
    * Record a detection (*k*, *t*<sub>k</sub>, label=None, *W*, coin) for every such coin, *W* being the wrapper under which it matched
    * Continue to *k*+1
  * For each (*label_pk*, *m*) in *labels*, in ascending order of *m*:
    * Let *labeled_ph*: `bytes32` = puzzle_hash_for_pk(*P*<sub>k</sub> + *label_pk*)
    * If one or more coins in *outputs* have a puzzle hash among the candidates wrap(*W*, *labeled_ph*) for *W* in [none] followed by *wrappers*:
      * Record a detection (*k*, *t*<sub>k</sub>, label=*m*, *W*, coin) for every such coin, *W* being the wrapper under which it matched
      * Continue to *k*+1
  * If no match at index *k*: stop scanning this group.

A scanner that works from tweak points replaces the steps down to *S* with *S* = *b*<sub>scan</sub> · *T*, after checking that *T* is a valid element of the prime-order subgroup and not the identity element.

## ScanBlock

Inputs:
- *b*<sub>scan</sub>: `scalar` — recipient's scan secret key
- *B*<sub>spend</sub>: `G1` — recipient's spend public key
- *removals*: `list[CoinSpend]` — all coin spends in the block
- *additions*: `list[Coin]` — all new coins in the block that were created by a coin spend
- *labels*: `map[G1 -> int]` — registered labels

Procedure **ScanBlock**:
* Let *eligible*: `list[(CoinSpend, G1)]` = every *removal* in *removals* for which eligible_spend(*removal*) returns a pair (*A*, *W*), paired with *A*
* Let *wrappers*: `list[Wrapper]` = the wrapper list of the block, computed from *removals* (see Wrapper List of a Block)
* Let *detected_coins*: `set[bytes32]` = {}
* For each (*removal*, *A*) in *eligible* (single-input groups):
  * Run **ScanForSilentPayment**(*b*<sub>scan</sub>, *B*<sub>spend</sub>, *A*, [*removal*.coin_id], *additions*, *wrappers*, *labels*)
  * Add any detected coin IDs to *detected_coins*
* Let *edges*: `set[(bytes32, bytes32)]` = {}
* For each (*removal*, *A*) in *eligible*:
  * Run the full puzzle reveal with its solution, as consensus does, to extract output conditions
  * For each condition with condition code 64 (`ASSERT_CONCURRENT_SPEND`):
    * Let *asserted_coin_id*: `bytes32` = the condition's first argument
    * If *asserted_coin_id* is the coin ID of a removal in *eligible*: add edge (*removal*.coin_id, *asserted_coin_id*) to *edges*
* Let *sccs*: `list[set[bytes32]]` = strongly connected components of the directed graph defined by *edges*
* For each *scc* in *sccs* where len(*scc*) >= 2 (multi-input groups):
  * Let *group*: `list[(CoinSpend, G1)]` = entries of *eligible* whose coin ID is in *scc*
  * Let *A*<sub>sum</sub>: `G1` = the sum of the keys of all entries in *group* (one term per coin)
  * Let *group_coin_ids*: `list[bytes32]` = coin IDs of all entries in *group*
  * Run **ScanForSilentPayment**(*b*<sub>scan</sub>, *B*<sub>spend</sub>, *A*<sub>sum</sub>, *group_coin_ids*, *additions*, *wrappers*, *labels*)
  * Add any detected coin IDs not already in *detected_coins*
