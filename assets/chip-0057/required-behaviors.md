# CHIP-0057: Required Behaviors

Implementations of [CHIP-0057](../../CHIPs/chip-0057.md) should test the following cases, which have no intermediate values to list in the test vectors. Section names are those of the CHIP.

**Addresses**
- A version 31 address is rejected.
- A version 0 address whose payload is not exactly 96 bytes is rejected.
- A version 1 through 30 address with extra payload bytes is accepted, using the first 96 bytes.
- An address in which either key is the identity element, is not on the curve, or is outside the prime-order subgroup is rejected.
- An address with non-zero padding bits, mixed case, a wrong checksum, or more than 1,023 characters is rejected; an all-upper-case address is accepted.

**Sending**
- A spend group whose secret keys sum to zero mod *r* makes the sender fail.
- More than *K*<sub>max</sub> outputs for one scan key in one spend group makes the sender fail.
- When the sender's cycle includes an intermediate coin created inside the transaction, that coin's key and coin ID are included in *a*<sub>sum</sub> and *coin_id*<sub>L</sub>, and the recipient detects the payment.

**Scanning**
- A spend group whose public keys sum to the identity element is skipped.
- A spend that asserts a group member's coin ID without being asserted back is not part of that group, and the payment is still detected.
- A spend that is not an eligible spend contributes no key, no coin ID, and no edge, even when it outputs `ASSERT_CONCURRENT_SPEND` conditions.
- Two output coins with the same one-time puzzle hash are both reported.
- A matching output that wallet policy filters out still advances *k*.

The following cases test Extension to CATs and Payments through Settlement Coins:

**Sending with CATs**
- An XCH coin and a CAT coin bound in one cycle form one spend group, and outputs in both assets to one scan key share one sequence of *k*.
- A CAT coin spent alone is a single-input spend group, and its CAT output is found.
- An output in an asset that no coin of the spend group holds makes the sender fail.
- A revocable CAT spent on the holder's path is an eligible spend, its key read from the holder puzzle revealed in the solution, and its output keeps the revocation layer.

**Scanning with CATs**
- A spend through the revocation layer's hidden (issuer) path is not an eligible spend, nor is a revocable CAT whose revealed holder puzzle does not match the hash the layer holds, nor a CAT inside a CAT. The last two cannot be spent in a valid block, so they test the recognizer alone.
- A wallet's cycle that passes through a coin that is not an eligible spend binds nothing: each eligible coin is its own spend group, a payment derived from the one coin that creates it is found, and the same payment derived from both eligible coins together is not.
- A CAT coin spent in the block whose inner puzzle is not the standard puzzle (a settlement coin, for example) is not an eligible spend, and its wrapper is in the block's wrapper list.
- Without the block's wrapper list a CAT output is missed, and with it every later output of the same spend group to that scan key.
- A block whose wrapper list holds one asset ID both without and with a revocation hidden puzzle hash lists the wrapper without one first.

**Offers**
- A party to an offer that is paid at a silent payment address finds its payment through the settlement coin at *k* = 0 and its own change at *k* = 1, with the maker paid silently, the taker paid silently, or both.
- A party with two requested payments in one asset, both at silent payment addresses or one of them at another address, asserts one puzzle announcement, over the notarized payment that lists both in the order of its offer.
- The notarized payment of an XCH payment through a settlement coin lists it with a memo list, (*p*, *amount*, ()) or (*p*, *amount*, (*p*)), and that of a CAT payment as (*p*, *amount*, (*p*)). In each case the announcement the party asserts is the one the settlement coin creates when every requested payment is rebuilt with its memo list, as the Chia reference wallet does when it takes an offer; an XCH payment listed as (*p*, *amount*) gives a different announcement.

**Compatibility**
- A transaction whose eligible spends are all XCH gives the same spend groups, tweak points and detections with or without the Extension to CATs.
- A scanner without the Extension to CATs finds no payment from a spend group holding both XCH and CAT coins, and a scanner that checks a spend group only against the children of its own coins finds no payment through a settlement coin.
