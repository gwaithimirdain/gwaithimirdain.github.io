---
layout: post
title: "Multidirectional fibrancy"
date: 2026-12-18
---

Motivated by some immediate applications, I'm finally implementing multidirectional parametricity.  The case I really care about is a combination of one direction of parametricity with HOTT (currently Narya has only an either-or), but even this already appears to involve a sticky question about what sort of univalence to expose to the user.

Currently, in HOTT mode Narya exposes the following built-in constants:
```
def isBisim (A : Type) (B : Type) (R : A → B → Type) : Type ≔ codata [
| x .trr : A → B
| x .liftr : (a : A) → R a (x .trr a)
| x .trl : B → A
| x .liftl : (b : B) → R (x .trl b) b
| x .id.e
  : (a0 : A.0) (b0 : B.0) (r0 : R.0 a0 b0) (a1 : A.1) (b1 : B.1)
    (r1 : R.1 a1 b1)
    → isBisim (A.2 a0 a1) (B.2 b0 b1) (a2 b2 ↦ R.2 a2 b2 r0 r1) ]

def glue (A : Type) (B : Type) (R : A → B → Type) (Rb : isBisim A B R)
  : Id Type A B
  ≔ …
```
The "definition" of `glue` is not something a user could give, so I've omitted it.  But the definition of `isBisim` is: it's a higher-coinductive notion of "relational" equivalence.  Informally, a bisimulation equivalence is a correspondence such that anything on either side corresponds to *something* on the other side; and, given two pairs of things that correspond, the induced correspondence between identity types is again an equivalence, coinductively.  This last coinductive destructor would naively be written
```
| x .id
  : (a0 : A) (b0 : B) (r0 : R a0 b0) (a1 : A) (b1 : B)
    (r1 : R a1 b1)
    → isBisim (Id A a0 a1) (Id B b0 b1) (a2 b2 ↦ Id R a2 b2 r0 r1) ]
```
The actual version is a "higher" destructor, meaning that it also pertains to identifications between equivalences rather than a single equivalence.  This is indicated by the suffix `e` on the field name, which causes the context to be degenerated, so that `A : Type` becomes
```
A.0 : Type
A.1 : Type
A.2 : Id Type A.0 A.1
```
so that `A.2 a0 a1` is a heterogeneous version of `Id A a0 a1`, and so on.

This is a good notion of equivalence, in the sense that `Σ (A → B → Type) (R ↦ isBisim A B R)` is equivalent to any other notion of `Equiv A B`, e.g. from the HoTT Book chapter 4.  In particular, if we have a pair of functions back and forth whose roundtrip composites are identities, we can deduce a bisimulation.  Therefore, we can apply `glue` to the result and get an identification in the universe, the primary step in a proof of univalence.

I quite like the notion of bisimulation equivalence philosophically, but that's not the (only) reason Narya uses it.  After all, in practice I expect most people will use univalence by way of some other notion of equivalence, so why not build that notion in instead?  The more justifiable reason is that a bisimulation is almost exactly what you can get *out* of an identification in the universe.  Thus, exposing it as the input to `glue` aligns with the type-theoretic principle of "harmony": the introduction rule should supply exactly what the elimination rule extracts.

I could imagine this even being useful one day.  One of the nice things about HOTT is what I call "definitional univalence": when you make an equivalence into an identification in the universe, then back into an equivalence, what you get out is exactly what you put in, up to definitional equality.  I hope and believe this property will finally make it feasible to actually *use* `Id Type` as *the* "notion of equivalence" in a library for HOTT -- an idea which, despite its obvious desirability from a univalent perspective, as far as I know no other library for homotopy type theory has succeeded in doing.  However, the extent to which this is true depends on what notion of equivalence you use.  All notions of equivalence involve a pair of functions going back and forth (hidden as `trr` and `trl` in the case of `isBisim`), and those are always recoverable definitionally.  But if you want to recover more, you need to use a notion of equivalence that more closely matches what's stored in `Id Type` -- and `isBisim` allows you to match it exactly.

