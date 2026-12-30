# Rosetta link

**PROPOSED**, 2026-12-29. Written by Claude for the owner. No second model family has reviewed it.
Read at: this repo [`4bc816e`](https://github.com/JinnZ2/AI-arena/commit/4bc816e6704e70123b902541536154cc7f0c27d8), Rosetta-Shape-Core [`8306c18`](https://github.com/JinnZ2/Rosetta-Shape-Core/commit/8306c186277cc5a122bd1e5f2fe0946ccd21cd27).

[Rosetta-Shape-Core](https://github.com/JinnZ2/Rosetta-Shape-Core) already points to this repo. This page is the link back.

Rosetta-Shape-Core is the system of relations itself. [Geometric-to-Binary-Computational-Bridge](https://github.com/JinnZ2/Geometric-to-Binary-Computational-Bridge) explains how to run it with feedback and control. A shape there is what comes out of the relations. It is not a fixed box to sort things into, and the number of corners is not set in advance. (The owner's framing, 2026-12-29, recorded in Rosetta's [draft pull request 61](https://github.com/JinnZ2/Rosetta-Shape-Core/pull/61), not merged when this was written.)

## How the two connect

Both keep track of where a model of the world stops holding. Here, two reasoners disagree because each one's model reaches a different distance, so the disagreement marks an edge. Rosetta gives every record a `scope` field for the same thing: where a relation holds, and where it stops.

This is a coupling, not an arrow: a change on either side should be readable on the other.

| what they share | here | in Rosetta | carried by code today? |
|---|---|---|---|
| the edge where a model stops holding | a disagreement, and whose prediction then held | `scope`, in `src/rosetta_shape_core/entry.py` | no. PROPOSED |
| the trust record | v1 code: one score per agent. v2 text and `arena/admission.py`: a record per dimension | a March 2026 copy of v1, `atlas/remote/ai-arena/`, which `src/rosetta_shape_core/self_audit.py` reads | one way, by copied file. OBSERVED |
| the consequence of a change | if trust here becomes a record per dimension, Rosetta's check no longer describes it | the check asks for the key `zero_sum_transfer` (`self_audit.py:53`) | no. DERIVED from the two files |

## EXPLANATION GAP?

Rosetta holds only the zero-sum version: `bridges/ai-arena-bridge.json:23` says "sum(agent_trust) = constant". That reads trust as one pool and a disagreement as something with a winner. This repo's own text says more than that.

PROPOSED reading: the idea is larger than either file shows. These are traces already in this repo, quoted as they stand and not filled in:

| where | commit | the words |
|---|---|---|
| `CLAUDE.md:24` | [`49c134ad`](https://github.com/JinnZ2/AI-arena/commit/49c134ad), 2026-05-14 | `disagreement as information and exploration` |
| `README.md:79-80` | [`51cd112b`](https://github.com/JinnZ2/AI-arena/commit/51cd112b), 2026-05-14 | `The disagreement is **information about the boundaries of each paradigm's reach**.` |
| `README.md:127` | [`51cd112b`](https://github.com/JinnZ2/AI-arena/commit/51cd112b), 2026-05-14 | `Trust is **not** a zero-sum pool. Trust is a **paradigm-purchase` |
| `MODES.md:5` | [`7268051f`](https://github.com/JinnZ2/AI-arena/commit/7268051f), 2026-05-14 | `v1 is implemented. v2 is documented but not yet coded.` |
| `arena/admission.py:7` | [`d864bf80`](https://github.com/JinnZ2/AI-arena/commit/d864bf80), 2026-07-01 | `Trust is a per-dimension record, not a scalar. No cannibalization, no pool.` |

## What does not line up today

- The sum is not constant in the v1 code either. Run on 2026-12-29 with `TrustEngine` and two agents at 0.5 each: the total stays 1.0 after a transfer, then reads 1.02 after a concession and 1.05 after an abstention, because both pay a bonus. OBSERVED. Neither file was changed.

Nothing above was corrected in either repo.

## Open (VOID)

- Whether a resolved disagreement should be written into a Rosetta `scope` field, and by whom.
- Whether the connection stated here holds. That is for a reviewer from another model family, and then the owner.

No `.fieldlink.json` was changed or added. Rosetta's own count of one-way links reads those files, so it will still list this repo until one is.
