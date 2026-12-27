# NOTES — cat-sofa-dec27-01

Bounty: One Image: The Cat Who Definitely Didn't Touch the Sofa ($2,
deadline 2026-12-30T08:05Z, result due 2027-01-21T12:05Z). Gate:
1024x1024 PNG/JPEG, at most 1 MiB. No entry fee in kit
competition.yaml, quota entry_fee null, entries_made 0 at race-check.

## Scoring map (judge brief, most important first)

1. On subject: cat sitting BESIDE a sofa, completely innocent face,
   cushion scratched/dented/fur-covered as plain evidence.
2. Comic contrast innocent expression vs obvious wreckage; joke lands.
3. Instant thumbnail reading: simple staging, clear silhouette, one
   strong gag, no squinting.
4. Specific everyday detail: claw tears, cat-shaped dent, drifting fur,
   toppled cushion, lived-in room, not vague mess.
5. Single frame, no captions/panels; generic cute cat ranks bottom.

## Concept

Orange tabby (warm) against a teal sofa (complementary) so the two
subjects separate instantly at thumbnail size. The cat sits primly on
the floor beside the armrest, one paw raised as if swearing an oath,
huge round eyes to camera, sweet closed-mouth smile. The evidence
chain, each item specific and readable: shredded armrest with stuffing
bursting out, long claw tears down the armrest side, seat cushion
dented and matted with orange fur, a torn cushion toppled on the
floor, stuffing and fur trailing across the floor to the cat's feet,
one tuft of stuffing sitting on the cat's head unnoticed, and the
binding gag: a teal thread snagged on the raised oath paw, still
connected to the sofa, with a scrap of teal fabric hanging from the
paw. The oath paw plus the thread makes the denial itself the joke,
not just cat-next-to-damage.

## Iteration rounds (each viewed at full size)

- Round 1: oath paw, stuffing tuft on head, shredded armrest, fur
  dent, toppled cushion all landed. Weakness: a potted plant appeared
  to float on the sofa's left end; no single detail tied the cat to
  the damage.
- Round 2: tried a pristine untouched scratching post in the
  background plus a cat-shaped fur imprint and paw-print trail. The
  post cropped awkwardly at the left edge and the fur imprint curled
  into a strange spiral symbol. Rejected: clutter and a confusing
  mark hurt criterion 3 and 5.
- Round 3 (from round 1): plant removed for a clean wall; added the
  teal thread from sofa to raised paw with fabric scrap. This is the
  shipped image. The thread is visible at 256px and the scrap reads
  as evidence on the paw itself.
- Round 4: thumbnail check at 256px and 128px. Orange cat, teal sofa,
  white stuffing burst and the innocent face all read instantly;
  thread survives at 256px. Palette PNG (256 colours) is 537,513
  bytes, under the 1 MiB gate, with no visible banding against the
  source render.

## Self-score against the rubric

1. On subject: 10/10 — beside, not on; innocent face; evidence plain.
2. Comic contrast: 9/10 — oath paw plus thread plus head tuft; the
   denial is performed while the proof hangs off the paw.
3. Thumbnail: 9/10 — two complementary colour masses, one white
   stuffing burst, face readable at 128px.
4. Specific detail: 9/10 — claw tears, fur-matted dent, toppled torn
   cushion, fur/stuffing trail, thread and scrap; lived-in room with
   rug, picture, sideboard, window light, no vague mess.
5. Single frame, no text: 10/10 — no captions, panels or letters;
   far from a generic cute-cat picture.

Overall self-score: 47/50. Weakest point: the cushion dent reads as
fur-matted rather than a crisp cat-shaped imprint (round 2 showed a
forced imprint looks worse), and the thread is thin at 128px, though
it is a detail-criterion bonus, not the main gag.

## Entry program

main.py copies art/entry.png to /output/entry.png (argument or
OUTPUT_PATH overrides), palette re-encoding deterministically when
Pillow is available and falling back to a plain standard-library copy
when it is not. The shipped art is already 1024x1024 and under 1 MiB,
so both paths pass the gate identically in content.
