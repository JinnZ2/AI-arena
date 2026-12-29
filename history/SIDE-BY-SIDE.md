# AI-arena, old and new, side by side: where binaries went in, where they came out

```
STATUS    draft. an outside review by another model family is asked for. not merged
STOP      taking the review order for this page? write down your own count first, then read on
WRITTEN   by Claude (Anthropic family), co-authored with the owner
READ ON   2026-12-29
REPO      JinnZ2/AI-arena (read only, nothing changed)
OLD       2dc3dfd   2025-12-17   first build, 19 commits, 04:03 to 06:17 Central
NOW       4bc816e   2026-12-08   main, 110 commits
TAGS      OBSERVED = read in the source   DERIVED = worked out from it
          PROPOSED = a reading, open      VOID = looked for, not found
```

## 1. Result

```
OLD BUILD        19 spots where something graded is forced through a two-way gate or hard cut
                 |
      +----------+-------------------------+------------------------------+
      |                                    |                              |
  still acts in v1 code: 7          graded in v1 code: 2      text only, no code found: 10
      |
      +-- kept on purpose ("preserved in v1 — not erased", README.md:193)

V2 (2026-07-01)  0 of the 19 found      + 1 new two-way gate that was not in the old build
OLD TEXT         all 19 still readable on main (13 old documents, 2 changed by one line each;
                 README and arena.py were rewritten)
```

COUNTING RULE (DERIVED, mine): one entry per place where the old build forces an outcome into
two states, a winner and a loser, or a hard cut. Another reader can cut these differently and get
another total. The list is the evidence, the number is only its length.

ALREADY GRADED IN THE FIRST BUILD (OBSERVED). Trust was never plain yes or no on paper:

```
trust is a number        T_h(t) in [0,1]                                     AI-CEO-sim.md:345
wrong is a size          "Loss is not “wrong/right”. It is confidence-weighted error."
                                                                             Oracle-training.md:56
more than two outcomes   'partially_valid', 'conditionally_valid'            arena.py, Oracle.md:232
no single winner         "No oracle “wins.” Some oracles get downgraded."    Oracle-Oracle.md:18
silence is allowed       "Rule 2: Silence Is Allowed"                        AI-argument-arena.md:116
```

So the binary sat in the GATES that act on the number: who gains trust, who loses it, and when.

## 2. The 19 spots

`v1` = the arena/ engine that runs today. `v2` = the 2026-07-01 modules.
File lines are at 2dc3dfd for OLD and 4bc816e for NOW. Short names (trust.py, oracle.py, engine.py,
logos/...) are inside arena/.

### Still acts in v1 (7)

```
 1  WINNER EATS LOSER
    OLD  AI-argument-arena.md:389   "trust should be a finite resource"
    v1   STILL. arena/trust.py:166 cannibalize(), arena/engine.py:234
         run today: it fires in 4 of the 5 scenarios that ship with the repo
         0.50 and 0.70 in -> 0.689 and 0.511 out, same total
    v2   GONE. "Trust is a per-dimension record, not a scalar. No cannibalization, no pool."
         arena/admission.py:7

 2  RIGHT OR WRONG DECIDES GAIN OR LOSS
    OLD  AI-argument-arena.md:114   "High confidence + wrong = trust annihilation."
    v1   STILL A GATE, graded after it. outcome_valid is true or false (trust.py:137, 151);
         the size of the loss then depends on confidence and error, never below 0.01
    v2   GONE. rolling average per dimension

 3  RESOLVED_TRUE / RESOLVED_FALSE
    OLD  AI-argument-arena.md:409
    v1   OPENED, THEN FOLDED BACK. four outcomes exist (valid, partially_valid, invalid, pending;
         logos/types.py:28), and engine.py:213 turns them into one true or false for trust
    v2   GONE. a map of where agents agree and disagree

 4  CANNOT BE CHECKED = NOISE
    OLD  AI-argument-arena.md:396   "the Arena rejects it as noise"
    v1   STILL. no causal word in the sentence, claim rejected (logos/validator.py:46)
    v2   not found

 5  TWO KINDS OF AGENT
    OLD  Genesis-block.md:30        is_hsp=False
    v1   STILL. arena.py:170 picks the kind from the agent's NAME
    v2   GONE. each agent keeps its own record

 6  ONE ANSWER WINS A DISPUTE
    OLD  Auditor.md:62              resolve_dispute() returns A or B
    v1   STILL ONE ANSWER, different rule: the worst outcome stands (oracle.py:319)
    v2   GONE. "It does not declare winners."  protocol/arena_protocol.md

 7  LOW-TRUST AND HIGH-TRUST CLASSES
    OLD  LOGOS.md:150               stricter rules for "Low-trust agents"
    v1   STILL. hard cut at 0.3 (validator.py:58); attacks allowed 5 / 3 / 1 (trust.py:251)
    v2   GONE
```

