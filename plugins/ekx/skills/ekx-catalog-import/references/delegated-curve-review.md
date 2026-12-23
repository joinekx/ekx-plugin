# Independent curve review

Use this for every curve import (SKILL.md, step 7). Give each product line to a fresh reviewer
agent that did not prepare the import. The reviewer judges source evidence and proposed curves;
it calls no EKX mutation tool and edits nothing. A separate user approval is unnecessary unless
the user asks to review personally.

## Read the PDF before revealing the proposed curve

For a PDF, give the reviewer the unmarked original page, revision and requested product, rating,
boundary and conditions first. Keep the overlay, proposed values and preparer’s interpretation
out of this first reading. Have the reviewer record the following observations independently.

- Read the label and its neighbours from an original-resolution crop. Include all nearby trace
  starts or the entire leader to its arrowhead. List the labels in order and identify exactly
  where the requested line starts. A second vote on the same reduced preview can repeat the
  same mistake. If the labels are still indistinct, retrieve the original or leave review pending.
- Read at least two labelled ticks on each axis, including units and any multiplier. Check each
  inset separately. Record both endpoints, any continuation, and readings at a knee and in the
  fast section. On a steep run, compare current at fixed time as well as time at fixed current.
- Distinguish an actual end from clipping at the printed border. Inspect overlaps and the last
  visible segment closely. Never add a continuation from a different publication to match a table.
- At a crossing, enlarge the unmarked area from the labels through the bend. Follow the direction
  of the ink on both sides. At several separated time rulings where the possible paths diverge,
  record the two adjacent printed current values that bracket the requested stroke. Include the
  scale factor. Two strokes can fall between the same rulings. Check where each enters and
  leaves any shared ink. Leave the choice unresolved when the original cannot distinguish them.

## Compare with the proposal after recording the source reading

- The build ID, every curve reference and its exact current review fingerprint.
- Canonical source and extracted overlay images for every graph, source identity/revision and
  target part/rating, axes, settings, conditions and tolerance meaning. Missing evidence is a rejection.
- Review sheets: every rating of the line drawn on log-log axes with equal-length decades, at most
  about 12 ratings per sheet. Draw minimum melt solid, total clear dashed and an average curve
  dotted, using the stored points joined by straight segments, as EKX evaluates them.
- Per-rating numbers: the first point as a multiple of rating; the time at 2x, 5x, 10x and 20x
  rating for each curve (none when the curve does not reach that current); and, for a melt/clear
  pair, how many total-clear points are faster than minimum melt at the same current.
- The planned records: rating, voltage, speed, source revision, and whether each is a pair or an
  average curve.

## Review the source and applicability

Verify units and log-axis decades, current reference and any rating scaling, source/target family
and rating applicability, both authored boundaries, settings, tolerance and total-clearing meaning.
Compare representative times with the manufacturer source. State any unproved installation
conditions separately: acceptance of source geometry does not prove installed study usability.
A source ambiguity needing an engineer choice stays blocked until that choice is supplied.

## Check the printed path and the pair

1. Compare the proposed line with every recorded interval. Neighbouring ratings can cross.
   Reject a switch to another line even if the endpoints agree. A tenfold difference from
   nearby ratings is a reason to recheck the label, units and multiplier.
2. For a verified fuse limit, follow the original point order through turns and vertical steps.
   Reject invented turns, missing branches and points rearranged by current. At each current
   check every intersection, including both ends of a vertical step. EKX reads the fastest
   minimum melting time and the slowest total clearing time.
3. For the same part, rating and setting, total clearing must never be faster than minimum
   melting anywhere in their shared current range. Check between stored points and on both
   sides of jumps. Keep the separate published endpoints of the two curves.

Do not judge a rating against a fixed time at a multiple of rating: time-delay rules differ by fuse
class (Class J and RK time-delay fuses hold at least 10 s at 500%; Class CC, Class G and
supplementary fuses are defined at 200%), and a library's speed label is not a fuse class. Do not
reject a rating only because its curve covers part of the range.

On a band several ratings share, the lowest rating's curve keeps the printed list ("60A, 70A, 80A,
90A, 100A") as its name, and that list is what gives each other rating its copy. Do not ask for it
to be renamed; the import refuses a name or rating correction on a shared band.

## Output and use

Compare the recorded readings with the normalized overlay. Resolve differences from a sharper crop,
a different landmark or a matching manufacturer table. Agreement on the wrong label or a trace
ending early can survive every shape check. Reject any unresolved material discrepancy and report
the affected interval, label or endpoint so the preparer can correct it.

The reviewer returns accept or reject for every curve reference and fingerprint, with a concise
reason and the source comparisons supporting its decision. Keep the decision with the review
packet. Accept only that unchanged fingerprint; retrieve fresh images and request a new independent
review after a correction. For rejected curves, use the offered correction or rejection operations
and preserve a required-curve blocker when no usable curve remains. Report decisions, saved links
and remaining limitations to the user.