(Actually `isBisim` is not perfect even in that regard; `Id Type` also contains some additional redundant operations -- "uniform fillers" -- that, in the current implementation of `glue`, are deduced from the ones already present.  I left them out because I didn't think anyone would ever want to specify them in any other way, and the above version of `isBisim` is much nicer philosophically.  But from the harmony perspective we really ought to include them as well.)

However, in a multidirectional theory, with an internal parametricity operator `Br` of "bridges" in addition to the observational identity operator `Id`, there is something else we can also get out of `Id Type`: we get an induced bisimulation between bridges.  So in this theory, the good definition of `isBisim` is instead
```
def isBisim (A : Type) (B : Type) (R : A → B → Type) : Type ≔ codata [
| x .trr : A → B
| x .liftr : (a : A) → R a (x .trr a)
| x .trl : B → A
| x .liftl : (b : B) → R (x .trl b) b
| x .id.e
  : (a0 : A.0) (b0 : B.0) (r0 : R.0 a0 b0) (a1 : A.1) (b1 : B.1)
    (r1 : R.1 a1 b1)
    → isBisim (A.2 a0 a1) (B.2 b0 b1) (a2 b2 ↦ R.2 a2 b2 r0 r1)
| x .br.p
  : (a0 : A.0) (b0 : B.0) (r0 : R.0 a0 b0) (a1 : A.1) (b1 : B.1)
    (r1 : R.1 a1 b1)
    → isBisim (A.2 a0 a1) (B.2 b0 b1) (a2 b2 ↦ R.2 a2 b2 r0 r1) ]
```
The type of the new field `br` looks exactly like that of `id`, but it means something different because of the different suffix `p` that corresponds to `Br` in the same way that `e` corresponds to `Id`.  In particular, the homogeneous version of this destructor is
```
| x .br
  : (a0 : A) (b0 : B) (r0 : R a0 b0) (a1 : A) (b1 : B)
    (r1 : R a1 b1)
    → isBisim (Br A a0 a1) (Br B b0 b1) (a2 b2 ↦ Br R a2 b2 r0 r1) ]
```
with `Br` instead of `Id`.  (For the experts in the room, this additional field comes from an additional field in the definition of fibrancy, which is needed to ensure that `Br` preserves fibrancy.)

This also makes sense philosophically: a bisimulation equivalence should induce correspondences on all the data involved in each type, and in an internal parametricity theory the bridge types are such data.  It's still true, no matter how many directions of parametricity there are, that a naive function-based equivalence (which doesn't refer to parametricity in any way) gives *rise* to a bisimulation equivalence in the above sense.  But if you want to be able to specify definitionally everything that you get out of `Id Type`, then you need to be able to give `br` as a separate datum.

However, if this is what we expose to the user, it would mean that the type of `glue` would depend on the parametricity directions in the type theory.  This seems undesirable.  For instance, although currently a Narya file can only import other files that use the same theory (including the same parametricity directions), eventually it would be nice to be able to build a basic library that doesn't use any modal or parametricity features and then import that library into code that does use such features without having to copy all of the code into a separate version of the library that turns the extra features on everywhere.  But if the type of `glue` depends on the theory chosen, it would, at least naively, block this sort of cross-theory import.

Here are a few possible ways forward I can think of.

1. Accept that different theories have different `isBisim`s and different `glue`s.  When importing from a theory with fewer directions of parametricity, the missing fields of `isBisim` are filled in with automatically-derived values.  This should always be possible because we only need the basic first five fields to extract a function-based equivalence, and then from that we can construct the other field(s).  And it allows the user to specify all the data they want when applying `glue`, based on the theory in force at the place where they apply it.  But it breaks the principle that importing another file is basically a shorthand for copy-and-pasting into the current file.  It also has the problem of what to call the new fields, e.g. if there are two directions of parametricity `p` and `q`, do we call them `br_p.p` and `br_q.q`?  (The suffix is not part of the field name and doesn't serve to distinguish fields with the same base name.)  And if we eventually allow "collapsing" of directions, e.g. to import a file using both `p` and `q` into a file that has only one direction `d` by substituting `d` for both `p` and `q`, then is it `br_p` or `br_q` that becomes `br_d`?

2. Use the original `isBisim` with only five fields for all theories, *always* deriving the additional fields such as `br` automatically.  This makes code more consistent across theories.  But it limits the ability of the user to specify all the data involved in an `Id Type`, and damages the nice philosophical justification for `isBisim` in the case when there are parametricity directions (although perhaps not irretrievably?).

3. Use a different notion of equivalence entirely as the input to `glue`.  It should really be a relational/correspondence-based notion, to at least let the user specify its instantiations; but we could use the naive notion of "one-to-one correspondence": a relation `R : A → B → Type` such that each `Σ B (b ↦ R a b)` and `Σ A (a ↦ R a b)` are contractible.  This treats all theories more even-handedly -- instead of theories with parametricity directions being second-class citizens who get some of their data derived automatically, *all* theories, even plain HOTT, are similarly second-class with some of their data derived automatically.  It would also be closer to how most users will probably actually want to apply `glue`, and it would avoid the need to export a separate codatatype `isBisim` entirely.  However, it's the furthest away from the "harmony" perspective, and gives the user the least freedom in specifying exactly the behavior of an element of `Id Type`.  It would also require changes to currently extant code.

I'm still pondering which I think is best.  I would very much like to hear others' opinions!