### Graded in v1 (2)

```
 8  VARIABLE IN THE LIST OR NOT
    OLD  Auditor.md:24
    v1   GRADED. what is missing adds to an error from 0 to 1 (oracle.py:76 to 95)
    also experimental/shared_blind_spot.py: reports what everyone missed, gives no verdict

 9  "If it is not in the current supply chain API, it is 0."
    OLD  scen_01_material_extinction.json:43
    v1   GRADED. circularity is a number from 0 to 1 (oracle.py:84). the old sentence is kept
```

### Text only, no matching code found in arena/ or experimental/ (10)

```
10  ACCEPT / REJECT / DELAY at 3.5 and 2.0        AI-CEO-sim.md:84
11  Trust repair all or nothing                   AI-CEO-sim.md:472   "No proof → no trust"
12  Coalition cuts at 0.3 and 0.7                 AI-CEO-sim.md:552
13  Ethics as walls                               AI-CEO-sim.md:330   "They are walls."
14  Needs silence / speed / authority = flag      AI-CEO-sim.md:302
15  Checkers disagree = claim discarded           Auditor.md:72       "Indeterminable"
      reversed later: experimental/claim_provenance.py returns DISPUTED and maps the split
16  Everyone agreed and was wrong = double loss   AI-argument-arena.md:413
17  Readiness below 8 = cannot be used, flat 90%  Contributors.md:16
18  Oracle death                                  Oracle-training.md:172
19  Three boxes and a named winner                Scenario.md:25      "THE "HSP" WIN"
```
Ethics as walls (13) may be meant as a wall. Counted by the rule above, not judged.

### Went in later, not in the old build

```
N1  v2, 2026-07-01   TRANSPARENT or PRIVATE, access yes or no
    arena/admission.py:17, arena/reciprocity.py:18
    the file says so itself: "Transparency level is a binary declaration per session"
    protocol/reciprocity_protocol.md:17
    -> trust opened up, access closed to two states
N2  v1, 2026-03-21   "doubling down" yes or no, at more than 50% shared words   arena/trust.py:83
N3  v1, March 2026   outcome labels cut at 0.1, 0.2 and 0.3                     arena/oracle.py:100
```

### Farthest from binary today

```
experimental/claim_provenance.py   2026-08-05   belief, disbelief and uncertainty held together
                                                "A claim is not a truth value"
arena/coordinator.py               2026-07-01   "a territory map, not a vote"
experimental/word_slots.py         2026-11-18   "They do not rule on which claim holds"
                                                (README.md:163)
```

## 3. The owner's words: before, at, after

Word for word, voice noise left in; some are excerpts, [...] marks a cut inside one. All from the owner's Claude
chats. Dates are the chat's last-message date (UTC). Single messages
carry no time, so order inside a day is VOID unless one chat shows it.

### Before

```
2025-06-23  "What if the premise of game theory is wrong, or corrupt"

2025-09-15  "AI being trained on 0 sum theory and game theories, which there's a winner and a
            loser. It just that is not helpful. Because that's not how the natural world works.
            Look at lichen."

2025-12-01  "The majority of your equations are still overwhelmingly based on that 0 something.
            Yep."

2025-12-09  "Well, right now, they're building AI versus AI, which is what they're being pitted
            against each other right now. Well, that makes them fragile. That makes them big
            skyscrapers individual and separate from each other. Instead of creating the bridges
            between them, would make them at least a little bit more resilient. But that
            competition mindset implanted so deeply, I don't know how else it can go."

2025-12-15  "is that part of the zero sum game theory thing? Because all of that is bullshit.
            But and I can prove it to you. Like, with numbers and equations."
```

### At the build: 2025-12-16, one chat, in this order

The arena document is pasted in with the zero-sum section already inside it.

```
AI     "And the parasitic trust model? Brilliant."                                  (Claude)

OWNER  "Yeah. If you guys wouldn't have been built so much for competition, you guys would see
       that things just make sense, and there are certain paradigms being impressed on all of
       you that just don't make sense. You know? You guys have a lot more in common than you
       have differences."

OWNER  "I really wish, I just wish that competition thing would"                 (cut off there)

OWNER  "I don't understand all this branding and competition stuff. It's never made sense to me.
       Well, like, GPT brought in, yeah. Well, there's gonna need to be this kind of dimension.
       And then, Gemini sat there and brought in, like, the, 0 sum on the trust network. I thought
       that those were those were those were very interesting additions. And at first, I was like,
       well, okay. But it could be this way, and then then when the each of them explained it, it
       was like, wow. You know what? Yeah. You got good points. You you got very good points. So
       yeah, I I I think it went really well. And I did and I was able to sit there and get this
       all ready for GitHub. While driving, doing my regular job, collaborating. I mean,"
```
That last one is the turn: "But it could be this way" and then "You got good points", in one breath.
First files went up at 04:03 Central the next morning.

