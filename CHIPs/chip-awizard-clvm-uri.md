CHIP Number   | < Creator must leave this blank. Editor will assign a number.>
:-------------|:----
Title         | On-chain NFT files: the clvm:// URI scheme
Description   | A URI for files stored on chain, or made by a program on chain, for the data and metadata of NFTs.
Author        | [aWizard](https://github.com/awizardxch)
Editor        | < Creator must leave this blank. Editor will be assigned.>
Comments-URI  | < Creator must leave this blank. Editor will assign a URI.>
Status        | < Creator must leave this blank. Editor will assign a status.>
Category      | Process
Sub-Category  | Tooling
Created       | 2026-12-30
Requires      | [0005](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0005.md)
Replaces      | None
Superseded-By | None

## Abstract

An NFT commits to its image and metadata by hash, but its URIs point to servers that somebody has to keep running. This CHIP defines a URI, `clvm://<coin id>/<name>`, for files that live on Chia's blockchain. The coin names a CLVM program and its input files, stored in spent coins. Running the program with the name gives the file. It covers a single picture as well as a generative collection whose thousands of pictures come from one program. The URI goes next to the others in the lists that NFTs already have, and the file still has to match the hash in the NFT. It needs no change to consensus and no new puzzle.

## Motivation

The hashes in an NFT last as long as the chain. The files last as long as somebody pays for a domain, a server or a pin. When that ends, the hash proves which picture is gone, and nothing can bring it back.

Some collections don't have to accept that:

* **Small files fit on chain.** Pixel art, vector art and metadata are often a few kilobytes. Publishing them is a one-time fee.
* **Generative art compresses well.** One program and its parts are enough for every picture in a collection, however many NFTs it has.

What's missing is a URI that wallets, explorers and marketplaces agree on. Without one, each collection would need its own viewer, which is one more site that can go away.

It's feasible today. There are three independent readers: one in Rust, inside a light wallet that asks its own peers, one in JavaScript, in a browser, and one in Python. They agree on all of the test cases below, and on the result and the cost of hundreds of thousands of random programs.

## Backwards Compatibility

Nothing that exists stops working.

* NFTs hold lists of URIs. Software that doesn't know this scheme can skip it and use the next one, as with any other scheme. Collections SHOULD also list an `https` or `ipfs` URI, and SHOULD put it first, since some software only looks at the first URI.
* The NFT1 puzzles, the metadata format and the hashes are unchanged.
* Publishing uses the `REMARK` condition, which has always been valid.

## Rationale

**A URI, and not a new field.** CHIP-5 gives an NFT a data, a metadata and a license list, each with a hash. Later standards took over the same pairs: the handles of [CHIP-54](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0054.md) resolve to NFTs with the same fields, and there are proposals for CAT metadata that pair URIs with a hash. One URI scheme works for all of them, with no change to any. [CHIP-9](https://github.com/Chia-Network/chips/blob/main/CHIPs/chip-0009.md) is an earlier example of a URI in an NFT that carries meaning which can be read without its server.

**A program, and not only bytes.** Storing each picture of a collection would cost too much. A program makes them from shared parts, and an NFT then carries about 100 bytes for each URI. A plain file is the simplest case: the program `5` returns its first file.

**Bytes in the puzzle, and not in the solution.** A coin id commits to the hash of the coin's puzzle. A reader can therefore check what it's given, and doesn't have to trust the node or peer it asked. Nothing commits to a solution in that way. If the bytes were in the solution, whoever answers could make them up.

**A quoted puzzle, read without running it.** If the puzzle could be any program, its conditions could depend on the solution. Requiring `(q . conditions)` removes that, and a reader only has to parse.

**An index, and separate pages.** A spend has to fit in a block, so larger files need several. The index names coins by id, so the pages can be published at any time and in any order before it, and two indexes can share pages.

**`REMARK`, and not a new condition or DataLayer.** `REMARK` is already in consensus, and all full nodes keep the spends. DataLayer stores a root on chain, but the data stays with those who choose to mirror it.

**A narrow syntax.** Libraries for URLs change the case of hosts, resolve `..`, and escape characters. The coin id is lowercase hex, and the name has only characters that no such library touches (apart from the names `.` and `..`, which nobody needs). So there's one way to write each URI.

**Fixed limits.** NFTs can be sent to anyone, and wallets load their files by themselves. Every reader needs limits, and if they differed, a file could work in one wallet and not in another.

**Operators and costs of its own.** Consensus gains operators over time, and the code for the second hard fork (`NEW_COST_MODEL`) changes what many of them cost. An NFT made today has to show the same file after that. So this CHIP lists the operators and their costs itself, as they were when it was written, and a later change to consensus doesn't affect it.

## Specification

The key words MUST, MUST NOT, SHOULD and MAY are to be interpreted as described in [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

### The URI

```
clvm://<coin id>/<name>
```

* `clvm://` is lowercase.
* `<coin id>` is the id of the index coin, as exactly 64 lowercase hexadecimal digits, without `0x`.
* `<name>` is everything after the next `/`. It MAY be empty. It MUST only have the characters `A-Z a-z 0-9 . _ ~ -`. It SHOULD NOT be `.` or `..`, since libraries for URLs take these out. A reader doesn't treat them in any special way.

Anything else, such as a query, a fragment, a second slash or an escaped character, is not a URI of this kind. A reader MUST NOT try to correct it.

An example is `clvm://7f117862e96c52ef46c9ff35861d809e35242af3274ec085ea0de18881acf11c/42.svg`.

The URI doesn't name the network. It belongs to the network of the NFT that it's found in.

### Records

A record is a remark in the puzzle of a spent coin. To read the record of a certain kind from a coin, a reader MUST do the following:

1. Get the coin's puzzle, and check that the coin id is the hash of the coin's parent, the tree hash of this puzzle, and the amount. The coin MUST be spent. If a node or peer sends another coin, another puzzle, or something that the reader can't parse, it hasn't answered, and nothing follows from it about the URI. How a reply is serialized has no meaning. Full nodes send puzzles without back-references, and a reader MAY support others.
2. Check that the puzzle is `(q . conditions)`, where `q` is the atom `0x01` and `conditions` is a proper list. The puzzle isn't run, and the solution MUST NOT be used.
3. Find the first condition that is a proper list and begins with these three atoms: `0x01` (`REMARK`), `clvm-uri` and the kind. What follows them is the content of the record.

If any of this fails, the coin has no such record. Other conditions are ignored, including remarks of other kinds.

There are two kinds:

| Kind | The whole condition | Content |
| :--- | :--- | :--- |
| `index` | `(1 "clvm-uri" "index" PROGRAM FILE ...)` | `PROGRAM`, and each `FILE`, is a proper list of coin ids of 32 bytes each. There MUST be a `PROGRAM`. There MAY be no `FILE`. |
| `page` | `(1 "clvm-uri" "page" BYTES ...)` | `BYTES` is an atom. Anything after it is ignored. |

The amount, the parent and the time of a coin have no meaning. The coins SHOULD have an amount of 0.

### Resolving a URI

1. Read the `index` record of the coin in the URI.
2. For the `PROGRAM` and for each `FILE`, read the `page` record of each coin in its list. Join the `BYTES` in the order of the list. An empty list gives an empty file. A coin MAY be named more than once.
3. Parse the bytes of `PROGRAM` as one CLVM program. They MUST be its shortest serialization, without back-references, and with nothing after it. A reader can check this by serializing the program again and comparing.
4. Run the program with the solution `(name file ...)`: the name as an atom, then each file as an atom, in the order of the index.
5. The atom that it returns is the file. If the program fails, or returns a pair, there's no file.
6. Compare the SHA-256 of the file with the hash that goes with the list where the URI was found: `h` for `u`, `mh` for `mu`, `lh` for `lu`. If they differ, or if there's no hash, the file MUST NOT be used.

A reader that can't resolve a URI goes on with the next one in the list. It MAY try other URIs first.

The type of the file isn't stored. A reader MAY take it from the ending of the name, as in `42.svg`, or from the bytes.

### Limits

A reader MUST resolve URIs that stay within all of these limits, and MUST NOT resolve others:

| Limit | Value |
| :--- | :--- |
| Coins named in an index, counting repetitions | 100 |
| Files besides the program | 16 |
| Bytes of the program and all files together, counting repetitions | 16 MiB (16,777,216) |
| CLVM cost of running the program | 100,000,000 |

The cost is that of running the program, as given in the next section, without a cost for its bytes. A program that costs 100,000,000 is within the limit, and one that costs 100,000,001 isn't. Each new byte costs at least 10, so a program can't make more than 10 MB of them.

### Running the program

The program runs as CLVM does in consensus, with the operators in this table and no others. If it reaches any other operator, it fails. That includes operators that consensus has, such as those for signatures, `softfork`, and `x`, as well as unknown ones, which consensus would take for no-ops. An operator in a part that isn't run doesn't matter.

| | Byte | Cost |
| :--- | :--- | :--- |
| `q` | `01` | 20 |
| Looking up a path, which `0` is too | | 44, and 4 for each step, and 4 for each leading zero byte of the path |
| Any other operator | | 1, and the cost of its arguments, and what's below |
| `((op) arguments)`, which uses the arguments as they are | | 90, and what's below |
| `a` | `02` | 90, and the cost of what it runs |
| `i` | `03` | 33 |
| `c` | `04` | 50 |
| `f`, `r` | `05`, `06` | 30 |
| `l` | `07` | 19 |
| `=`, `>s` | `09`, `0a` | 117, and 1 for each byte |
| `sha256` | `0b` | 407, and 134 for each argument, and 2 for each byte |
| `substr` | `0c` | 1 |
| `strlen` | `0d` | 173, and 1 for each byte, and 10 for each new byte |
| `concat` | `0e` | 142, and 135 for each argument, and 13 for each byte |
| `+`, `-` | `10`, `11` | 99, and 320 for each argument, and 3 for each byte, and 10 for each new byte |
| `*` | `12` | 92, and 10 for each new byte. For each argument after the first: 885, and 6 × (l + m), and l × m / 128, rounded down |
| `/`, `%` | `13`, `3d` | 988, and 4 for each byte, and 10 for each new byte |
| `divmod` | `14` | 1116, and 6 for each byte, and 10 for each new byte |
| `>` | `15` | 498, and 2 for each byte |
| `ash` | `16` | 596, and 3 for each byte of the first argument, and 3 × s, and 10 for each new byte |
| `lsh` | `17` | 277, and 3 for each byte of the first argument, and 3 × s, and 10 for each new byte |
| `logand`, `logior`, `logxor` | `18`, `19`, `1a` | 100, and 264 for each argument, and 3 for each byte, and 10 for each new byte |
| `lognot` | `1b` | 331, and 3 for each byte, and 10 for each new byte |
| `not` | `20` | 200 |
| `any`, `all` | `21`, `22` | 200, and 300 for each argument |

* "Each byte" means each byte of all arguments, as they are, with any leading zeros. "New bytes" are those of the numbers that come out.
* `substr` costs 1, however many bytes it returns, as in consensus. They aren't new bytes, but a part of its first argument, so a reader SHOULD refer to them there and not copy them.
* In `*`, m is the length of the argument, and l is the length of the first argument, or after that the size of the product so far.
* In `ash` and `lsh`, s is the size of the result.
* The size of a number is how many bytes its absolute value takes, without a sign: 0 for 0, 1 for 255 and for -255, 2 for 256.

These are the costs in consensus before the second hard fork (in `clvmr`, those without `NEW_COST_MODEL`). With one exception, the results are those of consensus, too, as described in the [reference for CLVM operators](https://chialisp.com/operators/). These are the details that are easy to get wrong:

* The operator `q`, and the others, are atoms of one byte. `0x0001` isn't `q`.
* The arguments of an operator are a proper list. In the form `((op) arguments)`, `(op)` has one item, which is an atom other than `q`, and how these two lists end doesn't matter.
* Division rounds down, and what's left has the sign of the divisor.
* The second argument of `ash` and `lsh`, and the second and third of `substr`, have at most 4 bytes. A shift is at most 65,535 in either direction.
* **The exception:** if an argument of `*`, `/`, `%` or `divmod` has more than 1,024 bytes, the program fails. The time that these take grows faster than their cost.

This is enough to work with bytes and numbers. Leaving out signatures and curves means that a reader fits in a web page: the one in JavaScript has about 200 lines.

### Publishing

1. Write the program, and test it with each name that will be used.
2. Split the program and the files into pages. A page of 210,000 bytes takes about a quarter of a block, which leaves room for others.
3. Spend a coin for each page, then one for the index. Any coin can create them, and since their puzzles are only a remark, they need no signature.
4. Wait until the index is deep enough that a reorg won't undo it, such as 32 blocks. Then resolve a few URIs from what's on chain, and only then use the coin id in NFTs.

The coins can be spent by anyone who sees their puzzles. That does no harm, since every spend publishes the same record.

### Extensions

The parts are kept separate so that later CHIPs can build on them:

* **New kinds.** A reader ignores remarks of kinds that it doesn't know. A later CHIP can define others, such as an index with compressed files, or one that says more about its content. It should use a new name for the kind, so that `index` and `page` keep their meaning for good.
* **More fields in a page.** What comes after `BYTES` is ignored, and is reserved.
* **Any URI with a hash.** The scheme isn't tied to NFTs. A CAT's icon, a DID's profile or a handle can use it, as long as the hash of the file is stored with it.
* **Shared parts.** An index can name pages that somebody else published, such as a decoder or a font. A coin id never changes its meaning, so this is safe.
* **What the name means.** This CHIP leaves that to the program. A later CHIP could agree on names, such as one that lists all files of a collection.

A file that changes, such as art that follows the state of the chain, isn't covered, because the hash in the NFT is fixed.

## Test Cases

[`test-vectors.json`](../assets/chip-awizard-clvm-uri/test-vectors.json) has a set of coins, and 93 URIs with the hash that goes with each and the file that it stands for, or `null`. There are cases for a plain file, a file in several pages, programs that use the name, each of the limits on both sides, operators, malformed URIs and records, a program that never ends, and a program that isn't in its shortest form.

The [clvm-uri repository](https://github.com/awizardxch/clvm-uri) has the script that makes them, and runs them against the readers there. It also compares the results and costs of random programs with Chia's own CLVM.

## Reference Implementation

The [clvm-uri repository](https://github.com/awizardxch/clvm-uri) is open source under the MIT license. It has:

* [`clvm-uri.js`](https://github.com/awizardxch/clvm-uri/blob/main/js/clvm-uri.js), a reader for browsers and Node, without dependencies.
* [`clvm_uri.py`](https://github.com/awizardxch/clvm-uri/blob/main/python/clvm_uri.py), which publishes files and reads them, in Python. It uses chia-blockchain for coins, and runs programs itself.
* [An example](https://github.com/awizardxch/clvm-uri/tree/main/example): a small generative collection in Chialisp, with a test that publishes it on the simulator and reads it back. It's also on testnet11: `clvm://ef012db41a84f618e174c9b086be18e3f8ee558ce9b216ee7f32b6a2a3ef8d3d/42.svg`.

Besides that:

* A reader in Rust for the Sage wallet, which asks the peers that the wallet is connected to: https://github.com/xch-dev/sage/pull/1162

Some numbers, measured with a generative collection on the simulator:

| | |
| :--- | :--- |
| Art and program | 1.54 MB, in 9 pages and an index |
| Publishing it | 10 transactions, 18.6 billion cost, 0.11 XCH at 6 mojos per cost |
| Making one picture of about 100 KB | up to 2.6 million cost, about 8 ms in Rust or JavaScript |
| In each NFT | about 100 bytes for each URI |

## Security

**Trust in nodes.** The puzzle hash is part of the coin id, and the coin id is part of the URI, so a node or peer can't answer with other content, as long as the reader checks the id of every coin it gets, the index as well as the pages. It can refuse to answer, or claim that a coin doesn't exist. A reader SHOULD then ask another one, and SHOULD NOT remember the failure for long.

**Hostile URIs.** Anyone can send an NFT, and wallets load its files without being asked. A reader MUST apply the limits before it does the work: count the coins before it asks for them, and stop the program when it goes over the cost. It SHOULD also check the cost of an operator before it does the work, ask for a page only once even if an index names it many times, look at no more than a few of these URIs for each NFT, run programs where they can't block anything else, keep what it loaded instead of loading it once for each NFT, and limit how fast it asks for coins, so that it doesn't get in the way of syncing.

**Hostile files.** A file from the chain deserves no more trust than one from a website. SVG and HTML can have scripts and links. Software that shows them MUST do so in a way where scripts don't run and nothing else is loaded, such as an `<img>` element. Software that renders SVG itself MUST make sure that it doesn't open local files that the SVG refers to. It SHOULD also limit the work and memory that an SVG can ask for, since a small one can ask for a lot.

**Links out of a file.** If a picture loads something from a server, it lasts no longer than that server. The program should make files that contain everything they need.

**Permanence.** What's published can't be taken back, by the creator or anybody else. Creators should be sure that they have the right to publish it, and that it doesn't contain anything private. Software MAY refuse to show certain files, as it can with any other URI.

**Different results.** If two readers gave different files for the same URI, the hash would let at most one of them through. The other would show nothing. That's why the encoding, the limits, the operators and their costs are fixed here.

**Load on the chain.** The bytes pay the same cost as any others in a block, and full nodes keep them as they keep every spend. 1 MB takes about 12 billion cost, a little more than a full block. This CHIP doesn't make it cheaper, and large files such as photos and video are better kept elsewhere.

**Privacy.** Asking for coins shows a node or peer which collection somebody looks at, but not which NFT, since the name isn't sent. A web server learns both.

## Additional Assets

* [test-vectors.json](../assets/chip-awizard-clvm-uri/test-vectors.json)

## Copyright

Copyright and related rights waived via [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The code in the clvm-uri repository is under the MIT license.
