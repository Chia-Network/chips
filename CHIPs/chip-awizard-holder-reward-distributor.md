CHIP Number   | 
:-------------|:----
Title         | Holder Reward Distributor
Description   | A singleton that pays rewards to asset holders from posted Merkle roots, with no staking or deposits by holders.
Author        | [aWizard](https://github.com/awizardxch)
Editor        | 
Comments-URI  | 
Status        | 
Category      | Informational
Sub-Category  | Puzzle
Created       | 2026-12-22
Requires      | [0025](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0025.md), [0050](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0050.md)
Replaces      | -
Superseded-By | -

## Abstract

This CHIP describes a reward distributor whose recipients never stake, lock or deposit anything. Anyone the distributor admits may fund a **campaign**: a budget of XCH or one CAT, released at a constant rate between two block heights, for the holders of a target asset such as a CAT, an AMM's liquidity token or an NFT collection. Holders keep the asset in their own wallets. An off-chain engine reads past holdings from the chain, and an operator posts the result as a Merkle root of cumulative earnings. After a dispute window, during which a guardian can veto the root and anyone can contest it by locking a bond, each holder claims the difference between their cumulative earnings and what they have already taken. The distributor is a singleton built on CHIP-0050's action layer and slots. Its puzzles bound how much can leave and when: no root can release a campaign's budget faster than its schedule, no claim can be paid twice or redirected, and whatever is unclaimed can only return to the campaign's creator, once holders have had a full claim window. The puzzles do not verify how a budget is split between holders. That rests on a reproducible calculation, the dispute window, and the parties who settle disputes, and this document says exactly how far that trust extends.

## Motivation

**The problem.** Rewarding the holders of an asset over time is a common need: liquidity incentives, loyalty rewards for an NFT collection, distributions to the holders of a CAT. [CHIP-0051](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0051.md) (Reward Distributor) answers it by keeping the list of recipients and their shares on chain. In its NFT and CAT modes, holders stake the asset. In its managed mode, a manager adds and removes entries. Both are good answers when the recipients are few, or are willing to lock the asset.

They fit less well when the asset has to stay useful. A staked liquidity token cannot be offered, redeemed or moved without unstaking it first. A managed list avoids the lock, but it has to follow every change of balance with a spend of the distributor, so its cost grows with transfers of the asset rather than with claims.

**What this proposal adds.** The recipient list moves off chain and is committed by a Merkle root. One spend settles any number of holders for any number of balance changes, and holders interact with the distributor only when they claim.

**Use cases.**

* A pool creator pays liquidity providers for time held, while their liquidity tokens stay in their wallets.
* A project rewards the holders of its CAT, or of its NFT collection, without asking them to stake.
* Several sponsors reward the same asset at once, each with its own budget, dates and terms, in one distributor.
* A cold wallet or a vault earns rewards, and authorizes a hot wallet to submit its claims.

**Benefit to the ecosystem.** Paying from posted Merkle roots of cumulative earnings is an established pattern on other chains. A shared description lets wallets, explorers and other operators read one claim format and one set of puzzles, in place of a different one for each project.

**Why this is its own CHIP.** CHIP-0050 is a framework, and says that the applications built on it will have CHIPs of their own. This is one such application. [CHIP-0051](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0051.md) is another, and the two keep different things on chain, so neither can be written as an addition to the other. **Rationale** compares them.

**Feasibility.** The proposal needs no consensus change. The puzzles, a driver, an engine and a hosted service exist, are tested, and run on mainnet for holders of liquidity tokens and of an NFT collection (see Reference Implementation, which also states what has not been used there).

## Backwards Compatibility

This proposal introduces no backwards incompatibilities. It describes new puzzles and does not change consensus, the CAT and NFT standards, the Offer format, CHIP-0050 or CHIP-0051.

* It uses CHIP-0050's action layer, slot puzzle and Merkle tree unchanged. It uses a custom finalizer, which CHIP-0050 provides for.
* It is not compatible with CHIP-0051 drivers. The two share a framework, but not state, actions or slot formats.
* The actions of a distributor are fixed when it is launched. A change to any action or to the configuration is a new distributor. The Specification sets out how later versions can be added beside this one.

Alternatives considered and rejected are in **Rationale**.

## Rationale

### Why a separate CHIP

CHIP-0050 is a framework, and its reference implementation anticipates that applications built on it have their own CHIPs. CHIP-0051 is one such application and this is another. They differ in what they keep on chain, so neither is an extension of the other:

| | CHIP-0051 Reward Distributor | This proposal |
|:---|:---|:---|
| Recipients | Entries staked by holders, or added by a manager | Every eligible holder of the target asset |
| Shares | Stored on chain in entry slots | Computed off chain and committed by a Merkle root |
| Change of balance | A spend that updates an entry | Included in the next root |
| Accrual | Rewards per share since the entry was added, by the second | Cumulative amount per campaign and holder, by the block |
| Funds | Epochs shared by all sponsors | One budget per campaign; the remainder returns to its creator |
| Correctness of the split | Enforced by the puzzle, given the entries | Not enforced by the puzzle; reproducible and open to dispute |
| Trusted parties | The manager in managed mode; the curator of the weights in curated NFT mode; none for the split in the other modes | Operator, guardian and admin, within the limits set out under Security |

**Choosing between them.** CHIP-0051's staking modes are the better choice when holders accept a lock, because the puzzle itself enforces the split. CHIP-0051's managed mode is simpler for a short and stable list. This proposal is for assets that must stay liquid, or that have more holders and transfers than an on-chain list can follow at reasonable cost.

### Design decisions

**Cumulative claims.** A root lists what each holder has earned since the campaign began, not what they earned since the last root. A claim pays `cumulative - claimed`. Holders can claim at any interval, skipping roots costs them nothing, and an old proof can never pay twice.

**An emission ceiling in the puzzle.** The puzzle cannot check who held what, but it can check how much a schedule has released. Every root declares a total per campaign, and the puzzle refuses a total above the schedule. A stolen operator key therefore cannot reach the part of a budget that has not been released.

**A dispute window with two checks.** The guardian can veto a pending root at once. A veto alone would make one key the only check on the operator, so anyone else can also freeze a pending root by locking a bond. The bond is returned if the dispute is upheld and forfeited if it is rejected. Without a bond, anyone could stop every root for free.

**Claims that name no generation of the singleton.** A message or signature bound to the current singleton coin becomes invalid as soon as anyone else spends the singleton. With many claimers that would make most claims fail. A claim's authorization instead commits to the claim leaf and not to a coin, so claims from many wallets can be collected and placed in one bundle, in whichever generation has room. The leaf names the distributor, the campaign, the recipient and the cumulative amount, so a replay pays nothing and a third party cannot redirect it.

**Only the holder decides when to claim.** The payout always goes to the address in the leaf, but the claim itself needs that address's authorization, or that of a delegate it granted. This leaves the timing of the payment with the recipient.

**The creator consents by spending a coin.** Creating a campaign requires a message from a coin at the creator's address. Whoever builds the bundle therefore cannot name another party as the creator, who is the one to receive the remainder.

**Slow, cancellable operator rotation.** The guardian can replace the operator key, but only after a delay longer than the dispute window, and the admin can cancel it in the meantime. The guardian cannot install a new operator and post a root in the same moment.

**The claim window follows the last root that owes holders more.** A window counted only from the end of the campaign could pass before a delayed final root became claimable. The puzzle therefore also counts it from the moment such a root becomes claimable, and makes a campaign wait for the root that reaches its end. If that root never comes, a longer fixed period ends the wait, so a creator's remainder cannot be held forever.

**A payment sent to the wrong place can be returned.** The reserve's address is an ordinary address, and someone will pay it by mistake. Anyone can send such a payment back to the wallet that made it. When the sender is not a plain wallet, the guardian can release the payment after a delay. Neither path can reach the reserve.

**Heights, not timestamps.** Holdings change at block heights, and any party can recompute a root from the blocks alone. A schedule in heights gives one exact answer for each block.

**A fixed core and versioned profiles.** The guarantees holders rely on should not change, and the ways to reward them will. Keeping the two apart lets new kinds of campaign arrive as new puzzles beside the old ones, without reopening this document and without touching money already committed.

### Alternatives considered

| Alternative | Why it was not chosen |
|:---|:---|
| CHIP-0051 with staking | Holders give up the use of the asset while they earn |
| CHIP-0051 in managed mode | Every change of balance needs a spend, and the design has no step in which a manager's update can be contested before it takes effect |
| Sending rewards to every holder | Costs one output per holder per period, including dust to holders who will never spend it |
| Roots claimable as soon as they are posted | Leaves no time to stop a wrong root |
| Claims bound to the current singleton coin | Any other spend of the singleton invalidates every waiting claim |
| Verifying holdings on chain | A puzzle cannot read the coin set, and proving the full history of every holder would cost far more than the rewards |

### Community discussion

**How the design was shaped.** The reference implementation has been live on mainnet since November 2026. Its mainnet launch was announced [on X](https://x.com/aWizardxch/status/2126840004819451983) and in the project's Discord server.

**What has been presented, and what has not.** Those posts announced the running system. The idea of making the design a shared standard was raised in the #chips channel of Chia's Discord before this proposal was submitted:

> [The reward distributor proposal, as first put to the channel](https://discord.com/channels/1034523881404370984/1041838182402117672/1585141615926976653)

The link is given so that a reviewer can read what was said there. This text is more detailed than that post, and was not circulated with it.

**What will be added here.** Each substantive objection raised against this proposal, and how the design answers it or, where it does not, why.

No endorsement by the authors of CHIP-0050 or CHIP-0051 is claimed or implied.

## Specification

The key words MUST, MUST NOT, SHOULD and MAY are used in their usual sense.

### What is fixed and what can grow

A CHIP cannot be changed once it is final, and a distributor cannot be changed once it is launched. This specification therefore has two layers, and says how to add to them without changing either.

**The core** is the set of guarantees that make a distributor a Holder Reward Distributor, whatever puzzles it uses. A conforming distributor MUST:

1. take no stake or deposit from holders in order to credit them;
2. commit every term of a campaign, permanently, in an id that its creator has authorized;
3. pay from a posted commitment to **cumulative** earnings, and pay each holder only the part not yet paid;
4. refuse, on chain, a commitment that releases more of a budget than its schedule allows, or less than an earlier active one did;
5. keep every commitment unclaimable for a period in which it can be stopped, by more than one party;
6. pay only the address the commitment names, and only when that address, or a delegate it granted, authorizes the claim;
7. return what is unclaimed only to the campaign's creator, and only after a claim period whose length is fixed when the campaign is created, counted from the campaign's end and, if later, from the moment the last commitment that owes its holders more became claimable;
8. keep the identity of its reserve out of the reach of any solution;
9. be scored by a published, deterministic method, from public inputs, so that anyone can recompute a commitment.

**A profile** is one exact set of puzzles and formats that provides the core. The rest of this Specification, from Terms and roles to Verifying a distributor, defines **profile 1**, which the tree hashes under Reference Implementation identify. Within profile 1 those puzzles are authoritative: where this text and the puzzles disagree, the puzzles decide.

**Growing within profile 1.** These need no new puzzles, and existing distributors can use them:

* **New scoring rules and eligibility terms.** The puzzles read four fields of `params` and commit to all of them. A campaign can carry further terms as described under Campaign terms.
* **New ways to run a role.** Every role is a puzzle hash, so an operator, guardian, admin, router or fee recipient can be a key, a multisig, a vault, or a puzzle that does not exist yet, such as one that demands a proof of the calculation before it approves a root.
* **New ways to hold rewards.** A claim by message works for any address whose puzzle can send one.
* **More data in a manifest**, under the rules in Claim tree and manifest.
* **Other parameters.** Fees, windows, bonds and limits are set for each distributor.

**Growing with a new profile.** Anything that changes a puzzle is a new profile: a new campaign `kind`, a new action, a different state or slot layout, another type of reward asset such as a revocable CAT, a release schedule that is not linear, or another way to settle disputes. A new profile:

* MUST provide the whole core, and MUST publish its puzzles, their tree hashes and its formats;
* MUST change the version in the prefix of any message, campaign id or claim leaf whose layout or meaning changes, so that nothing signed for one profile has a meaning in another. A prefix keeps one meaning forever;
* MUST be launched as new distributors. It cannot alter a distributor, a campaign or a claim that already exists;
* does not need a change to this CHIP. It can be specified in a CHIP of its own, or in any public document that cannot be altered afterwards.

A wallet or an indexer recognizes a profile by rebuilding the distributor's puzzle hash from that profile's puzzles, including its finalizer (see Verifying a distributor). It MUST treat a distributor of a profile it does not know as unknown, and MUST NOT guess from a similar layout.

### Terms and roles

| Term | Meaning | Field |
|:---|:---|:---|
| Creator | Funds a campaign and receives its remainder | `Campaign.creator` |
| Holder | An address that a root credits | the `puzzle_hash` of a claim leaf |
| Operator | Computes and posts roots | `State.engine_ph` |
| Router | Admits campaigns to this distributor | `Config.router_ph` |
| Guardian | Vetoes pending roots, settles disputes, proposes a new operator, releases payments sent to the reserve's address by mistake | `Config.guardian_ph` |
| Admin | Settles disputes, cancels a rotation, reclaims on behalf of a creator | `Config.admin_ph` |
| Fee recipient | Receives the creation fee and forfeited bonds | `Config.dev_fee_ph` |

Every role is a puzzle hash, so any of them can be a single key, a multisig or a vault. `tree_hash` is the CLVM tree hash. `+` between a string and bytes is concatenation. Lists are written `[a, b, c]` and end in nil; pairs are written `(a . b)`.

### Coins

* **Distributor.** `singleton_top_layer_v1_1(action_layer(finalizer, LEAVES_ROOT, State))`. Its launcher id is the `distributor_id`.
* **Reserve.** One coin with the puzzle `p2_delegated_by_singleton`, nonce 0, wrapped in the CAT layer when the reward is a CAT. It holds exactly `State.reserve`: what campaigns still owe.
* **Stray.** Any other coin, of XCH or of a CAT, at the reserve's address. It is not part of the reserve and is never counted. `refund_stray` and `sweep_stray` release it.
* **Claim slots.** CHIP-0050 slots with nonce 1, one for each campaign and holder that has claimed.
* **Delegation slots.** CHIP-0050 slots with nonce 2, one for each owner and delegate.
* **Bond.** At most one coin with the puzzle `p2_delegated_by_singleton`, nonce 3, holding `dispute_bond` mojos of XCH whatever the reward asset. It exists only while a dispute is open.

A distributor pays one reward asset. Rewards in several assets use several distributors.

`LEAVES_ROOT` is the Merkle root, in CHIP-0050's construction, of twelve actions in this order: `init`, `create`, `post_root`, `veto`, `claim`, `reclaim`, `rotate`, `delegate`, `dispute`, `resolve`, `refund_stray`, `sweep_stray`. Every action is curried with the same `Config`.

A spend runs one or more actions, in order, and each receives the state the previous one returned. A spend that runs no action is refused: the action layer asserts that the list of actions is not empty. The singleton and the reserve therefore cannot be recreated without at least one action having been checked.

### Configuration and state

```
Config   [distributor_id, reward_asset, fee_bps, dev_fee_ph, admin_ph, guardian_ph, router_ph,
          dispute_blocks, rotate_delay, delegate_fee, min_campaign_length, max_campaign_length,
          max_campaigns, slot_1st_curry_hash, delegation_slot_1st_curry_hash,
          dispute_bond, bond_puzzle_hash, bond_launcher_hash, reclaim_grace]

State    [reserve, engine_ph, initialized, campaigns, active, pending, rotation, dispute]
Campaign [id, creator, budget, start, end, claim_window, claimed, excluded, owed_since]
Root     [root_id, start, end, root, totals, activates_at]
Rotation [engine_ph, effective_at]
Dispute  [root_id, disputer_ph, bond_parent]

ClaimSlot      (key . (claimed . (left . right)))         key = tree_hash((campaign_id . puzzle_hash))
DelegationSlot (key . (active . (uses . (left . right)))) key = tree_hash((owner . delegate))
```

* `reward_asset` is 32 zero bytes for XCH, or the CAT's asset id.
* `active`, `pending`, `rotation` and `dispute` are nil when absent.
* `totals` is a list of `(campaign_id . total)` pairs in strictly ascending order of id.
* `excluded` is the tree hash of the campaign's list of excluded addresses.
* `owed_since` is the height at which the last root that owed the campaign's holders more became claimable, or 0 before there is one.

Constants: `HEIGHT_WINDOW = 32`, `MAX_EXCLUDED = 16`, and `BURN_PUZZLE_HASH`, which is `0xdead` padded with leading zeros to 32 bytes.

`Config` is fixed for the life of the distributor. The operator is the only role held in `State`, because it is the only one that can be changed.

### Finalizer

The finalizer is CHIP-0050's reserve finalizer with one change: the parent coin id of the current reserve is curried into it, and each spend curries the next one. The upstream version reads that id from the solution, so any coin with the reserve's puzzle hash and exact amount can be named in its place. While the reserve is 0, such a coin costs nothing to create, and once it has been accepted the original reserve coin is no longer the one the singleton spends. With this change the identity of the reserve follows from the singleton's own puzzle hash. A conforming distributor MUST NOT let a solution choose which coin is treated as the reserve.

As in CHIP-0050, an action tags a condition with `-42` to have the reserve emit it, and the amount of the new reserve is the first field of the new state.

### Heights and the prologue

Every action's solution begins with a height `h`. The first action of a spend:

1. asserts `h > 0`, and emits `ASSERT_HEIGHT_ABSOLUTE h` and `ASSERT_BEFORE_HEIGHT_ABSOLUTE h + 32`;
2. makes the pending root active, if `h >= pending.activates_at` and no dispute is open, and sets `owed_since` to that root's `activates_at` for every campaign the root **owes more** (defined below);
3. adopts the pending rotation, if `h >= rotation.effective_at`;
4. stores `h` in the ephemeral state.

Every later action in the same spend MUST name the same `h`.

A root **covers** a campaign when the root's `end` is at or after the campaign's `end`. A new root **owes more** to a campaign when it raises the campaign's total above the one in the active root, or when it covers the campaign and the active root does not. A campaign missing from a root, or no active root at all, counts as a total of 0.

`owed_since` is the root's `activates_at` and not `h`. From that height any holder's claim makes the root active, so nobody has to spend the singleton to start the window, and nobody can move it by waiting.

Because `h` can trail the block that includes the spend by up to 31 blocks, every deadline that protects another party is counted from `h + 32`. Understating `h` can then never shorten it.

Promotion and adoption happen on the next spend of the singleton and not by themselves. A root whose window has passed can still be vetoed or disputed for up to 31 blocks, by a spend that understates `h`, if nothing has spent the singleton since.

### Campaign schedule

A campaign releases its budget linearly. With integer division rounding down:

```
emittable(height) = budget * (clamp(height, start, end) - start) / (end - start)
```

### Actions

Unless noted otherwise, "receives a message from X" is a CHIP-0025 `RECEIVE_MESSAGE` in mode 23: the sender is identified by puzzle hash X, and the receiver by the current singleton coin's id.

**`init` `[h]`**: anyone, once. Requires `initialized == 0`, `min_campaign_length > 0`, `dispute_blocks > 0`, `rotate_delay > dispute_blocks`, `delegate_fee >= 0`, `dispute_bond > 0`, `reclaim_grace >= 4 * (dispute_blocks + 32)`, and 32-byte values for `bond_puzzle_hash`, `bond_launcher_hash`, `admin_ph` and `dev_fee_ph`. Creates the two sentinel slots of each sorted list, with keys of 32 `0x00` bytes and 32 `0xff` bytes, and sets `initialized = 1`.

**`create` `[h, creator, amount, start, end, kind, target, params, nonce, claim_window, auth]`**: the router and the creator together.

* `fee = amount * fee_bps / 10000`, rounded down, and `budget = amount - fee`. Both `amount` and `budget` MUST be positive.
* The campaign id commits to every term:

```
id = tree_hash(["flpcr-campaign-v2", distributor_id, creator, reward_asset, amount, start, end, kind,
                target, tree_hash(params), nonce, fee_bps, claim_window])
```

* Requires `h + 32 <= start <= h + max_campaign_length`, and a length `end - start` between `min_campaign_length` and `max_campaign_length`.
* Requires `4 * (dispute_blocks + 32) <= claim_window <= max_campaign_length`. The lower bound leaves room for the last root, one late veto and its replacement, and time to claim. Longer delays extend the window (see `reclaim`).
* Requires fewer than `max_campaigns` campaigns in state, an id that is not already present, canonical integers, and 32-byte `creator` and `target`.
* `kind` is 1, 2 or 3, and `params` begins with `time_bps, fees_bps, min_balance, excluded addresses` (see Campaign terms). `time_bps` and `fees_bps` MUST be non-negative and sum to 10000, and `fees_bps` MUST be 0 unless `kind` is 1. The list has at most 16 addresses of 32 bytes each.
* Receives `"c" + id` from the router and `"k" + id` from a coin at `creator`. `auth` MUST be 1: a signature is not accepted here.
* Adds `budget` to the reserve and pays `fee` to the fee recipient in the same spend. The deposit is not named. The reserve must grow by the whole budget, so a bundle that does not supply it is invalid.

**`post_root` `[h, root_id, start, end, root, totals, manifest_hash]`**: the operator.

* Requires that no root is pending, `start < end <= h`, and a 32-byte `root`.
* The first root has `root_id == 1`. Each later root has the active root's id plus one, and starts at the height where the active root ended, so roots cover time without gaps or overlaps.
* Each `(id . total)` MUST name a campaign in state, MUST NOT be below that campaign's total in the active root, and MUST NOT exceed `emittable(end)`. A campaign that is still in state and was listed in the active root MUST be listed again.
* Every campaign in state whose `end` is at or before the root's `end` MUST be listed, with a total of 0 if nobody earned. A campaign therefore cannot be closed by leaving it out.
* Once the active root covers a campaign, every later root MUST repeat its total unchanged.
* From `h >= campaign.end + claim_window`, a root MUST cover the campaign. An operator therefore cannot keep a creator waiting by raising a total a little at a time and never reaching the end.
* Receives `"p" + tree_hash([root_id, start, end, root, totals, manifest_hash])` from the operator.
* Sets `pending`, with `activates_at = h + 32 + dispute_blocks`.

**`veto` `[h, root_id]`**: the guardian. Clears the pending root it names. Refused while a dispute is open. Receives `"v" + tree_hash(root_id)` from the guardian. The operator then posts a corrected root under the same id.

**`claim` `[h, campaign_id, puzzle_hash, cumulative, proof, insert, slot_info, auth, auth_data, excluded]`**: the holder, or a delegate the holder granted.

* Requires an active root and a campaign that is still in state.
* `puzzle_hash` MUST NOT be the burn address. The revealed `excluded` list MUST hash to the campaign's stored value and MUST NOT contain `puzzle_hash`.
* The claim leaf MUST be in the active root:

```
leaf = tree_hash(["flpcr-claim-v1", distributor_id, campaign_id, puzzle_hash, cumulative])
```

* A first claim (`insert == 1`) proves that no slot exists for its key by spending the two neighbouring slots, which name each other, and recreating them around a new one. A later claim (`insert == 0`) spends the holder's own slot and recreates it with `claimed = cumulative`.
* The amount is `cumulative - claimed`, and MUST be positive. The campaign's total claimed MUST NOT exceed its total in the active root.
* The reserve pays the amount to `puzzle_hash`, hinted with `puzzle_hash`.

**`reclaim` `[h, campaign_id, auth, auth_data]`**: the creator, a delegate the creator granted, or the admin.

* Requires all of the following:
    * `h >= end + claim_window`;
    * `h >= owed_since + claim_window`, so holders have had a full claim window since the last root that owed them more became claimable;
    * the active root covers the campaign, or `h >= end + claim_window + reclaim_grace`. The second case is for an operator that has stopped;
    * no dispute is open, and the pending root, if any, does not owe this campaign more.
* The prologue runs first, so a root made active by the same spend has already set `owed_since`, and a reclaim cannot take what that root has just made payable.
* Pays `budget - claimed` to the creator, whoever authorized it, and removes the campaign.
* The message is `tree_hash(["flpcr-reclaim-v1", distributor_id, campaign_id])`.

**`rotate` `[h, new_engine_ph, cancel]`**: the guardian, or the admin to cancel. With `cancel == 0`, receives `"r" + new_engine_ph` from the guardian and records a rotation effective at `h + 32 + rotate_delay`, replacing any earlier proposal. With `cancel == 1`, receives `"x" + new_engine_ph` from the admin and clears the pending rotation, which MUST name that key.

**`delegate` `[h, owner, delegate, grant, insert, slot_info, auth, auth_data]`**: the owner. Grants (`grant == 1`) or revokes (`grant == 0`) a delegate, in a sorted list built like the claim list. The first grant for a pair creates its slot with `uses = 0`. Every later grant or revoke spends that slot and recreates it with `uses + 1`, so a pair that is revoked and granted again never returns to an earlier slot value. Emits `RESERVE_FEE delegate_fee`, so spending the singleton through this action always has a cost. The message is `tree_hash(["flpcr-delegate-v2", distributor_id, owner, delegate, grant])`.

**`dispute` `[h, root_id, disputer_ph, bond_grandparent]`**: anyone who funds a bond. Requires a pending root with that id and no open dispute. Records the dispute, and the root cannot become active until it is resolved. See Dispute bond.

**`resolve` `[h, upheld, sender]`**: the guardian or the admin, named by `sender`, from whom it receives `"s" + tree_hash([root_id, upheld])`.

* `upheld == 1`: the pending root is revoked and the bond is returned to `disputer_ph`.
* `upheld == 0`: the bond is paid to the fee recipient, and the root's window restarts at `h + 32 + dispute_blocks`.

**`refund_stray` `[h, asset, grandparent, sender_key, parent_amount, amount]`**: anyone. Returns a stray to the wallet that sent it.

* `asset` is nil for XCH, or a CAT's asset id. It need not be the distributor's reward asset.
* The recipient is the standard puzzle hash of the synthetic key `sender_key`. The action derives the coin id of the stray's parent from `grandparent`, that puzzle (inside the CAT layer for a CAT) and `parent_amount`, and the stray's coin id from the parent, the reserve's address and `amount`. A payment made by any other puzzle has a different id, and cannot be refunded in this way. That excludes an offer's settlement coin, from which anyone could take the refund, and a singleton, where the refund would be lost.
* The stray pays the whole amount to the recipient, hinted, and asserts that it is at least one block old. State does not change. Emits `RESERVE_FEE delegate_fee`, for the reason given under `delegate`.

**`sweep_stray` `[h, asset, grandparent, parent_full_ph, parent_amount, amount, campaign_id]`**: the guardian.

* The recipient is the guardian's address when `campaign_id` is nil, and otherwise the creator of that campaign, which MUST be in state.
* `parent_full_ph` MUST NOT be the reserve's address for that asset. The coin ids are derived as in `refund_stray`.
* The stray pays the whole amount to the recipient, hinted, and asserts that it is at least `reclaim_grace` blocks old. State does not change.
* Receives `"t" + tree_hash(["flpcr-stray-sweep-v1", distributor_id, stray_id, recipient])` from the guardian, in mode 16. It names no singleton coin, so an approval by several signers does not expire when someone else spends the singleton. It names a coin, which can be spent only once.

Both actions release a stray by sending it, in mode 23, the tree hash of the one delegated puzzle that makes this payment. They derive the reserve's address from `distributor_id`. Two things keep them away from the reserve. The current reserve is always spent in the same bundle with the finalizer's message, and a coin runs one delegated puzzle, so a second message to it is never received and the bundle is invalid. A reserve created in the same bundle is refused because its parent was at the reserve's address, and also because it is too young.

### Authorization by an address

| `auth` | Meaning | Accepted by |
|:---|:---|:---|
| 0, signature | `auth_data` is a synthetic public key whose standard puzzle hash is the address. It signs the message | `claim`, `reclaim`, `delegate` |
| 1, message | A coin at the address sends `"k" + message` | `create`, `claim`, `reclaim`, `delegate` |
| 2, delegate | `auth_data` is `(delegate, uses, left, right, auth, ...data)`. The delegate authorizes by 0 or 1 | `claim`, `reclaim` |
| 3, admin | A coin at `admin_ph` sends `"k" + message` | `reclaim` |

For `reclaim` and `delegate`, a signature is `AGG_SIG_ME` and a message is mode 23, so both are bound to the current singleton coin.

For `claim`, the message is the claim leaf and neither form is bound to a coin. A signature is `AGG_SIG_UNSAFE` over the leaf. A message uses mode 16, in which the sender is identified by puzzle hash and the receiver is not committed.

Wallets and interfaces SHOULD support claims by message, which work for every address type, including vaults and multisigs. Some wallets refuse to sign `AGG_SIG_UNSAFE` with their own keys, so an interface MUST NOT depend on the signature form alone. The message form needs an XCH coin at the rewarded address. The signature form does not, and one approval can cover many addresses.

A claim is not bound to a generation, but it is bound to a cumulative amount. If a new root becomes active before the claim lands and changes that holder's amount, the holder needs a new proof and a new authorization.

Using a delegate spends the owner's delegation slot and recreates it with `uses + 1`. A delegate cannot delegate further.

### Dispute bond

The disputer spends a coin of their own that creates a **bond launcher** holding exactly `dispute_bond` mojos of XCH. The launcher is a puzzle curried with `bond_puzzle_hash`, `distributor_id`, `disputer_ph` and `tree_hash((root_id . root))` of the root being disputed. Two roots can have the same Merkle root, when the later one only closes a campaign, so the id is part of it. The `dispute` action receives the coin id of the disputer's coin, derives the launcher's coin id from it and from those values, and sends that coin, in mode 23, the message:

```
"flpcr-bond-v1" + tree_hash([bond_puzzle_hash, dispute_bond, distributor_id])
```

The launcher creates the bond coin only if it receives this message from the distributor. A bond that was not funded, or was funded with another amount, destination, refund address or root, has a different coin id and cannot open a dispute. The disputer's own spend SHOULD assert the concurrent spend of the singleton coin, so that it cannot be used outside its bundle.

`resolve` releases the bond by sending the bond coin the tree hash of the one delegated puzzle that pays it to the correct recipient.

### Claim tree and manifest

The tree holds one claim leaf for each campaign and holder with a positive cumulative amount, sorted by `(campaign_id, puzzle_hash)`. It uses the Merkle construction of CHIP-0050: each claim leaf is hashed as an atom, `sha256(0x01 + leaf)`, each node is `sha256(0x02 + left + right)`, and a list of `n` leaves is split after its first `ceil(n / 2)`. A proof is `(path . hashes)`, with siblings listed from the bottom up. Bit `i` of `path` is 1 when sibling `i` is on the left.

For every root, the operator MUST publish a manifest containing the root's fields, the total of each campaign, and every claim with its proof. `manifest_hash` is the sha256 of the manifest's canonical JSON, with sorted keys and no whitespace. The puzzle does not check the hash. It is part of the operator's signed message, and so binds the operator to one published manifest.

A manifest MAY carry more keys than these. A reader MUST check `manifest_hash` against the bytes it received rather than against a copy it rebuilt, and MUST ignore keys it does not know when it only needs a claim and its proof.

### Campaign terms

`kind` and `target` name the asset whose holders are rewarded. Profile 1 has three kinds:

| `kind` | Rewards holders of | `target` |
|:---|:---|:---|
| 1 | The liquidity token of an AMM pool | The pool's launcher id |
| 2 | A CAT | The asset id |
| 3 | An NFT collection, one share per NFT | The launcher id of the DID that minted it, or a collection id derived from that DID |

`params` is a list whose fields are, in order: `time_bps`, `fees_bps`, `min_balance`, excluded addresses, allowed addresses, `forward`, gates, boosts, `boost_cap_bps`, `fee_window`, and an optional collection. The puzzle reads the first, second and fourth. The rest are rules for the engine. Further terms can follow, as set out below. All of them are committed by the campaign id and revealed in the `create` spend, so the terms are public and cannot be changed afterwards.

**Further terms.** An extension is a pair `(extension_id . value)` placed after the collection field, which MUST be present, and nil when there is no collection. `extension_id` is the sha256 of the document that defines the extension, so authors need no registry and two extensions cannot be confused. Extensions MUST appear in strictly ascending order of id. An engine that meets an extension it does not implement MUST NOT score the campaign, and an operator MUST NOT admit it: a term that is ignored would pay people the campaign did not mean to pay.

### Scoring

Scoring is off chain. To conform to this CHIP, an engine:

* MUST compute shares only from chain data below the root's `end` (including files whose hash is on chain), the campaign's committed terms, and any other input whose hash the manifest commits;
* MUST be deterministic, use exact arithmetic, and round only when it takes the floor of a holder's cumulative amount, so that two implementations produce the same root;
* MUST weight holdings by the time they were held and never by a single snapshot, so that a position held briefly earns only in proportion to that time;
* MUST credit nothing to the burn address, to excluded addresses, or to coins in transit, such as offer settlement coins. For kinds 2 and 3 it MUST treat every address whose first 20 bytes are all `0x00` or all `0xff` as a burn address: no puzzle is known for such an address, and holders share the rewards without it;
* MUST NOT compute a root while it cannot account for every holder. For a CAT that was issued once, by a TAIL that ties the asset id to a single coin, the unspent coins found MUST add up to the amount issued;
* MUST list every eligible holder, whether or not they have ever claimed;
* MUST be published, together with instructions for reproducing a root.

For time-weighted scoring:

* The blocks of a campaign are the heights `x` with `start <= x < end`. A root that covers `[a, b)` credits those with `a <= x < b`.
* `B(u, x)` is the eligible balance of holder `u` after all the transfers in block `x`. A coin counts from the block that creates it, and no longer counts in the block that spends it.
* The emission of block `x` is `emittable(x + 1) - emittable(x)`, with `emittable` as defined under Campaign schedule and with the campaign's `budget`, which is the amount after the creation fee. The time-weighted part of it is `time_bps / 10000`.
* In each block, holder `u` is credited that part multiplied by `B(u, x)` over the sum of all eligible balances in the block, as an exact fraction. A block with no eligible holder credits no one, and its emission returns to the creator at reclaim.
* A holder's cumulative amount in a root is the sum of their credits from the campaign's `start` to the root's `end`, rounded down once. This holds as long as every earlier active root was the one the engine computes. The next part covers the other case.

**Correcting a wrong root.** A root that became active with another split than the engine's cannot be undone, because holders may have claimed from it. Later roots pay back what it left owing, from new emission only. For each campaign, the engine keeps two exact fractions for each holder `u`: `A(u)`, what has been credited, and `D(u)`, what is still owed, which is negative for a holder who was overpaid. Both start at 0. For each root, in order:

1. Let `N(u)` be the holder's credits, as defined above, in the blocks the root covers.
2. Let `g(u) = min(N(u), -D(u))` for each holder with `D(u) < 0`, and 0 for the others. Let `P` be the sum of all `g(u)`, and `Q` the sum of `D(u)` over the holders with `D(u) > 0`. If `P > Q`, multiply every `g(u)` by `Q / P` and set `P = Q`.
3. Add `N(u) - g(u)` to `A(u)`, and `g(u)` to `D(u)`. If `Q > 0`, also move `P * D(u) / Q` from `D(u)` to `A(u)` for each holder with `D(u) > 0`, using the `D(u)` of step 2.
4. The holder's cumulative amount is `A(u)` rounded down, and the campaign's total is the sum of those amounts.
5. If the root that became active lists other amounts, `A(u)` becomes the listed amount, which is 0 for each holder it does not list. The difference moves to `D(u)`, so that `A(u) + D(u)` does not change.

When every active root is the engine's, `D` stays 0 and this gives the sum above. New emission is the only source, so whatever is still owed when a campaign ends stays unpaid. No holder's amount and no campaign's total falls. A total stays within `emittable(end)`, because after step 5 the amounts `A(u)` add up to the total of a root that `post_root` accepted, and step 3 adds no more than the new emission.

Step 5 applies to every holder, including one the root scored correctly. The part of a mojo that rounding left out of that holder's amount, or their whole amount if it was below one mojo and so not listed, moves to `D(u)`. It stays owed and is repaid like any other debt. If no overpaid holder earns again, a correctly scored holder loses less than one mojo for each wrong root that became active. Keeping these fractions in `A(u)` instead could push a later total over the ceiling.

A root that lists less for a holder than an earlier active root did, or that leaves out a holder an earlier one listed, cannot be continued in this way. It SHOULD be vetoed or disputed. If it becomes active, the engine MUST NOT compute further roots from it.

Fee-weighted scoring for liquidity tokens, gates, boosts and collection ids are defined in the reference implementation's [specification](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/docs/SPEC.md) (section 6). An engine that supports them SHOULD follow it. An operator MUST NOT admit a campaign whose terms its engine does not support.

### Verifying a distributor

A puzzle hash alone does not show that a distributor is sound, because the launcher chooses its first state. Before showing a distributor to users, a wallet or an indexer SHOULD:

1. rebuild the whole puzzle hash of the first singleton coin, and compare it with the chain. That covers the singleton layer, the action layer, the finalizer, `LEAVES_ROOT` from the published actions and the distributor's `Config`, and the first `State`. Checking `LEAVES_ROOT` alone is not enough, because the same actions can be combined with a finalizer that lets a solution name the reserve;
2. replay every spend from the launcher, starting from a state with no campaigns, no roots, `reserve = 0` and `initialized = 0`, and compare each new singleton coin with the puzzle hash rebuilt from the new state and the parent of the new reserve coin;
3. check that the reserve coin holds exactly `State.reserve`;
4. accept a slot only if its parent is a known generation of the distributor, because anyone can create a coin with the same puzzle hash and hint.

## Test Cases

The reference implementation's [test suite](https://github.com/awizardxch/forge-campaign/tree/a0903b023421d030c554d34b1458f65394e0bf8c/tests) has more than 1,300 tests. The tests of the puzzles run the compiled puzzles in the chia-wallet-sdk simulator, for both XCH and CAT rewards. They cover:

* every action, accepted with valid input and refused with each kind of invalid input;
* the emission ceiling, the sequence of roots, and campaigns dropped from a root;
* claims with a forged amount, another holder's proof, a duplicate slot, a replayed authorization or an ungranted delegate;
* the dispute window at the most understated height, early reclaims, reclaims during a dispute, and reclaims around a final root that arrives late or never;
* refunds and sweeps of strays, and attempts to use them against the current, the next and the first reserve;
* unfunded, underfunded and redirected bonds, and both outcomes of a dispute;
* a randomized comparison between the puzzles and an independent model of the same rules in Python.

A mutation script removes each assertion and each emitted guard condition in turn, and checks that a test fails.

[Reference vectors](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/fixtures/vectors_v2.json) for campaign ids and claim leaves are provided for other implementations.

**Cost.** In a simulator run with the previous revision of the puzzles, 1,000 holders each made a first claim by signature. They were paid exactly, in 10 bundles, at an average cost of about 41 million per claim.

## Reference Implementation

The reference implementation is [awizardxch/forge-campaign](https://github.com/awizardxch/forge-campaign/tree/a0903b023421d030c554d34b1458f65394e0bf8c). It is written in Rue 0.8.4 and contains the [puzzles](https://github.com/awizardxch/forge-campaign/tree/a0903b023421d030c554d34b1458f65394e0bf8c/contracts/puzzles/flpcr_v2), a Python driver based on chia-wallet-sdk, the scoring engine, and a service that posts roots and batches claims. Its name for the system is FLPCR, which is why the message prefixes begin with `flpcr`. These prefixes are part of the puzzles, and other implementations of the same puzzles MUST use them.

The upstream puzzles come from [Yakuhito/slot-machine](https://github.com/Yakuhito/slot-machine/tree/2d37ba1014e14220c26a0541b5d3199f9d15ec21) at the commit CHIP-0050 references, and the build fails if their tree hashes change. The files used are identical to those in [the last commit of that repository under the MIT License](https://github.com/Yakuhito/slot-machine/tree/312c423d617438f0b09e1a341b890435f4b029af). The reference implementation is under the MIT License, so anyone may use it. The tree hashes of the puzzles of profile 1, before currying, are:

| Puzzle | Tree hash |
|:---|:---|
| `init` | `497d53fcf69752af8293ff26f9900bb03fd4daa91e9938e020c357d6e8a7fb8a` |
| `create` | `cc7dc8b37d22ba458eb9989967048cf663f92f62b1ff5447731e07b4752e59c5` |
| `post_root` | `b6c157939986e5971623387ce9a7244fd27ae09f5af9ef8ca9d2a557f4d7ff79` |
| `veto` | `0b1f51295aedd8424189f76cb485d7aecdcf264d74762274f265cfc8990cc92a` |
| `claim` | `a73fa71f3e75f818030531bc88cb512761276f0b46e2ca675663f6f254e59610` |
| `reclaim` | `651cb09c48decba581ceac34ba367c1917afe3c5f41edf87b2d28ae28f5678f9` |
| `rotate` | `6aad9ebf400ef1b8184db4a642b606eaa1b5c8ef68803361234b399768a98df0` |
| `delegate` | `3411afe07cb714d28fee677adf4a1874d9044e05fdc54e9110864507bf551a0d` |
| `dispute` | `2aa481c8b17a321ef09385d54a2643a44c75aa9054dbaf6bd08bdb6e2f572f0a` |
| `resolve` | `cd475ec5c87497c6ecbee0098e6cb8557d8f82dcda6786e728ac17fe42ef8a1a` |
| `refund_stray` | `3485240aa7413daa800f4ac15660da1139a26dea9d75f0fd8e89c251efc4e7c7` |
| `sweep_stray` | `011379bb38f4d7aabea75de4a2501a438c20238736f1be053afaa06ffa96bbaf` |
| `bond_launcher` | `e2bcdd66695ee02bfdf4059718a22506a872b47bf4a1fea5d1966cccc582e13a` |
| `pinned_reserve_finalizer` | `7dffc07a066b52d8a0e25c3255e47c2794110fbea0f1ca5b7adc0931a0bc226d` |

The bond launcher and the finalizer are the same as in the revision described before Revision 6. The twelve actions are new builds: they share the configuration, the state and the prologue, so a change to one of these changes all of their hashes.

### Deployment at the time of writing

This section records one deployment on 2026-12-26. It is an example and not part of the specification.

The implementation has run on mainnet since November 2026, including campaigns for holders of liquidity tokens from [Forge](https://github.com/Chia-Network/chips/pull/217) pools. On 2026-12-26, eleven distributors held 16 campaigns. Nine of them, with 14 campaigns, run the previous revision of the puzzles, which has ten actions and counts the claim window only from the campaign's end. They keep it, because a distributor cannot be changed, and they are not distributors of profile 1 as defined here. The other two are distributors of profile 1, with one campaign each. Both have had roots posted and become active, and the first claim, from the NFT campaign, was paid on 2026-12-26. On testnet11, all twelve actions of profile 1 have run on chain. Forge is one user of this proposal and not a requirement of it.

The puzzles accept all three kinds of campaign. The implementation has used them to different extents:

| `kind` | Status on 2026-12-26 |
|:---|:---|
| 1, liquidity token | In use on mainnet. 15 of the 16 campaigns are of this kind, one of them with the puzzles of profile 1 |
| 2, CAT | Run on testnet11 on 2026-12-23 with the puzzles of profile 1, for a CAT that was issued once. The mainnet router admits these campaigns only from the deployment's own administrators, and none has been created yet |
| 3, NFT collection | In use on mainnet with the puzzles of profile 1: one campaign, which started on 2026-12-26. The mainnet router admits these campaigns only from the deployment's own administrators |

Its parameters on mainnet are:

| Parameter | Value |
|:---|:---|
| `fee_bps` | 300 (3%) |
| `dispute_blocks` | 192 (about one hour) |
| `rotate_delay` | 4,608 (about one day) |
| `delegate_fee` | 50,000,000 mojos |
| `dispute_bond` | 110 XCH |
| Campaign length | 77 to 1,681,920 blocks (about 24 minutes to 365 days) |
| `max_campaigns` | 32 |
| `reclaim_grace` | 138,240 (about 30 days), for distributors of profile 1. The nine on the previous revision have no such field |

Its admin and its fee recipient are the same address, a multisig, which does not follow the recommendation under Security that a party settling disputes should not gain from them.

## Security

**This design has not been externally audited.** The reference implementation has been reviewed by its authors with the help of AI models. The findings that called for a change to the puzzles were fixed, and the remaining limits are described below. It holds funds on mainnet. Independent review is requested as part of this CHIP's process.

### Design decisions taken for security reasons

* *The puzzle limits what an operator can release.* The emission ceiling bounds a stolen or dishonest operator to what the schedules have already released.
* *No root is claimable at once.* Every root waits out a window in which more than one party can stop it.
* *The reserve is never named by a solution.* Its identity follows from the singleton's own puzzle hash.
* *A payment has one possible destination.* The claim leaf fixes the address, and whoever submits the claim cannot change it.
* *Terms are immutable.* A campaign's terms and a distributor's configuration cannot be changed after they are set.
* *A late root cannot be reclaimed.* The claim window restarts when a root that owes holders more becomes claimable.
* *Deadlines count from the latest possible height.* An understated height cannot shorten a period that protects someone else.

### What the puzzles enforce

* A campaign's budget is never released faster than its schedule.
* A holder is never paid twice for the same earnings, and a payment never goes to another address.
* Funds leave the reserve in three ways only: to a holder in an active root, to the campaign's creator, or to the fee recipient as the creation fee.
* A root cannot become active before its dispute window ends, or while it is disputed.
* A posted total never falls, and a campaign still in state cannot be dropped.
* A creator cannot reclaim before holders have had a full claim window since the last root that owed them more became claimable, however late that root was.
* A payment sent to the reserve's address can go only to the wallet that sent it or, after `reclaim_grace` blocks and with the guardian's approval, to the guardian or to a campaign's creator.
* If every operating party disappears, the active root stays claimable until each campaign is reclaimed.

### What they do not enforce

**The split between holders is not verified on chain.** If the operator posts a wrong root and nobody stops it within the dispute window, it becomes claimable, and what is claimed from it cannot be recovered. The ceiling applies to a campaign's total and not to each holder, so a wrong root can also lower or omit a holder's earlier unclaimed earnings. The loss is limited to what the schedules have released and holders have not yet claimed.

**Disputes are settled by people.** Anyone can freeze a wrong root, but the guardian or the admin decides the outcome. If the operator colludes with the parties who settle disputes, they can take released, unclaimed rewards. They cannot take the unreleased part of a budget.

| Party | If its key is stolen or misused | Limit |
|:---|:---|:---|
| Operator | Posts a wrong split, or stops posting | Emission ceiling, veto, disputes |
| Guardian | Vetoes every root, settles a dispute wrongly, proposes a hostile operator, or keeps a payment sent to the reserve's address by mistake | Moves no reserve funds; the admin can cancel the rotation; a stray waits `reclaim_grace` blocks, during which anyone can refund one that a standard wallet sent |
| Admin | Settles a dispute wrongly, or reclaims a campaign as soon as its window allows | A reclaim pays only the creator |
| Router | Admits unwanted campaigns, or refuses wanted ones | Cannot touch funds, or name a creator who has not consented |

The operator, guardian and admin SHOULD be held by different parties, and the guardian and admin SHOULD be multisigs or vaults. The puzzle does not require this, so interfaces SHOULD show who holds each role.

The fee recipient gains from a rejected dispute, so it SHOULD NOT be a party that settles disputes.

### Known limits

* **If the operator stops,** holders keep what is in the last active root. Rewards released after that root are not credited, and return to the creator at reclaim, which then has to wait `reclaim_grace` blocks longer.
* **A reclaim ends claims.** Once it is allowed, the creator can take back everything unclaimed. Interfaces SHOULD show the date from which a reclaim is possible, and SHOULD update it when a later root moves it.
* **A creator may wait longer than the claim window.** Every delay of the final root delays the reclaim. The rules of `post_root` and `reclaim_grace` bound what an operator can do alone. Repeated vetoes, or a dispute that is not settled, can still hold a campaign open.
* **An operator that returns very late may be too late.** If no root covers a campaign for `claim_window + reclaim_grace` blocks after its end, the creator can reclaim it, unless a root that owes its holders more is pending or has been claimable for less than a full claim window.
* **An unresolved dispute blocks progress.** While a dispute is open, no root can be posted and no campaign can be reclaimed. If the guardian and the admin were both lost at that moment, holders could still claim from the active root, but the remainder would be locked. This is a further reason to make those roles recoverable.
* **The bond is a fixed amount of XCH.** If its value rises, disputing becomes harder. If it falls, freezing roots becomes cheaper. Each rejected dispute still costs the disputer the whole bond.
* **Dispute windows are short compared with human response times.** The check is only as good as the software watching it. Anyone with a stake in a campaign SHOULD be able to run a watcher that recomputes each pending root. A watcher SHOULD treat a root it cannot recompute as a warning, never as a match.
* **Revocable CATs are outside profile 1.** The reserve and every payment use the plain CAT layer, without the revocation layer of CHIP-0038. A distributor MUST NOT be offered for a reward asset whose coins carry that layer.
* **A payment sent straight to the reserve's address is not a deposit.** It credits no one and never joins the reserve, which grows only through `create`. A standard wallet's payment can be refunded by anyone. Any other payment, such as one from an offer, a vault or a singleton, waits `reclaim_grace` blocks and then depends on the guardian. A revocable CAT sent there cannot be released, and neither can a coin sent to the bond's address.
* **The number of campaigns is limited** by `max_campaigns`, because they are held in state. The admin can reclaim a finished campaign for its creator, so an abandoned one does not hold its place forever.

### Threats and mitigations

| Threat | Mitigation |
|:---|:---|
| A position held for a few blocks to collect rewards | Holdings are weighted by time |
| A claim replayed or submitted by someone else | The leaf names the distributor and the cumulative amount, the slot records what was paid, and the payment goes to the leaf's address |
| Two claim slots for one holder | A first claim spends the two neighbours that prove the key is absent |
| A slot recreated with the same value in one spend, as CHIP-0050 warns | No slot value ever recurs: `claimed` rises with every claim, `uses` rises with every grant, revoke and use after the first grant, and links between slots only tighten |
| A window shortened by an understated height | Every such deadline is counted from `h + 32` |
| A creator reclaiming while the final root is in its window | `reclaim` is refused while a dispute is open or a pending root raises the campaign's total. A root that becomes active after the claim window has passed starts a new one |
| A bond redirected, or reused against another root | The launcher's coin id commits to the destination, the refund address and the root |
| Spending the singleton repeatedly to invalidate other bundles | Claims are bound to no generation. A delegation pays a fee, a dispute locks a bond, and the other actions need a role, or pay a holder at most once per root |
| An operator keeping a finished campaign open to hold its remainder | A root posted after the claim window must reach the campaign's end, and the total is then final |
| Using the release of a stray to take or freeze the reserve | The reserve cannot receive a second message, and a coin whose parent was at the reserve's address, or that is too young, is refused |
| Copied NFT metadata | A collection is identified by the DID that minted it, never by metadata alone |

### Guidance for implementers

* Never offer a holder a claim from a root that is still pending.
* Never show the reserve's address as somewhere to pay, even though a mistaken payment can often be returned. A sponsor who wants to add funds creates another campaign.
* Before signing, rebuild the campaign id or the claim leaf from what the user sees. Do not sign a hash supplied by a server.
* Do not put two payments of the same amount to the same address in one singleton spend, because they would create the same coin twice.
* Watch every distributor you operate or guard, and show the result of the check wherever guardians approve a veto or settle a dispute. If there is no result, say so.
* An action added to these puzzles makes a new profile, and needs its own review.

## Additional Assets

These live beside the reference implementation, in the public [`forge-campaign`](https://github.com/awizardxch/forge-campaign) repository. The links are pinned to the commit this text describes.

* Full specification of the reference implementation, including scoring and the trust model - [`SPEC.md`](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/docs/SPEC.md)
* The puzzles as built: types, and the rules of every action - [`PUZZLES.md`](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/docs/PUZZLES.md)
* The HTTP interface of the reference service - [`API.md`](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/docs/API.md)
* Reference vectors for campaign ids and claim leaves - [`vectors_v2.json`](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/fixtures/vectors_v2.json)
* The pinned tree hashes of every puzzle, including the upstream ones - [`pins.json`](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/contracts/pins.json)
* The findings of the pre-testnet review - [`FINDINGS.md`](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/reviews/2026-10-19/FINDINGS.md)
* License and third-party notices - [`LICENSE`](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/LICENSE), [`THIRD_PARTY_NOTICES.md`](https://github.com/awizardxch/forge-campaign/blob/a0903b023421d030c554d34b1458f65394e0bf8c/THIRD_PARTY_NOTICES.md)

## Revision History

**Revision 9 (2026-12-26).** Text only; no puzzle changed. The deployment section now records the first claim paid on mainnet by a distributor of profile 1.

**Revision 8 (2026-12-26).** Text only; no puzzle changed. The deployment section now records the first two mainnet distributors of profile 1 and the first mainnet campaign for an NFT collection.

**Revision 7 (2026-12-25).** Text only; no puzzle changed. Known limits now say that a watcher treats a root it cannot recompute as a warning. The guidance for implementers now says to watch every distributor, and to show the result, or that there is none, where a veto or dispute is decided.

**Revision 6 (2026-12-23).** The puzzles of profile 1 changed, before any distributor of this profile was launched on mainnet:

* The claim window now also counts from the moment the last root that owes holders more becomes claimable, and a campaign waits for the root that reaches its end. This removes the known limit on late final roots described in Revision 2. `Config` gains `reclaim_grace`, `Campaign` gains `owed_since`, `post_root` has new rules, and the campaign id has a new version prefix.
* Two new actions, `refund_stray` and `sweep_stray`, release payments sent to the reserve's address by mistake.
* The bond launcher commits to the root's id as well as its Merkle root.
* Scoring now names the addresses that count as burned for CATs and NFT collections, and requires a complete account of a CAT's holders.
* Every action has a new tree hash.

**Revision 5 (2026-12-22).** Text only; no puzzle changed. The correction of a wrong root now says what happens to the fraction of a mojo of a correctly scored holder. Known limits and the guidance for implementers warn that a payment sent straight to the reserve's address is lost.

**Revision 4 (2026-12-22).** Text only; no puzzle changed. In the correction of a wrong root, a holder the root does not list now restarts from 0, with the difference still owed, so the next total cannot exceed the ceiling. Leaving out a holder that an earlier root listed is now named as a case that cannot be continued.

**Revision 3 (2026-12-22).** Text only; no puzzle changed. Scoring now defines how later roots correct a root that became active with a wrong split.

**Revision 2 (2026-12-22).** Text only; no puzzle changed. In response to the automated review on the pull request:

* Known limits now states that a final root which becomes active after the claim window has passed can be reclaimed in the same spend. The core, `create`, `reclaim` and the threat table say the same.
* `delegate` now states that every grant and revoke after the first raises `uses`.
* Scoring now defines the block range, the moment at which a balance is read, the emission of a block and the rounding.
* Verifying a distributor now covers the finalizer and the whole puzzle hash.

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/).