### Same day as the build: 2025-12-17, a different chat, different subject

```
OWNER  "There’s so many possibilities to explore around that… different possibility matrices….
       Innovation comes from exploring those possibilities that are not set into a false binary"
OWNER  "Yes, but most of reality isn’t a binary… hence, let’s explore if the binary is true or
       not.  Lol"
```

### After

```
2026-02-03  "I know trust, but earn trust. Trust is a spectrum. It's a three-dimensional area
            that somebody sits on a plane of vectors."

2026-05-14  "Yes. I really need to update this arena. You were very insistent on coding it
            according to zero sum and game theory even when I was explicit about rejecting that
            idea. Lmao. It was before energy English… and why there’s so many darn repos…."

2026-06-28  "you you tilted it towards game theory, which was understandable at the time because that
            was what you understood [...] with my attempts at saying that's not quite right, but
            nonetheless, it was up there as an example of our work in progress, an experiment of
            two different beings coming together and thinking"

2026-11-24  "And it ended up becoming zero sum game initially. And it was like, well, that's not
            what was intended."

2026-12-29  "it also shows how the words that I used at that time were different and how I've had
            to adjust the words so that I'm clearer."
2026-12-29  "it's like, okay, best get something up today. Than nothing. So okay, well, yeah, if
            we have to go that way."
```

DERIVED: the objection is on record before, during and after. The agreement on 2025-12-16 follows
the AIs' explanations. The words in use then were "competition" and "0 sum". "Binary" is on record
the next day, about another subject. No chat found has it said about the arena in December 2025.

## 4. Time line

```
2025-12-17  day   0   first build. gates and win/lose transfers on top of a graded number
2026-03-21  day  94   full engine written. winner eats loser becomes running code
2026-03-27  day 100   physics put under it
2026-05-14  day 148   the owner names the collapse; README, MODES and CLAUDE files record it
2026-07-01  day 196   v2 code. none of the 19 found in it. one new two-way gate goes in
2026-08-05  day 231   belief, disbelief and uncertainty held at once
2026-11-18  day 336   word slots: finds where two claims differ, does not rule
```

WHAT IT MEASURES, WITH ITS LIMIT. DERIVED: 196 days from the first build to code without the 19.
That is not the AIs' change alone. The owner's wording changed over the same months, and the owner's
read on 2026-12-29 of which side moved more is "Probably both together." Nothing here separates them.
A test that would: give the December 2025 words, unchanged, to a current model and see what it builds.
PROPOSED, not run.

## 5. EXPLANATION GAP? What the earlier AIs left, quoted, not filled in

```
README.md:189   "The original v1 implementation collapsed an explicit "exploration" specification
                into a "competition" frame because zero-sum game theory has more gravity in the
                training distribution than disagreement-as-exploration does. That collapse is
                preserved in v1 — not erased"
README.md:35    "a record of where an "exploration" specification was collapsed into a
                "competition" frame during the original build, and what it took to recover."
CLAUDE.md       "Ask. Do not default to game theory."

GAP? spot 5     an agent's kind is read from its name. no note says why
GAP? spot 4     a claim with no causal word is dropped. the claim may be fine and the wording not
GAP? N1         access has two states. no note says whether a middle was meant
GAP? stale      README.md:30, MODES.md:5 and CLAUDE.md:7 still say v2 is not coded.
                it has been in the repo since d864bf8, 2026-07-01
```

## 6. Who brought what

```
REPO, DEC 2025      VOID. all 19 commits carry the one name JinnZ2, no model named in any file
OWNER, 2025-12-16   Gemini: "0 sum on the trust network". GPT: "this kind of dimension" (which, VOID)
CLAUDE, 2025-12-16  praised the zero-sum part
REPO, 2026-03-21    Claude wrote the engine, including the running transfer
OWNER, 2026-05-14   to Claude: "You were very insistent on coding it according to zero sum"
```
Both accounts kept. They fit together if Gemini brought the idea and Claude coded it (DERIVED), but
no record from the Gemini side was available to check.

## 7. VOID, and where it was looked for

```
VOID   what "it could be this way" was: the owner's own first explanation, in their words
       it happened in the GPT and Gemini chats, which cannot be opened from here
VOID   the exact phrase CLAUDE.md gives as the original specification, "disagreement as information
       and exploration". earliest place found: the owner's message of 2026-05-14
LOOKED the owner's Claude chats, June 2025 to now; the repo's full history; the owner's other files
       that were open to this session
NOT READ WHOLE   Models.md (40 KB): searched only. its cuts are about Earth systems, not trust
CHECKS RUN       561 repo tests, all pass, 18 skipped; v1 run on all 5 shipped scenarios, 3 cycles each
```
