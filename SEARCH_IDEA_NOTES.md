# Search idea notes: trust a decisive reduced fail-high

## Upstream base and its evidence

- **"Simplify TT cutoff and penalize condition checks"** (e7b67b9, Sep 2026).
  Passed STC and LTC as a non-regression: LLR 2.95, 132,800 games. The idea is
  to stop doing work whose result is already known, and to drop useless TT
  entries early.
- **"Bump history update depth when static eval did not foresee the best value"**
  (cc5e425, Nov 2026). Passed STC (LLR 2.94) and LTC (LLR 2.94). Ported from
  Stormphrax, Viridithas and Alexandria.
- **"Simplify singularDepth from the bonus formula"** (49ea5de, Sep 2026).
  Passed STC and LTC non-regression (LLR 2.93 and 2.95).

What the record says: recent single search patches gain about 0 to 3 Elo at LTC.
The "+44 Elo" of Stockfish 19 is the whole release cycle, and most of it is the
new net (SFNNv16). No recent search patch alone gives +10 Elo. So the best bet
is a cheap, safe cut, not a new search layer: cuts pass more often than new
mechanisms, and they help at every time control.

## This patch: one topic

At a non-PV node, an LMR reduced search that returns `beta + 48` or more has
already settled the node. A non-PV node only needs a bound, so the full-depth
re-search confirms a cutoff that is already clear. This patch skips that
re-search. It adds no search: it removes one.

- Safe limits: non-PV nodes only, never on a decisive score, margin 48 cp.
- Bench: 2,429,098 -> 2,276,439 nodes (-6.3%).

## Honest expectation

- **Elo:** 0 to +2, and the sign is not known. The gain comes from time saved
  per move, which can buy depth. The risk is that a reduced search can overstate
  a move, so a wrong cutoff can spread up the tree.
- **Pass rate:** moderate. The conditions copy the safety logic of ProbCut, which
  is well tested upstream, but the idea itself is new.
- **Not verified here:** no games were played. Only the build, the bench and the
  mate checks were run.

## The opposite-direction idea (separate, not in this patch)

My habit is to add search: extensions, guards, extra nodes. The opposite is to
reuse what the search already knows and stop paying twice.

The highest-leverage version is a **reduction verification cache**: when a
reduced search at a node fails high, store that lower bound with its depth and
its move, then reuse it at the parent and in later iterations instead of paying
for a second full-depth visit. Today the same reduction is re-searched again and
again, because the result lives only in the TT with a lowered depth. Caching it
as a first-class bound turns repeated re-search into reuse.

That is a search-architecture change, not a margin tweak. It is the one idea
here that could plausibly reach +10 Elo, and it is the one I would build next.
