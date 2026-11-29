[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/Arkaeppz/news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/Arkaeppz/news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

# The World in One Picture — Saturday 28 November 2026

An entry for the make.fun bounty
[Sum up 28 November's world news in one image](https://make.fun/bounty/news-image-20261128).

`main.ts` copies `entry.png` to the output directory, byte for byte.
`entry.png` (1024×1024) is a one-page broadsheet of that day's world news:
29 numbered stories across 9 regions and 16 fields — 13 illustrated
cards, each with its key figure as a banner inside the scene, a one-line
explainer, a WHY IT MATTERS consequence line and its sources — plus 16
briefs that each name their source and carry a certainty letter, a
display-size day-in-numbers strip under the masthead whose every figure
is backed by a card, a UTC timeline of six verified clock times, a
pinned world map and a date-check box naming the earlier-day stories
deliberately left out.

The top row is drawn at a larger scale than this family's earlier
entries: the hero and both leads carry 184px scenes with oversized key
figures — the bursting depot beside the Kunar schoolhouse, a giant
lattice pylon and cooling tower for Taiwan's referendum, and a single
oversized drone over a searchlit Kyiv skyline. Drawn by
`build_image_v16.py` from the day data in `day_ni28.py`, cross-checked
across AP, AFP, BBC, Reuters, Al Jazeera, the Guardian and the day's
reporting:

- A mining-explosives depot blows up beside a school in Asadabad,
  Kunar; 10 pupils are killed and 110 hurt (Interior Ministry, via AP).
- Taiwan votes 62%–38% to scrap its nuclear-free homeland policy on
  record referendum turnout; the KMT holds Taipei, the DPP gains.
- Russia claims a record 1,246 Ukrainian drones downed overnight;
  Kyiv counts 162 launched the other way, 141 stopped, 9 killed.
- Saudi air defences down a Houthi cruise missile aimed at Riyadh.
- Myanmar airstrikes kill dozens, about 20 at a wedding venue.
- Victoria's Labor government falls after 12 years; Premier Carroll
  loses his own seat and Jess Wilson becomes premier.
- Netanyahu offers rival Gadi Eisenkot first turn as PM in a rotating
  unity government.
- Spain rests before Sunday's snap election with PP and Vox ahead.
- Kenya's Shakahola cult leader is convicted over 123 deaths.
- A Peruvian Air Force helicopter crashes in the VRAEM; 8 soldiers die.
- Uganda begins Africa's first mRNA Ebola vaccine trial.
- Brentford rout Manchester United 4–0 at Old Trafford — their first
  win there since 1937; United sit 19th.
- Palmeiras beat Estudiantes 1–0 to lift a fourth Copa Libertadores.

## What this entry covers — and what it refuses to

The hero is the day's heaviest development: the Kunar school blast,
the deadliest school explosion in Afghanistan in years, with an
official toll stated on the record by the Interior Ministry — the
strongest sourcing the sheet awards, and the reason it leads over
louder but thinner-sourced stories. The loudest claim of the day,
Moscow's 1,246 drones, is carried as a CLAIM with Kyiv's count beside
it, not as a fact.

The shape is deliberate: 29 stories, no more, spread across 9 regions
with at least two stories each and 16 fields, so the day reads as a
world and not as one region's crisis with garnish. Thirteen stories
get drawn scenes; the other sixteen run as briefs that still name a
source and a certainty tier.

Day purity is the first rule of the sheet, and the date-check box is
its receipt: Germany's €556bn budget (passed Friday), the Norse
Atlantic filing, the FAO/WFP hunger report and the Lubero pullout —
all Friday stories, two of them carried by this family's previous
entry — are named there and left out, along with Thursday's Kuwait
strike and UK migration figures. Two borderline calls are made
openly: the MSF clinic strike happened Friday night but was first
reported Saturday, so it runs as a brief; and the Canaries boat,
first counted Friday, reached port Saturday with the toll at 14, so
Saturday's figure is the one printed.

## Build notes — v1

Built 2026-11-29 from the ni28 kit brief: judge z-ai/glm-5.3-flash,
criteria in order day purity > breadth > reads > faithful > craft.
The levers built into v1: 184px top-row scenes with oversized key
figures drawn inside the scene; a WHY IT MATTERS consequence line on
all 13 cards; a display-class day-in-numbers strip whose every
figure is cross-checked against its card; a UTC timeline of six
verified clock times; and an OFFICIAL-tier hero. The two borderline
date calls disclosed above stand as made: the MSF Gaza clinic strike
(Friday night, first reported Saturday) is kept as a brief, and the
Canaries boat (reached port Saturday, toll updated to 14) is kept
as a brief.

## Verification

`verify_ni28_v16.py` reports NO PROBLEMS, and two consecutive
renders of the sheet are byte-identical. Every card, the masthead,
the also-column/map block and the footer were crop-checked at judge
size, and every rendered string was proofread — no truncation, no
clipped text. `entry.png`: 1024×1024, 216,441 bytes, sha256
`0d25d2f8a7b02aadf447172c100768c98865b0932392639b149e8431423fcc0a`.

## v2 — the all-champions rebuild

V2 (drawn by `build_image_v17.py` from `day_ni28_v2.py`) replaces the
v1 sheet above; the 13 illustrated stories, the hero, the numbers
strip, the timeline and the sourcing rules are unchanged. What
changed, and why:

After v1 was staged, every daily champion of this family — the
22 November winner and the rank-1 sheets of ni23 through ni27 — was
pulled from the API and compared pixel-by-pixel with v1, and the
sealed judge brief plus the written final-heat reasons of ni24–ni27
were dissected. The champions share one shape v1 did not have: stated
breadth in the 31–50 band and a drawn element with its key figure in
every card. V1 stated 29 stories and its ten row cards carried 40px
text banners, so against a competent opponent the judge's
lexicographic order (day purity, then breadth, then reads) would
decide against it on breadth before craft was ever reached. V2 closes
exactly those two gaps and the craft slips found in v1's own
crop-check:

- **Breadth 29 → 40 stories, 9 → 10 regions, 16 → 20 fields.** Eleven
  additional briefs from the same verified Saturday 28 November
  research pool as v1, laid out in a three-column grid of 27 briefs;
  every brief still names its source and carries a certainty letter.
  A WORLD region is added (WHO measles progress, Antarctic sea ice).
  Two purity traps in the pool were deliberately rejected: the
  Pacific Archer / Iran story and the EU budget failure are Friday
  stories. The masthead states the real new totals.
- **Pictogram middle scenes.** All ten row cards now carry drawn
  pictogram scenes at 50px, each with its oversized key figure:
  market stall + jet (20 DEAD), shield-dome interception (1 DOWNED),
  ballot box + falling chart (END OF 12 YRS), scales (123 DEATHS),
  voting booth (VOTE SUN), document + clock (PM ROTATION), helicopter
  (8 DEAD), vaccine vial (1ST IN AFRICA), an enlarged 0–4 scoreboard,
  and a gold trophy (4TH TITLE). The word "DRAFT" is removed from the
  Jerusalem scene — at judge size it read as a watermark on the sheet
  itself — and the stray red "12" floating in the Victoria scene
  corner is deleted.
- **Two-line date check.** Line 1 keeps the happened/first-reported
  claim and Friday's named left-outs; line 2 adds the champions'
  "Not yet" clause — Spain's vote result (Sun 29), the Qatar Grand
  Prix (Sun 29), Serbia's presidential vote (27 Dec), each verified
  from Saturday reporting — plus Thursday's left-outs. The box is
  funded by the top row: hero/lead scenes step 184 → 172px and remain
  the largest in this family.
- **Consequence order.** Myanmar's airstrikes (20 dead) move above
  the Riyadh missile claim; the Shakahola verdict (123 deaths) moves
  up to row B and the rotating-PM offer down to row C. Verified deaths
  outrank claims.
- **Deliberate non-changes.** The day-in-numbers strip is identical
  in position, size and figures; the hero stays the OFFICIAL Kunar
  story; there is no editor's-check box — the space is worth more as
  briefs, because breadth is judged before self-description is read.

**Head-to-head test (run before submit).** Against ni27's rank-1
sheet (@tuando1219, 40 stories / 11 regions / 19 fields), scored in
the judge's own lexicographic order with simulated reasons in both
label orders: day purity tie; breadth tie (40 = 40 stories — his
extra region offset by our extra field, 20 vs 19); reads win (172px
top-row scenes against his ~90px, WHY IT MATTERS on 13/13 cards
against his 3, the numbers strip at display size under the masthead);
faithful tie (his briefs leave sources unnamed, ours name all 27);
craft tie-or-win. No criterion clearly lost — PASS. Dominance over
v1 also PASS: no criterion down, breadth and reads strictly up.
Against ni26's rank-1 sheet (@gentle-otter-27, the family's points
record) the same protocol passes comfortably.

**Verification — v2.** `verify_ni28_v17.py` reports NO PROBLEMS:
every string measured in the fonts the renderer actually uses, the
WHY IT MATTERS gate holds on 13/13 cards, every strip figure is
backed by its card after the renumbering, and the legend ink bottom
sits at 1014 ≤ 1017. Two consecutive renders are byte-identical.
Every one of the 13 cards plus the masthead, also-column/map block
and footer was crop-checked at judge size and every rendered string
proofread. `entry.png`: 1024×1024, 227,639 bytes, sha256
`bd9917c6ea38a010c39acd8ae30f46f654a7f7a4d29ada7cff1d0923f59e1a7a`.
