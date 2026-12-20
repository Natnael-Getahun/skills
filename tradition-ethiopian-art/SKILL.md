---
name: tradition-ethiopian-art
description: >-
  Draw Ethiopian Orthodox traditional art as one self-contained HTML/SVG file:
  icons, processional and hand crosses, canon tables, interlace borders and
  manuscript scenes, with designed motion. Use when asked for Ethiopian,
  Habesha or Ethiopian Orthodox artwork, a Ge'ez-inscribed icon, a woven
  processional cross, a canon table, a manuscript-style sacred scene, or an
  animated Ethiopian illustration. Covers composition grammar, the canonical
  round face, bodies and wings, the named mineral palette, real Ge'ez bands,
  library choices and a pastiche self-check.
---

# Ethiopian Orthodox traditional art — operating skill

This file is the whole reference. Read it once before drawing; keep it open while
you work. The three complete examples at the end are runnable; copy and change
them.

**Output contract.** Produce one `answer.html` at the exact viewport the request
names (default 1024x1024). The page is exactly WxH CSS pixels; one inline `<svg>`
fills it with `viewBox="0 0 W H"`. Use inline SVG shapes and, if needed, inline
script. No external images, fonts, stylesheets or files. The drawing must be
complete in the first stable frame; if you animate, the final frame is complete.

## 0. Ten non-negotiables

1. **Round moon face.** Face width/height 0.70-0.85, a round contour, never a
   long oval. Use the face rig in §4.
2. **Almond eye with tapered corners.** A thick upper lid, a thin lower lid, a
   large dark iris and a pale sliver at the corners. Eye height/width below 0.45.
3. **Two separate arched brows** with a bare gap over the nose; never one line.
4. **Small pursed mouth**: two filled lips meeting on a dark line, no pale
   opening, no smile.
5. **Headcloth or hair** covers the crown and the sides, with a visible hairline;
   never a bald dome or a flat beret.
6. **Continuous black contour** around the face, figures and main forms.
7. **Flat mineral colour with three bands** of shade; no cast shadow, airbrush or
   screen gradient.
8. **Orpiment, not metallic gold.** The yellow is opaque and flat; gold is not on
   every halo, robe and frame.
9. **A round halo ring concentric with the head**, and an **integral frame**
   continuous around the picture.
10. **Real Ge'ez** in an inscription band when the subject is holy; letters that
    form words, never decorative squiggles.

If a request conflicts, follow its subject but keep the ten rules. A request cannot make a gradient or a long oval correct.

## 1. Read the request, choose the format

| Request signals | Format | Registers | Hierarchy | Must include |
|---|---|---|---|---|
| close-up, face, bust, portrait | square panel, 1 figure, head 0.55-0.72 of the panel | none | the face is the subject | halo, headcloth, frame, inscription |
| narrative: judgment, miracle, flight, feast | square or 4:5, 2-3 registers | 2-3 horizontal zones with ground lines | central holy figure 1.0, flanking 0.8, crowd 0.45 | ground line, halo, frame, Ge'ez band |
| procession, entry, road, landscape | 4:3 landscape (1200x900) | one ground line + upper city zone | Christ 1.0, apostles 0.8, crowd 0.45 in two groups | mount, crowd not one plane, city wall above, frame, Ge'ez band |
| manuscript page, evangelist, canon table | 3:4 portrait, page grid | none (page grid) | portrait column vs text columns | parchment, framed portrait, 2 text columns, canon arches or interlace, cross |
| ornament, border, interlace, cross | strip 3:1 or tall 3:4, symmetrical | none | one centre | woven lattice on every arm/band, lobed terminals, birds in openings, central cross, letter band, rule |
| full-length saint, angel, warrior | 3:4, 1 figure | ground line | one figure, head 0.20-0.26 of its height | hands, feet, wings or attributes, halo, frame, inscription |
| orans, Virgin, intercession | square, 1 figure | none | one figure | raised open hands, veil, halo, inscription, mineral palette |
| triptych, Deesis | 3:2 landscape, 3 panels | none | Christ 1.0, flanking 0.8, wing saints 0.7 | three panels, shared frame, 2 saints per wing, round halos |
| palette or inscription emphasis | any | any | any | the named pigments and a real Ge'ez band; no metallic gold |

**Ornament is not a small picture.** A cross, frame or border fills its
declared viewport edge to edge: the object spans at least 0.88 of W and 0.88 of
H, and every arm or band is a woven lattice. §9.1 gives the fill rule and the
copy-paste lattice.

Two rules decide most layouts. **A panel icon is one field with a frame.** **A
manuscript page is a page with margins, a portrait block and text columns.** Do
not turn a manuscript into one framed icon, and do not put a scene inside a
border strip.

## 2. Canvas, units, frame

Work in a normalised rig, then scale once. Let `U = min(W,H)`; positions use the
panel width and height, sizes use `U`, so a portrait panel never stretches a face.

```js
const W = 1024, H = 1024, U = Math.min(W, H);
const P = (x, y) => [x * W, y * H];   // normalised position -> panel px
const S = v => v * U;                  // normalised size -> panel px
```

**Frame (integral, fractions of U).** Outer black rule 0.020U; orpiment band
0.030U; inner black rule 0.004U; then the field. At each corner put a square of
0.070U with a small cross. The frame is continuous on all four sides. For
1200x420 use a narrower band (0.025U); for 900x1200 keep 0.035U.

| Viewport | outer | band | inner | corner |
|---|---|---|---|---|
| 1024x1024 | 20 | 30 | 5 | 72 |
| 900x1200 | 18 | 30 | 5 | 64 |
| 1200x800 | 20 | 30 | 5 | 72 |
| 1200x420 | 16 | 22 | 4 | 52 |

**Field and ground.** One flat colour. An optional small-cross diaper is
allowed; no gradient. A ground line sits at 0.82-0.88H: a
black line 0.004U with an ochre band 0.020U below it. A footstool is a low
rectangle 0.004U black outline, orpiment top, malachite or red side.

## 3. Composition grammar

**Registers.** A narrative panel gets two or three horizontal zones. Put the
heavenly zone at the top (0.08-0.35H), the ground zone at 0.50-0.84H, and a lower
zone (0.84-1.0H) for the dead, the damned or the donors. Each zone gets a ground
line. Never leave a crowd on one undivided plane: that is the register-collapse
failure.

**Hierarchy.** The central holy figure is the largest and frontal. Flanking holy
figures are 0.78-0.85 of the central height and may turn 3/4 toward the centre.
Attendants are 0.60-0.70, the crowd 0.40-0.50. A haloed head is never smaller
than an unhaloed one in the same zone.

**Halo.** For a bust, radius 0.30U around the head centre. For a full figure,
radius 0.62 x head height. Draw a filled orpiment disc for a panel icon, or a
thin ring for a manuscript miniature; in both cases a black outer ring and a
red inner ring, concentric with the head, never an oval blob or a floating disc
offset to one side. A cross nimbus is optional for Christ: two short red bars at
the cardinal points, not a second disc.

**Triptych.** Three panels with a shared integral frame. The central panel is
1.3-1.5x a wing. Hinge lines are black 0.006U. The central Deesis is Christ
enthroned between the Virgin and the Forerunner; each wing has two standing
saints, smaller, turned toward the centre. Do not make one panel with decorative
side strips: draw three separate fields and a frame around each.

**Border and cross grammar.** A border is a rule, a band, a rule. Put a
continuous plait in the band, birds in the openings or spandrels, a small cross
at the centre (or at the top), Ge'ez letters running along the band, and a cross
in each corner block. Keep it symmetrical; a border is not a picture frame with
a scene inside.

**Ornament fill and scale (the strapwork observable).** Measure the object
first, then the viewport. These are hard numbers, not taste:

- The object spans at least 0.88 of W and 0.88 of H. A processional cross
  reaches within one terminal radius of the frame; a frame reaches its own
  outer rule; a border strip runs the full width and at least 0.80 of the
  height.
- Every visible arm or band is woven edge to edge. No plain-colour arm, no
  empty margin inside the frame, no flat field with a few crosses drawn on it.
- The weave has at least 8 bands across a frame band and 10 across a border
  strip; a cross arm keeps 6-8. Below 6 anywhere it reads as a few ribbons, not
  a lattice. Count the cells; raise `nx`/`ny` if the count is short.
- Use a mineral set on a soot (`#1C1A17`) or deep-indigo ground. Orpiment
  `#E0A32E` and ochre `#B57A3E` may lead an ornament; keep vermilion `#B23A2C`,
  indigo `#2E4E7E` and lead white `#F2E8D5` as alternating straps so it reads as
  flat mineral paint, not metallic gold. A one-colour all-gold object is P6; a
  three-colour orpiment lattice with a black contour is not.
- A border strip is an equal two-strand plait (ochre + deep maroon) on
  parchment: mask the second strand at alternate crossings so the over-under
  alternates; birds in the loops; a small flared cross in a dark medallion;
  bold Ge'ez in top and bottom strips; simple rules. Not a basket, not a flat
  checkerboard, not a gold-blue roundel.
- A frame is a multicolour lattice on a soot ground with a continuous Ge'ez
  programme around all four sides and a flat black centre. No gradient. Put the
  programme on the broad lattice band or a dedicated outer strip, never on the
  cramped inner black lip: top and bottom horizontal, side bands vertical and
  reading bottom-to-top in the same direction on both sides, never mirrored.
- A terminal is lobed (three to five rounded lobes) and bossed (a raised
  concentric centre). A plain squared arm-end fails. At a frame corner use a
  0.16-0.20U lobed boss, not a flat disc or a plain square. A rosette is 6-8
  flat petals around a concentric boss, alternating mineral colours with a
  black contour; not four dots on a disc.
- Every bird is a body ellipse, a head circle, a triangular beak, a visible
  eye, a wing, a tail and two legs. Copy `bird()` from §11.2 verbatim. A white
  oval with a blue dot is not a bird.
- The Ge'ez programme is short, real and fixed: horizontal on the object, or
  running along the band. Never mirror letters. One to four short phrases.
- The object is symmetrical about its long axis or its centre. A cross is not a
  scene: no figures outside the central medallion.

**Inscription band.** Put it in the top 0.06-0.10H of the field, or vertically
beside a full figure, or in the frame's top band. Letters 0.035-0.050U high,
black or red on parchment, orpiment on a dark field. Centre it on the figure it
names. One band is enough; two short bands (name above, epithet below) are better
than a paragraph.

## 4. The canonical face

This is the exact rig. It is stated in panel-normalised units (fractions of W
and H, sizes in U). `face_width_height` is width/height.

| Term | Value | Meaning |
|---|---|---|
| face_width_height | **0.769** | width / height (0.40 / 0.52) |
| face box | width **0.40**, height **0.52**, centre **(0.50, 0.44)** | the oval, not the hair |
| eyes | **0.13 x 0.05** at **(0.40,0.40)** and **(0.60,0.40)** | centre-to-centre 0.20 |
| iris | radius **0.026** | a large dark disc |
| pupil | radius **0.012** | black, centred |
| upper lid | **0.012** | thick black stroke |
| lower lid | **0.006** | thin stroke |
| brows | x **0.28-0.47** and **0.53-0.72** | gap **0.06** over the nose |
| nose | bridge **0.011** tapering to a **0.046** base | curved base, two wings |
| mouth | **0.09 x 0.028** at **(0.50, 0.63)** | two lips, dark meeting line |
| halo | radius **0.30** | concentric with the head |
| face contour | an SVG `d=` path | the path below |

On a square panel these are direct fractions. On a rectangle, use the fractions
of W for x and H for y, but scale every size by U, so the face keeps 0.769.

**Local rig.** Draw the face in a 400x520 box with the origin at the face centre,
then place it with `translate(cx,cy) scale(h/520)`. The contour is:

```svg
<path id="face" d="M 0 -258 C 112 -258 196 -196 200 -92 C 204 16 178 132 106 192 C 78 216 40 236 0 238 C -40 236 -78 216 -106 192 C -178 132 -204 16 -200 -92 C -196 -196 -112 -258 0 -258 Z"
      fill="#7B4A2A" stroke="#160F0B" stroke-width="6"/>
```

**Draw order.** (1) hair or veil mass behind; (2) neck behind the face; (3) face
fill and a `clipPath` of the contour; (4) three flat modelling bands; (5) cheek
flush; (6) hairline; (7) brows; (8) eyes; (9) nose; (10) mouth; (11) beard and
moustache; (12) the black contour again on top. The clip is not optional: without
it the jaw shadow leaks onto the neck and the forehead band paints over the hair.

**Eyes.** The local eye path is
`M -66 0 C -49 -24 -26 -31 0 -31 C 26 -31 49 -24 66 0 C 49 11 26 16 0 16 C -26 16 -49 11 -66 0 Z`.
Fill it warm white `#E9DBBC`, stroke `#160F0B` 4. Clip an upright dark iris
ellipse `rx 24, ry 28` at (0,-3), then an upright black pupil `rx 9, ry 13`.
Stroke the upper arc with black 13 and the lower arc with black 5. Both lids cut
the iris into a lens; the white is a sliver at the tapered corners. That is the
difference between an icon eye and a cartoon eye. Never let the eye opening
height exceed 0.40 of its width; never make the pupil a round ball, and never
leave a tall round opening.

**Brows.** Two separate filled strokes, 18 local px wide, arched:
left `M -208 -96 C -178 -128 -128 -136 -90 -126 C -70 -121 -54 -114 -42 -106`;
right mirrored. The inner ends leave a 0.06U bare gap over the nose. Do not join
them, do not make one straight bar.

**Nose.** A short bridge, a rounded tip, two wings, two nostrils, no long pole:
shadow `M -6 -44 C -10 -2 -14 32 -22 54 C -28 66 -22 74 -8 76`; base
`M -22 64 C -12 72 12 72 22 64`; wings from `(-22,64)` out to `(-32,44)` and
mirrored; nostrils at `(-12,68)` and `(12,68)`, 6x3 local px. The bridge is
0.011U wide at the top and the base is 0.046U wide. Keep it inside the eye line.

**Mouth.** Two filled lips meeting on a dark line, 0.09 x 0.028:
upper `M -38 -2 C -27 -13 -14 -17 -7 -12 C -3 -10 3 -10 7 -12 C 14 -17 27 -13 38 -2 C 25 2 13 4 0 4 C -13 4 -25 2 -38 -2 Z`;
lower `M -38 -2 C -26 7 -13 12 0 12 C 13 12 26 7 38 -2 C 25 3 13 5 0 5 C -13 5 -25 3 -38 -2 Z`;
then a black meeting line 4.5 px. Fill upper `#7E2A22`, lower `#93301F`. No
teeth, no pale opening, no smile. Put it at local y +168 for a bearded face; lift
it 10-15 px for a beardless face so the chin is not crowded.

**Hair and headcloth.** The crown and sides are covered. Draw the hair mass
behind the face, then a dark hairline band inside the face clip:
`M -214 -258 L 214 -258 L 200 -206 C 130 -188 60 -182 0 -182 C -60 -182 -130 -188 -200 -206 Z`.
That leaves a broad forehead and a visible hairline. A veil is a large cloth
behind the face, falling over the shoulders, with two or three flat folds and a
red or gold edge stripe. A male saint has hair to the shoulders and an optional
beard; Christ Pantocrator has both. A beardless angel has hair, no beard.

**Skin, three tones.** Base `#7B4A2A`, light `#9E6739`, shadow `#4E2C18`. The
light goes on the forehead as a broad oval and on the cheekbones as two flat
ovals; the shadow goes on the jaw, the temples and under the chin. Add a flat
cheek flush `#A34E2E` at full opacity; never use opacity on skin, it reads as a
gradient. Do not blend: three flat bands, hard
edges, read as painted distemper. The reference corpus is dark mahogany, not
peach; a pale face is the commonest tell.

**Failure → fix.**

| Symptom | Fix |
|---|---|
| long oval face | widen the cheek control points to 200; keep the chin at +238 |
| cartoon eyes | iris r 0.026; eye height <= 0.45 width; heavy upper lid |
| one-lens mouth | two filled lips and a 4.5 px dark meeting line |
| pole-and-bar nose | shorten the bridge, curve the base, add wings and nostrils |
| bald dome | hairline band + hair/veil mass, crown and sides covered |
| gold everywhere | one orpiment halo; robe and frame in vermilion/indigo/ochre |
| mask-like bands | clip every band to the face; keep three tones only |

## 5. Bodies, hands, feet, wings

**Proportions.** A full figure is 4.5-5.5 heads tall (icon style, stocky). Head
height 0.20-0.26 of the figure. Shoulders 1.5-1.7 head widths. Hands reach
mid-thigh; feet are one head long. A bust runs from the crown to the waist; the
face fills 0.55-0.72 of the panel.

**Robe.** Three flat tones: base, shadow on the two outer thirds, highlight down
the centre. A tunic is a long trapezoid; a mantle is a second trapezoid over it,
open at the front. Add 2-4 fold lines that follow the body, an orpiment hem, a
belt and a jewelled collar or breastplate. Do not model with gradients; the
folds are lines, the shading is a second flat shape.

**Garment banding is half of obs.tonal-banding.** A robe or mantle gets three
flat tones, not one. Draw the base trapezoid, then a darker shape along the two
outer thirds and under the belt, then a lighter shape down the centre. Hard
edges, no gradient. Working triples: vermilion `#B23A2C` / `#8E2C22` / `#D2553F`;
indigo `#2E4E7E` / `#223E66` / `#3F6699`; ochre `#B57A3E` / `#8A5A2B` / `#D19A55`;
malachite `#3E6B4F` / `#2C4F3A` / `#578A68`. Add 2-4 black fold lines at 0.003U.
A face-only three-band pass is a partial pass: the judge looks at the robe too.
If the robe is one flat colour, the output loses C8 even when the face is good.

```js
// Three flat tones, hard edges; reuse for every robe and mantle.
function robe(cx, top, wTop, wBot, h, [base, dark, light]) {
  const t = `M ${cx-wTop/2} ${top} L ${cx+wTop/2} ${top} L ${cx+wBot/2} ${top+h} L ${cx-wBot/2} ${top+h} Z`;
  return `<g stroke="#1C1A17" stroke-width="5" stroke-linejoin="round">
    <path d="${t}" fill="${base}"/>
    <path d="M ${cx-wTop/2} ${top} L ${cx-wTop/2+wTop*0.22} ${top} L ${cx-wBot/2+wBot*0.22} ${top+h} L ${cx-wBot/2} ${top+h} Z" fill="${dark}"/>
    <path d="M ${cx+wTop/2} ${top} L ${cx+wTop/2-wTop*0.22} ${top} L ${cx+wBot/2-wBot*0.22} ${top+h} L ${cx+wBot/2} ${top+h} Z" fill="${dark}"/>
    <path d="M ${cx-wTop*0.12} ${top} L ${cx+wTop*0.12} ${top} L ${cx+wBot*0.10} ${top+h} L ${cx-wBot*0.10} ${top+h} Z" fill="${light}"/>
  </g>`;
}
```


**Breastplate.** A gold shield shape on the chest, 3x3 or 3x4 squares, each with
a black outline and a coloured stone (vermilion, malachite, lead white, indigo).

**Hands.** Draw a palm with separate fingers, never a mitten. The open orans hand
is one silhouette with five tapered fingers:
`M -24 88 L -32 22 C -34 8 -38 2 -44 -2 C -52 -8 -60 -18 -56 -28 C -52 -36 -42 -36 -38 -28 L -32 -20 L -28 -20 L -28 -92 C -28 -100 -14 -100 -14 -92 L -14 -20 L -10 -20 L -10 -100 C -10 -108 4 -108 4 -100 L 4 -20 L 8 -20 L 8 -94 C 8 -102 20 -102 20 -94 L 20 -20 L 24 -20 L 24 -76 C 24 -84 34 -84 34 -76 L 34 20 C 34 32 30 38 26 40 L 26 88 Z`
then a thumb path on the left, crease lines at the finger bases and the wrist.
For a blessing hand, keep the index and middle extended; fold the ring and
little as two short outlined curves, not blobs. A gripping hand is a fist with
four finger bands and a thumb. Every hand gets a cuff so it does not float.

**Feet.** A foot is not a block. Front view: an oval with a heel line at the top,
an arch line across the middle, and five toes at the front.
`M -26 -24 C -14 -34 14 -34 26 -24 C 34 -16 36 4 30 18 C 22 32 8 38 0 38 C -8 38 -22 32 -30 18 C -36 4 -34 -16 -26 -24 Z`
plus `M -20 -18 C -12 -24 12 -24 20 -18` (ankle), `M -26 10 C -10 4 10 4 26 10`
(arch), and five toe ellipses; feet stand on the footstool, not floating.

**Wings.** Three ordered rows: primaries (10, longest), secondaries (9), coverts
(7, broadest). Draw the longest first, the shortest on top. Each feather is a
lens with a black outline and a quill line; all rows share an 80-degree fan and
differ in length, not spread. Add a round shoulder joint: orpiment ring, red
centre, black outline. No rows or joint: a green fan.

**Attributes.** Sword: white tapered blade with centre ridge, gold guard, red
grip, gold pommel. Scales: gold beam, two chains, two pans, central pivot. Book:
green or red cover, pale page block, gold cross, two clasps. Staff: ochre shaft,
trefoil top. Donkey: long body, four jointed legs, long ears, saddle cloth; side
view. City: crenellated wall, gate, two towers. Palm: scaled trunk, six to eight
arched fronds.

## 6. The named-pigment palette

Seven pigments. Values are sRGB. "Attested" means the corpus or a period source
names it; "retold" means a later or denominational account. This is a palette,
not a one-meaning-per-colour legend.

| Pigment | Hex | What it carries | Status | Variation | Usage |
|---|---|---|---|---|---|
| lead white | `#F2E8D5` | parchment, linen, the light band, Resurrection | attested (gesso/white) | warm cream to chalk white | 26% |
| ochre | `#B57A3E` | earth, flesh base, ground, wood | attested (earth) | yellow ochre to red ochre | 22% |
| vermilion | `#B23A2C` | blood, martyrdom, humanity, festal cloth | attested (cinnabar/red lead) | orange-red to deep brick | 16% |
| carbon black | `#1C1A17` | contour, text, death, Lent | attested (soot/charcoal) | warm black to blue-black | 10% |
| indigo | `#2E4E7E` | heaven, divinity, the Virgin's veil, sky | attested (indigo/azurite) | grey-blue to deep navy | 12% |
| orpiment | `#E0A32E` | light, glory, the halo, gold substitute | attested (orpiment) | lemon to deep ochre-yellow | 9% |
| malachite | `#3E6B4F` | growth, regeneration, desert, secondary robe | attested (green earth/malachite) | sage to deep green | 5% |

**Core vs accent.** Core: lead white, ochre, vermilion, carbon black (ground,
flesh, cloth, contour). Accent: indigo, orpiment, malachite (veil, halo, second
robe). Accent colours together stay under 30% of the painted area.

**The five-colour catechesis.** A denominational account lists five colours with
a mystery (white, red, yellow, blue/black, green). Treat it as attested
denominational meaning, not as technical pigment analysis; the technical sources
show period and regional variation. Never ship a one-to-one chart such as
blue=heaven, red=blood, green=hope as doctrine. Say instead: these are the usual
carriers, and the palette varies.

**Assignment.** Flesh base ochre; light lead white + ochre; shadow umber/black;
robe vermilion or indigo; mantle the opposite; halo orpiment (flat, opaque);
frame black + orpiment + vermilion; ground ochre/malachite; text black + red.
Gold is orpiment, never a metallic gradient. One halo's worth of yellow per
figure is enough; do not edge every robe and frame in it.

## 7. Line and fill discipline

- Contour: 0.006U on a face, 0.004U on a body, 0.003U on detail; round joins;
  continuous. A gap in the contour is a failure.
- Lay-in: flat fill, then one shadow shape, then one highlight shape. Three
  tones. No blur, no airbrush, no cast shadow, no screen gradient.
- Opacity is allowed for veil folds only (0.25-0.45); skin stays opaque.
- Gold: flat orpiment; a single black inner line; no highlight streak.
- Text: black or red; no outline on letters; no faux squiggles.
- A pattern (diaper, checks, dots) is a flat second colour, not a texture image.

## 8. Inscription bands and Ge'ez

Use real Ethiopic script. The font stack is
`font-family="Noto Serif Ethiopic, Noto Sans Ethiopic, serif"`. On the test
machine this resolves to a real Ethiopic face; if it ever renders as boxes, fall
back to a short band of drawn glyph strokes rather than Latin letters.

Common strings (copy exactly):

| Purpose | Ge'ez |
|---|---|
| Christ Pantocrator | ክርስቶስ ፓንቶክራቶር |
| Jesus Christ | ኢየሱስ ክርስቶስ |
| Michael | ሚካኤል |
| Gabriel | ገብርኤል |
| Mary | ማርያም |
| John | ዮሐንስ |
| the Holy Cross | መስቀል ቅዱስ |
| Son of God | ወልደ አምላክ |
| Holy, holy, holy | ቅዱስ ቅዱስ ቅዱስ |
| In the name of the Father | በስመ አብ |

Ge'ez numerals: ፩ ፪ ፫ ፬ ፭ ፮ ፯ ፰ ፱ ፲. Use them in canon-table lunettes, not
Arabic numerals. A canon table's bays each get a numeral at the top and two short
lines of names beneath; two columns of text below the table carry the longer
passage.

**Ornament programme.** On a cross: one phrase on the upper arm
(`መስቀል ቅዱስ`), one on the lower (`ወልደ አምላክ`), and the two flanking names in the
medallion (`ማርያም`, `ዮሐንስ`). On a frame: a continuous phrase around all four
sides (`በስመ አብ ወወልድ` top, `ወመንፈስ ቅዱስ አሜን` bottom, `ሰብሐት ለእግዚአብሔር`
sides), not one isolated name per side. On a border strip: one line of real text
along the band (`በስመ አብ ወወልድ ወመንፈስ ቅዱስ`). Set the letters on a flat strip
that runs with the band; never a cartouche that cuts across the plait. Border
letters are 0.060-0.080U high, bold, horizontal, not mirrored.

**Band conventions.** Top band: centred name, 0.04U letters, 0.02U margin.
Side band: vertical name beside a full figure, letters rotated 90 degrees only if
the band is vertical. Halo: a short name inside the ring is acceptable if it does
not touch the head. Page: red rubric lines at the top of each column, black text
below, 0.020-0.026U letters, line height 1.5x.

## 9. Library playbook

**Raw SVG first.** It is inspectable, exact, portable and renders in the first
frame. Every example here is raw SVG plus a small inline script. Canvas is for
generative or high-count work; it has no SVG export and its output is a bitmap.
For a one-file deliverable that a reader can open and edit, raw SVG wins.

| Library | Licence | Use it for | Trade-off |
|---|---|---|---|
| Paper.js | MIT | vector geometry, boolean paths, SVG import/export | capable but slow maintenance; Node canvas shim |
| Rough.js | MIT | sketchy, hand-drawn lines | wrong for this canon: adds wobble |
| Konva | MIT | interactive canvas scene graph, hit testing | no SVG export; wrong for a one-file SVG deliverable |
| Two.js | MIT | renderer-agnostic 2D, small API, SVG/Canvas/WebGL | smaller ecosystem |
| anime.js v4 | MIT | SVG line drawing, morphing, staggered ornament | enhance, never required for the static frame |

**9.1 Woven strapwork and the plait (copy this).** A plain weave: vertical
warp, horizontal weft, then an over-patch on half the cells; without it the
lattice is a flat grid. Rotate it 45 degrees on a soot ground with the mineral
set above; an all-gold field is P6. A border strip uses the two-strand plait
below, not a basket.

```js
let cid = 0;
function weave(x0, y0, w, h, nx, ny, tones, gap) {
  const cw = w / nx, ch = h / ny, c = Math.min(cw, ch);
  const t = c * 0.68, lw = Math.max(3, c * 0.10), half = (t + 2 * lw) / 2;
  let out = `<rect x="${x0}" y="${y0}" width="${w}" height="${h}" fill="${gap}"/>`;
  for (let i = 0; i < nx; i++) {
    const x = x0 + (i + 0.5) * cw;
    out += `<rect x="${x - t/2}" y="${y0}" width="${t}" height="${h}" fill="${tones[i % tones.length]}" stroke="#1C1A17" stroke-width="${lw}"/>`;
  }
  for (let j = 0; j < ny; j++) {
    const y = y0 + (j + 0.5) * ch;
    out += `<rect x="${x0}" y="${y - t/2}" width="${w}" height="${t}" fill="${tones[(j + 1) % tones.length]}" stroke="#1C1A17" stroke-width="${lw}"/>`;
  }
  for (let i = 0; i < nx; i++) for (let j = 0; j < ny; j++) {
    if ((i + j) % 2 === 0) continue;
    const x = x0 + (i + 0.5) * cw, y = y0 + (j + 0.5) * ch, id = 'wv' + (cid++);
    out += `<clipPath id="${id}"><rect x="${x - half}" y="${y - half}" width="${half * 2}" height="${half * 2}"/></clipPath>`;
    out += `<g clip-path="url(#${id})"><rect x="${x - t/2}" y="${y0}" width="${t}" height="${h}" fill="${tones[i % tones.length]}" stroke="#1C1A17" stroke-width="${lw}"/></g>`;
  }
  return out;
}
```

Use it three ways:

```js
const OCHRE='#B57A3E', LIGHT='#D19A55', VERM='#B23A2C', MAROON='#7A2A22', INDIGO='#2E4E7E', OP2='#E0A32E', WHITE='#F2E8D5';

// cross: rotate 45 degrees, clip to the plus path, soot ground
R.push(`<clipPath id="crossClip"><path d="${cross}"/></clipPath>`);
R.push(`<g clip-path="url(#crossClip)"><g transform="rotate(-45 450 600)">${weave(450-820,600-820,1640,1640,32,32,[OCHRE,VERM,INDIGO,LIGHT,OCHRE],'#1C1A17')}</g></g>`);
R.push(`<path d="${cross}" fill="none" stroke="#1C1A17" stroke-width="10"/>`);

// frame: even-odd ring, multicolour lattice, flat black centre (no gradient)
const ring = 'M 44 44 H 980 V 980 H 44 Z M 260 260 H 764 V 764 H 260 Z';
R.push(`<clipPath id="ringClip"><path d="${ring}" fill-rule="evenodd"/></clipPath>`);
R.push(`<g clip-path="url(#ringClip)"><g transform="rotate(-45 512 512)">${weave(512-850,512-850,1700,1700,64,64,[OP2,VERM,WHITE,OCHRE,OP2],'#1C1A17')}</g></g>`);
R.push(`<rect x="260" y="260" width="504" height="504" fill="#1C1A17"/>`);

// border: a continuous two-strand plait, not a basket
function sine(x0, x1, ymid, A, lambda, phase) {
  let x = x0, d = `M ${x} ${ymid + A * Math.sin(phase)}`, k = 0, dir = Math.cos(phase) >= 0 ? 1 : -1;
  while (x < x1 - 0.5) {
    const h = lambda / 2, up = ((k % 2 === 0) ? 1 : -1) * dir, nx = Math.min(x + h, x1);
    d += ` C ${x + h/3} ${ymid + up*A*1.3}, ${x + 2*h/3} ${ymid + up*A*1.3}, ${nx} ${ymid}`;
    x = nx; k++;
  }
  return d;
}
function strand(d, fill, edge, bw, fw) {
  return `<path d="${d}" fill="none" stroke="#1C1A17" stroke-width="${bw}" stroke-linecap="round"/><path d="${d}" fill="none" stroke="${fill}" stroke-width="${fw}" stroke-linecap="round"/><path d="${d}" fill="none" stroke="${edge}" stroke-width="4" stroke-linecap="round"/>`;
}
const dA = sine(32, 1168, 224, 100, 180, 0), dB = sine(32, 1168, 224, 100, 180, Math.PI);
let mask = `<mask id="bMask" maskUnits="userSpaceOnUse"><rect width="1200" height="420" fill="white"/>`;
for (let k = 0; k <= 13; k++) if (k % 2 === 0) mask += `<circle cx="${32 + k*90}" cy="224" r="32" fill="black"/>`;
mask += `</mask>`;
R.push(strand(dA, OCHRE, LIGHT, 64, 48));
R.push(mask);
R.push(`<g mask="url(#bMask)">${strand(dB, MAROON, OP2, 64, 48)}</g>`);
```

**Choosing nx, ny.** Let `c = narrowest span / 9`; then
`nx = Math.round(w / c)` and `ny = Math.round(h / c)`. The narrowest span is
the arm width for a cross, the band width for a frame, the strip height for a
border. Target 6-8 cells across a cross arm, 8-10 across a frame band, 10-12
across a border strip. Do not pick the cell from the viewport. The 64x64 ring
above is sized for a 1024 frame; do not shrink back to 30x30, which gives a
coarse basket.

**The over-patch.** The patch clip is exactly the strap intersection, so there
are no end caps; its black side lines continue the warp. A checkerboard of cut
squares means the clip is too large; no over-under means the third loop is
missing.

**anime.js v4 pattern.** Pin 4.5.0. The module is
`https://cdn.jsdelivr.net/npm/animejs@4.5.0/+esm` (MIT). Import
`animate, createTimeline, createScope, svg, utils, stagger`. A real ornament
animation draws the cross contour, staggers the feather strokes, and settles the
halo; it is not a generic fade/slide over a static picture.

```html
<script type="module">
  // static fallback: the SVG above is already complete. This only enhances it.
  try {
    const { animate, createTimeline, createScope, svg, utils, stagger } =
      await import('https://cdn.jsdelivr.net/npm/animejs@4.5.0/+esm');
    const scope = createScope({ root: document.querySelector('svg') }).add(() => {
      const outline = svg.createDrawable('.cross-outline');
      const halo = svg.createDrawable('.halo-ring');
      utils.set([outline, halo], { draw: '0 0' });
      animate(outline, { draw: '0 1', duration: 900, ease: 'inOutSine' });
      createTimeline({ defaults: { ease: 'inOutSine' } })
        .add(halo, { draw: '0 1', duration: 700 }, 300)
        .add('.feather', { opacity: [0, 1], duration: 500, delay: stagger(40) }, 200);
      // A real shape change, not a UI fade: morph one arm into the other.
      const armA = document.querySelector('.arm-a');
      const armB = document.querySelector('.arm-b');
      if (armA && armB) animate(armA, { points: svg.morphTo(armB), duration: 700 });
    });
    // scope.revert() on teardown
  } catch (e) {
    // No network: leave the complete static SVG alone.
  }
</script>
```

If the deliverable must not animate, omit the script entirely. If it may, keep
the static SVG complete and let the module fail silently. The check renders with
the network off and still requires a nonblank frame.

## 10. Prompt-to-scene planning procedure

1. **Parse the subject.** Write one line: who, doing what, where, which holy
   figure is central, what names the scene.
2. **Choose the format** from §1. Write W, H and U.
3. **List entities** in a table: entity, role, height (in heads), position
   (register, x), colour, attribute. Include the frame and the inscription.
4. **Block the panel.** Frame, field, ground line(s), register bands. No detail
   yet.
5. **Place the hierarchy.** Central figure first, then flanking, then attendants,
   then crowd. Keep the central figure's head above every other head.
6. **Block each figure** with a head oval, a robe trapezoid, sleeve trapezoids,
   hands, feet. Use the face rig for every head. Do not draw a face on a robe
   shape.
7. **Add attributes and ornament.** Halos, wings, book, sword, scales; then the
   frame pattern and the Ge'ez band.
8. **Colour and audit.** Use §6: base, shadow, highlight; black contour last.
   Before rendering, count flat tones on every garment (base, dark outer thirds,
   light centre) and every face (base, light forehead/cheeks, dark jaw). All
   bands are opaque and hard-edged; never opacity on skin. A one-tone robe fails
   C8 even if the face is good. On water, draw three flat horizontal bands with
   hard edges, not loose wave squiggles or a gradient.
9. **Render and self-check** (§12). Fix the first failure, re-render, repeat.

**Scene recipes.** Layouts, not code; the examples show code.

- **Bust:** face centre (0.50, 0.44), head 0.55-0.72 of the panel; halo behind;
  shoulders from 0.70H; book or blessing hand at the lower corners; inscription
  above the halo.
- **Last Judgment:** Christ in a mandorla at (0.50,0.22), largest; angels at
  0.18 and 0.82; ground line 0.58; saved right, damned left; two or three
  registers; top Ge'ez band.
- **Flight into Egypt:** Mary on the donkey at (0.42,0.60), largest; child
  frontal in her arms; Joseph ahead at (0.18,0.62); angel at (0.12,0.30); walled
  city and palm above; one ground line.
- **Evangelist page:** framed portrait left (0.08-0.42W), saint seated with a
  book; two text columns right; canon arches or interlace in the margin; cross
  at top; parchment.
- **Orans:** one frontal figure, hands raised to shoulder height, palms out,
  fingers separated; veil over crown and sides; round halo; Ge'ez band.
- **Triptych:** three fields; central Deesis; two saints per wing; shared frame
  with hinge lines; Christ largest.
- **Full-length angel:** head 0.22 of the figure; wings in three rows; sword or
  staff right, scales or book left; bare feet on a footstool; three-band robe
  and breastplate.
- **Border strip:** a rule, a continuous plait, birds in the openings, a central
  cross, a Ge'ez letter band, a rule. Symmetrical; no scene.
- **Nativity:** upper zone 0.06-0.30H with the star at (0.50,0.14) and two
  angels at (0.12,0.22) and (0.88,0.22), wings spread; cave arch behind at
  (0.50,0.40), walled town at (0.80,0.30); ox and ass at (0.66,0.48) and
  (0.75,0.48); ground line at 0.72H; Mary reclining at (0.40,0.64), the largest
  figure; the swaddled child frontal at (0.55,0.63); Joseph at (0.24,0.60),
  shepherds at (0.09,0.70), magi at (0.87,0.68); Ge'ez band at 0.05H. Every
  garment gets three bands; the cave is a flat arch, not a gradient.
- **Baptism:** Christ at (0.50,0.56), the largest, standing in the Jordan; John
  at (0.73,0.55) with his hand on Christ's head; two angels at (0.16,0.52) and
  (0.28,0.50), wings spread; the dove in a ray at (0.50,0.16); water as three
  flat horizontal bands 0.68-0.90H; walled bank at 0.36-0.52H; a small building
  at (0.86,0.34); ground line at 0.70H. Christ's halo is the largest.
- **Entry (1200x900):** Christ on the donkey at (0.50,0.54), largest, right hand
  raised clear of the robe; draw his whole body: two legs below the saddle, left
  hand on the reins. The donkey shows four legs, long ears, an eye and a saddle
  cloth; do not crop it or hide it under one red blob. Four apostles behind at
  (0.16,0.52), (0.24,0.50), (0.32,0.54) and (0.10,0.56), with faces and hands.
  City gate and walls in the upper zone 0.10-0.32H at (0.64,0.22) and
  (0.80,0.20). The crowd is two groups of at least six, at (0.70,0.64) and
  (0.84,0.68), in two ground rows, never one plane; palms and cloaks on the
  ground 0.62-0.78H; ground lines at 0.60H and 0.80H.
- **Raising of Lazarus:** Christ at (0.25,0.50), largest, right arm raised;
  Mary and Martha kneeling at (0.35,0.65) and (0.42,0.67); Lazarus frontal in
  the tomb doorway at (0.74,0.52), wrapped in pale bands; the doorway is a dark
  rectangle at (0.74,0.40) with a lintel; the crowd behind at (0.50,0.40); the
  walled town in the upper zone 0.08-0.30H; ground line at 0.70H; Ge'ez band at
  the top. Christ's head stays above every other head.

**Inscription restraint.** One top band names the scene. Do not add a second
vertical title, a seal, a stamp or a coin unless the request names one; a
rotated duplicate title and a stray seal read as clutter, not ornament.

**Canon table.** Spandrels and columns use `weave()` or the two-strand plait,
never a flat checkerboard; use 10+ cells across a spandrel and keep the
over-patches visible. Birds sit in the arch openings, not on the spandrel weave.

## 11. Three worked examples

Each block is a complete HTML document. Render it at its declared viewport with
Chromium; it is nonblank and self-contained. Copy the helper functions and change
the subject, not the proportions.

### 11.1 Icon panel: Christ Pantocrator, bust, 1024x1024

```html example:icon
<!doctype html>
<html><head><meta charset="utf-8"><style>html,body{margin:0;background:#111}svg{display:block}</style></head><body>
<svg xmlns="http://www.w3.org/2000/svg" width="1024" height="1024" viewBox="0 0 1024 1024">
<rect width="1024" height="1024" fill="#8E2F26"/>
<g id="root"></g>
</svg>
<script>
// face(g, cx, cy, h, opt) -> SVG string. h = face height px. canonical local box 400x520.
// face(g, cx, cy, h, opt) -> SVG string. h = face height px. canonical local box 400x520.
function face(cx, cy, h, o = {}) {
  const s = h / 520, w = 400;
  const veil = o.veil || null;      // {cloth:'#2E4E7E', edge:'#B23A2C'}
  const hair = o.hair !== false;
  const beard = o.beard || null;
  const skin = o.skin || ['#7B4A2A','#9E6739','#4E2C18'];
  const id = o.id || 'f' + Math.random().toString(36).slice(2, 7);
  const t = `translate(${cx} ${cy}) scale(${s})`;
  let out = `<g transform="${t}">`;
  // veil / hair mass behind
  if (veil) {
    out += `<path d="M 0 -310 C 190 -310 320 -196 336 16 C 348 160 318 300 274 390 L -274 390 C -318 300 -348 160 -336 16 C -320 -196 -190 -310 0 -310 Z" fill="${veil.cloth}" stroke="#1C1A17" stroke-width="6"/>`;
    // folds
    out += `<path d="M -150 -260 C -230 -110 -240 140 -204 340" fill="none" stroke="#1C1A17" stroke-width="6" opacity=".45"/>`;
    out += `<path d="M 150 -260 C 230 -110 240 140 204 340" fill="none" stroke="#1C1A17" stroke-width="6" opacity=".45"/>`;
    out += `<path d="M -272 40 C -262 180 -232 300 -200 380" fill="none" stroke="#1C1A17" stroke-width="6" opacity=".45"/>`;
    out += `<path d="M 272 40 C 262 180 232 300 200 380" fill="none" stroke="#1C1A17" stroke-width="6" opacity=".45"/>`;
    // border stripes
    out += `<path d="M -336 16 C -332 110 -314 210 -288 300 L -262 292 C -286 208 -302 112 -306 20 Z" fill="${veil.edge || '#B23A2C'}"/>`;
    out += `<path d="M 336 16 C 332 110 314 210 288 300 L 262 292 C 286 208 302 112 306 20 Z" fill="${veil.edge || '#B23A2C'}"/>`;
  } else if (hair) {
    out += `<g transform="scale(0.92 1)">`;
    out += `<path d="M 0 -300 C 168 -300 286 -198 300 -10 C 308 100 290 210 262 290 L 212 290 C 232 204 240 104 234 4 C 226 -116 160 -192 0 -192 C -160 -192 -226 -116 -234 4 C -240 104 -232 204 -212 290 L -262 290 C -290 210 -308 100 -300 -10 C -286 -198 -168 -300 0 -300 Z" fill="#241812" stroke="#1C1A17" stroke-width="5"/>`;
    out += `<path d="M -238 -100 C -254 40 -246 180 -216 280" fill="none" stroke="#0F0B08" stroke-width="4" opacity=".8"/>`;
    out += `<path d="M -214 -50 C -228 80 -222 200 -196 270" fill="none" stroke="#0F0B08" stroke-width="4" opacity=".8"/>`;
    out += `<path d="M 238 -100 C 254 40 246 180 216 280" fill="none" stroke="#0F0B08" stroke-width="4" opacity=".8"/>`;
    out += `<path d="M 214 -50 C 228 80 222 200 196 270" fill="none" stroke="#0F0B08" stroke-width="4" opacity=".8"/>`;
    out += `<path d="M -190 -190 C -220 -60 -214 100 -186 240" fill="none" stroke="#3A2416" stroke-width="8" opacity=".9"/>`;
    out += `<path d="M -120 -230 C -160 -110 -166 60 -150 180" fill="none" stroke="#3A2416" stroke-width="7" opacity=".8"/>`;
    out += `<path d="M 190 -190 C 220 -60 214 100 186 240" fill="none" stroke="#3A2416" stroke-width="8" opacity=".9"/>`;
    out += `<path d="M 120 -230 C 160 -110 166 60 150 180" fill="none" stroke="#3A2416" stroke-width="7" opacity=".8"/>`;
    out += `</g>`;
  }
  // neck
  out += `<path d="M -58 205 C -60 288 -54 300 -46 330 L 46 330 C 54 300 60 288 58 205 Z" fill="${skin[2]}" stroke="#1C1A17" stroke-width="5"/>`;
  out += `<path d="M -58 238 C -28 270 28 270 58 238 L 58 205 L -58 205 Z" fill="#3A2112"/>`;
  // face
  const contour = "M 0 -258 C 112 -258 196 -196 200 -92 C 204 16 178 132 106 192 C 78 216 40 236 0 238 C -40 236 -78 216 -106 192 C -178 132 -204 16 -200 -92 C -196 -196 -112 -258 0 -258 Z";
  out += `<clipPath id="${id}c"><path d="${contour}"/></clipPath>`;
  out += `<path d="${contour}" fill="${skin[0]}"/>`;
  out += `<g clip-path="url(#${id}c)">`;
  // modelling bands (flat)
  out += `<ellipse cx="0" cy="-132" rx="146" ry="66" fill="${skin[1]}"/>`;
  out += `<ellipse cx="-118" cy="42" rx="58" ry="34" fill="${skin[1]}"/>`;
  out += `<ellipse cx="118" cy="42" rx="58" ry="34" fill="${skin[1]}"/>`;
  out += `<path d="M -166 142 C -136 218 -66 262 0 272 C 66 262 136 218 166 142 C 126 196 64 228 0 232 C -64 228 -126 196 -166 142 Z" fill="${skin[2]}"/>`;
  out += `<path d="M -202 -30 C -208 40 -198 96 -180 148 C -190 70 -190 10 -186 -26 Z" fill="${skin[2]}"/>`;
  out += `<path d="M 202 -30 C 208 40 198 96 180 148 C 190 70 190 10 186 -26 Z" fill="${skin[2]}"/>`;
  // cheek flush (opaque; no opacity on skin)
  out += `<ellipse cx="-126" cy="66" rx="44" ry="26" fill="#A34E2E"/>`;
  out += `<ellipse cx="126" cy="66" rx="44" ry="26" fill="#A34E2E"/>`;
  // hairline
  out += `<path d="M -214 -258 L 214 -258 L 200 -208 C 130 -190 60 -184 0 -184 C -60 -184 -130 -190 -200 -208 Z" fill="#241812"/>`;
  // brows
  out += `<path d="M -208 -96 C -178 -128 -128 -136 -90 -126 C -70 -121 -54 -114 -42 -106" fill="none" stroke="#160F0B" stroke-width="19" stroke-linecap="round"/>`;
  out += `<path d="M 208 -96 C 178 -128 128 -136 90 -126 C 70 -121 54 -114 42 -106" fill="none" stroke="#160F0B" stroke-width="19" stroke-linecap="round"/>`;
  // eyes
  const eye = (ex, eid) => {
    const p = "M -66 0 C -49 -24 -26 -31 0 -31 C 26 -31 49 -24 66 0 C 49 11 26 16 0 16 C -26 16 -49 11 -66 0 Z";
    return `<g transform="translate(${ex},-38)">
      <clipPath id="${eid}"><path d="${p}"/></clipPath>
      <path d="${p}" fill="#E9DBBC" stroke="#160F0B" stroke-width="4"/>
      <g clip-path="url(#${eid})">
        <ellipse cx="0" cy="-3" rx="24" ry="28" fill="#2A160C" stroke="#160F0B" stroke-width="2"/>
        <ellipse cx="0" cy="-3" rx="9" ry="13" fill="#0E0906"/>
      </g>
      <path d="M -66 0 C -49 -24 -26 -31 0 -31 C 26 -31 49 -24 66 0" fill="none" stroke="#160F0B" stroke-width="13" stroke-linecap="round"/>
      <path d="M -66 0 C -49 11 -26 16 0 16 C 26 16 49 11 66 0" fill="none" stroke="#160F0B" stroke-width="5" stroke-linecap="round"/>
    </g>`;
  };
  out += eye(-102, id + 'l');
  out += eye(102, id + 'r');
  // nose: small, curved base, short bridge
  out += `<path d="M -6 -44 C -10 -2 -14 32 -22 54 C -28 66 -22 74 -8 76 L -8 68 C -12 64 -12 60 -8 56 C -2 32 1 4 5 -42 Z" fill="${skin[2]}" opacity=".7"/>`;
  out += `<path d="M -22 64 C -12 72 12 72 22 64" fill="none" stroke="#160F0B" stroke-width="5" stroke-linecap="round"/>`;
  out += `<path d="M -22 64 C -31 60 -34 52 -32 44" fill="none" stroke="#160F0B" stroke-width="5" stroke-linecap="round"/>`;
  out += `<path d="M 22 64 C 31 60 34 52 32 44" fill="none" stroke="#160F0B" stroke-width="5" stroke-linecap="round"/>`;
  out += `<ellipse cx="-12" cy="68" rx="6.5" ry="3" fill="#2A160C" transform="rotate(-14 -12 68)"/>`;
  out += `<ellipse cx="12" cy="68" rx="6.5" ry="3" fill="#2A160C" transform="rotate(14 12 68)"/>`;
  out += `<path d="M -12 68 C -5 72 5 72 12 68" fill="none" stroke="#160F0B" stroke-width="3"/>`;
  // beard
  if (beard) {
    out += `<path d="M -180 30 C -176 146 -128 244 -60 286 C -40 298 -20 302 0 302 C 20 302 40 298 60 286 C 128 244 176 146 180 30 C 150 94 110 134 80 150 C 50 166 20 172 0 172 C -20 172 -50 166 -80 150 C -110 134 -150 94 -180 30 Z" fill="#241812" stroke="#160F0B" stroke-width="5"/>`;
    out += `<path d="M -118 74 C -110 158 -76 232 -26 276" fill="none" stroke="#0F0B08" stroke-width="4" opacity=".8"/>`;
    out += `<path d="M -72 98 C -64 174 -36 232 -2 270" fill="none" stroke="#0F0B08" stroke-width="4" opacity=".8"/>`;
    out += `<path d="M 118 74 C 110 158 76 232 26 276" fill="none" stroke="#0F0B08" stroke-width="4" opacity=".8"/>`;
    out += `<path d="M 72 98 C 64 174 36 232 2 270" fill="none" stroke="#0F0B08" stroke-width="4" opacity=".8"/>`;
    out += `<path d="M -60 110 C -40 200 -18 240 0 260" fill="none" stroke="#3A2416" stroke-width="8" opacity=".9"/>`;
    out += `<path d="M 60 110 C 40 200 18 240 0 260" fill="none" stroke="#3A2416" stroke-width="8" opacity=".9"/>`;
    out += `<path d="M -52 126 C -34 114 -14 116 0 124 C 14 116 34 114 52 126" fill="none" stroke="#3A2416" stroke-width="7" stroke-linecap="round"/>`;
    out += `<path d="M -52 132 C -34 124 -14 124 0 130 C 14 124 34 124 52 132" fill="none" stroke="#160F0B" stroke-width="6" stroke-linecap="round"/>`;
  }
  // mouth
  out += `<g transform="translate(0,168)">
    <path d="M -38 -1 C -27 -11 -13 -15 -6 -10 C -2 -7 2 -7 6 -9 C 13 -15 27 -11 38 -1 C 25 3 12 5 0 5 C -12 5 -25 3 -38 -1 Z" fill="#7E2A22" stroke="#160F0B" stroke-width="3"/>
    <path d="M -38 -1 C -25 7 -12 11 0 11 C 12 11 25 7 38 -1 C 25 3 12 5 0 5 C -12 5 -25 3 -38 -1 Z" fill="#93301F" stroke="#160F0B" stroke-width="3"/>
    <path d="M -33 0 C -22 3 -11 5 0 5 C 11 5 22 3 33 0" fill="none" stroke="#160F0B" stroke-width="4.5"/>
  </g>`;
  out += `</g>`;
  out += `<path d="${contour}" fill="none" stroke="#160F0B" stroke-width="6"/>`;
  out += `</g>`;
  return out;
}

const R = [];
R.push(`<circle cx="512" cy="455" r="340" fill="#E0A32E" stroke="#1C1A17" stroke-width="7"/>`);
R.push(`<circle cx="512" cy="455" r="318" fill="none" stroke="#B23A2C" stroke-width="5"/>`);
R.push(`<path d="M 190 1014 L 190 892 C 202 810 292 766 400 752 L 624 752 C 732 766 822 810 834 892 L 834 1014 Z" fill="#2E4E7E" stroke="#1C1A17" stroke-width="7"/>`);
R.push(`<path d="M 190 1014 L 190 892 C 202 810 292 766 400 752 L 436 752 C 344 800 300 876 296 1014 Z" fill="#223E66"/>`);
R.push(`<path d="M 834 1014 L 834 892 C 822 810 732 766 624 752 L 588 752 C 680 800 724 876 728 1014 Z" fill="#223E66"/>`);
R.push(`<path d="M 400 752 L 624 752 L 604 1014 L 420 1014 Z" fill="#B23A2C"/>`);
R.push(`<path d="M 400 752 L 456 752 L 446 1014 L 420 1014 Z" fill="#8E2C22"/>`);
R.push(`<path d="M 500 758 L 524 758 L 520 1014 L 508 1014 Z" fill="#E0A32E" stroke="#1C1A17" stroke-width="4"/>`);
R.push(`<path d="M 300 800 C 330 870 342 940 344 1014" fill="none" stroke="#1C1A17" stroke-width="5" opacity=".55"/>`);
R.push(`<path d="M 250 860 C 272 920 282 970 284 1014" fill="none" stroke="#1C1A17" stroke-width="5" opacity=".55"/>`);
R.push(`<path d="M 724 800 C 694 870 682 940 680 1014" fill="none" stroke="#1C1A17" stroke-width="5" opacity=".55"/>`);
R.push(`<path d="M 774 860 C 752 920 742 970 740 1014" fill="none" stroke="#1C1A17" stroke-width="5" opacity=".55"/>`);
R.push(face(512, 455, 560, {id:'p', beard:true}));
R.push(`<path d="M 404 752 C 436 796 588 796 620 752 L 632 772 C 596 824 428 824 392 772 Z" fill="#E0A32E" stroke="#1C1A17" stroke-width="5"/>`);
for (let i=0;i<5;i++) {
  const x = 440 + i*32;
  R.push(`<rect x="${x}" y="${762 - Math.abs(i-2)*4}" width="20" height="20" fill="${['#B23A2C','#3E6B4F','#F2E8D5','#3E6B4F','#B23A2C'][i]}" stroke="#1C1A17" stroke-width="4"/>`);
}
R.push(`<g transform="translate(312 846)"><path d="M -36 40 L 34 40 L 40 78 L -40 78 Z" fill="#223E66" stroke="#1C1A17" stroke-width="6"/><path d="M -36 44 L 34 44" stroke="#E0A32E" stroke-width="7"/></g>`);
R.push(`<g transform="translate(312 846) scale(0.95)" stroke="#1C1A17" stroke-width="4.5" stroke-linejoin="round" stroke-linecap="round">
  <path d="M -24 88 L -32 22 C -34 8 -38 2 -44 -2 C -52 -8 -60 -18 -56 -28 C -52 -36 -42 -36 -38 -28 L -32 -20 L -28 -20 L -28 -98 C -28 -106 -14 -106 -14 -98 L -14 -20 L -10 -20 L -10 -108 C -10 -116 4 -116 4 -108 L 4 -20 L 16 -20 C 26 -18 32 -8 30 2 L 28 22 C 26 34 20 40 14 40 L 24 40 L 24 88 Z" fill="#7A4A2B"/>
  <path d="M 12 -20 C 24 -18 30 -8 28 2 C 26 10 20 14 14 10" fill="none" stroke="#1C1A17" stroke-width="4"/>
  <path d="M 8 4 C 20 6 26 14 24 24 C 22 32 16 36 10 32" fill="none" stroke="#1C1A17" stroke-width="4"/>
  <path d="M -28 -16 C -24 -10 -18 -8 -14 -12" fill="none" stroke="#4F2C18" stroke-width="2.5"/>
  <path d="M -10 -16 C -6 -10 0 -8 4 -12" fill="none" stroke="#4F2C18" stroke-width="2.5"/>
  <path d="M -30 28 C -14 34 10 34 26 26" fill="none" stroke="#4F2C18" stroke-width="2.5"/>
  <path d="M -28 56 C -12 62 10 62 24 54" fill="none" stroke="#4F2C18" stroke-width="2.5"/>
</g>`);
R.push(`<g transform="translate(742 848) rotate(7)">
  <rect x="-78" y="-100" width="156" height="200" rx="4" fill="#3E6B4F" stroke="#1C1A17" stroke-width="7"/>
  <rect x="-66" y="-88" width="132" height="176" fill="none" stroke="#E0A32E" stroke-width="5"/>
  <rect x="-54" y="-76" width="108" height="152" fill="#2E4E7E" stroke="#1C1A17" stroke-width="4"/>
  <path d="M 0 -52 L 0 42 M -24 -18 L 24 -18" stroke="#E0A32E" stroke-width="14"/>
  <path d="M 0 -52 L 0 42 M -24 -18 L 24 -18" stroke="#1C1A17" stroke-width="4"/>
  <circle cx="0" cy="-18" r="8" fill="#B23A2C" stroke="#1C1A17" stroke-width="3"/>
  <rect x="-66" y="-88" width="16" height="176" fill="#F2E8D5" stroke="#1C1A17" stroke-width="4"/>
  <path d="M -60 -68 L -60 58 M -53 -68 L -53 58" stroke="#1C1A17" stroke-width="3"/>
  <path d="M 66 -68 L 66 58" stroke="#E0A32E" stroke-width="6"/>
</g>`);
R.push(`<g transform="translate(742 920) rotate(7)" stroke="#1C1A17" stroke-width="4.5" stroke-linejoin="round">
  <path d="M -58 6 L -58 -34 C -58 -46 -40 -46 -40 -34 L -40 6 Z" fill="#7A4A2B"/>
  <path d="M -34 6 L -34 -40 C -34 -52 -16 -52 -16 -40 L -16 6 Z" fill="#7A4A2B"/>
  <path d="M -10 6 L -10 -38 C -10 -50 8 -50 8 -38 L 8 6 Z" fill="#7A4A2B"/>
  <path d="M 14 6 L 14 -30 C 14 -42 32 -42 32 -30 L 32 6 Z" fill="#7A4A2B"/>
  <path d="M -58 10 L 38 10 L 38 44 L -58 44 Z" fill="#7A4A2B"/>
  <path d="M -54 -28 L -44 -28 M -30 -34 L -20 -34 M -6 -32 L 4 -32 M 18 -24 L 28 -24" stroke="#4F2C18" stroke-width="2.5"/>
</g>`);
R.push(`<text x="512" y="96" text-anchor="middle" font-family="Noto Serif Ethiopic, serif" font-weight="bold" font-size="44" fill="#1C1A17" letter-spacing="2">ክርስቶስ ፓንቶክራቶር</text>`);
R.push(`<rect x="0" y="0" width="1024" height="1024" fill="none" stroke="#1C1A17" stroke-width="36"/>`);
R.push(`<rect x="36" y="36" width="952" height="952" fill="none" stroke="#E0A32E" stroke-width="20"/>`);
R.push(`<rect x="56" y="56" width="912" height="912" fill="none" stroke="#1C1A17" stroke-width="7"/>`);
for (const [x,y] of [[36,36],[988,36],[36,988],[988,988]]) {
  R.push(`<rect x="${x-38}" y="${y-38}" width="76" height="76" fill="#8E2F26" stroke="#1C1A17" stroke-width="7"/>`);
  R.push(`<path d="M ${x-22} ${y} L ${x+22} ${y} M ${x} ${y-22} L ${x} ${y+22}" stroke="#E0A32E" stroke-width="9"/>`);
}
document.getElementById('root').innerHTML = R.join('');
</script>
</body></html>
```

### 11.2 Manuscript page: canon table, 900x1200

```html example:manuscript
<!doctype html>
<html><head><meta charset="utf-8"><style>html,body{margin:0;background:#111}svg{display:block}</style></head><body>
<svg xmlns="http://www.w3.org/2000/svg" width="900" height="1200" viewBox="0 0 900 1200">
<rect width="900" height="1200" fill="#EFE3C8"/>
<g id="root"></g>
</svg>
<script>
function bird(x, y, s, dir) {
  return `<g transform="translate(${x} ${y}) scale(${dir*s} ${s})" stroke="#1C1A17" stroke-width="3" stroke-linejoin="round">
    <ellipse cx="0" cy="0" rx="26" ry="15" fill="#F2E8D5"/>
    <circle cx="20" cy="-12" r="10" fill="#F2E8D5"/>
    <path d="M 28 -14 L 40 -10 L 28 -7 Z" fill="#E0A32E"/>
    <circle cx="23" cy="-14" r="2.5" fill="#1C1A17" stroke="none"/>
    <path d="M -4 -8 C 4 -24 20 -26 26 -12 C 16 -6 4 -2 -4 -8 Z" fill="#2E4E7E"/>
    <path d="M -24 0 C -36 -8 -44 -2 -46 8 C -36 8 -28 6 -24 0 Z" fill="#3E6B4F"/>
    <path d="M 0 -14 L 16 -20 M 2 -10 L 18 -16 M 4 -6 L 18 -10" stroke="#1C1A17" stroke-width="2"/>
    <path d="M -6 14 L -8 24 M 8 14 L 8 24" stroke="#E0A32E" stroke-width="3"/>
  </g>`;
}
function cross(x, y, s) {
  return `<g transform="translate(${x} ${y}) scale(${s})" stroke="#1C1A17" stroke-width="4" stroke-linejoin="round">
    <path d="M -14 -60 L 14 -60 L 14 -14 L 60 -14 L 60 14 L 14 14 L 14 60 L -14 60 L -14 14 L -60 14 L -60 -14 L -14 -14 Z" fill="#E0A32E"/>
    <path d="M -8 -50 L 8 -50 L 8 -8 L 50 -8 L 50 8 L 8 8 L 8 50 L -8 50 L -8 8 L -50 8 L -50 -8 L -8 -8 Z" fill="#B23A2C"/>
    <circle cx="0" cy="0" r="8" fill="#E0A32E"/>
  </g>`;
}
function plait(x0, y0, w, h, n, colA, colB) {
  const p = w/n, ymid = y0+h/2, A = h*0.30;
  let a = `M ${x0} ${ymid}`, b = `M ${x0} ${ymid}`;
  for (let i=0;i<n;i++) {
    const x = x0+i*p;
    a += ` C ${x+p*0.25} ${ymid-A}, ${x+p*0.75} ${ymid-A}, ${x+p} ${ymid}`;
    a += ` C ${x+p*1.25} ${ymid+A}, ${x+p*1.75} ${ymid+A}, ${x+p*2} ${ymid}`;
    b += ` C ${x+p*0.25} ${ymid+A}, ${x+p*0.75} ${ymid+A}, ${x+p} ${ymid}`;
    b += ` C ${x+p*1.25} ${ymid-A}, ${x+p*1.75} ${ymid-A}, ${x+p*2} ${ymid}`;
  }
  let out = `<clipPath id="p${x0}${y0}"><rect x="${x0-3}" y="${y0-3}" width="${w+6}" height="${h+6}"/></clipPath><g clip-path="url(#p${x0}${y0})">`;
  out += `<path d="${a}" fill="none" stroke="#1C1A17" stroke-width="22" stroke-linecap="round"/><path d="${a}" fill="none" stroke="${colA}" stroke-width="12" stroke-linecap="round"/>`;
  out += `<path d="${b}" fill="none" stroke="#1C1A17" stroke-width="22" stroke-linecap="round"/><path d="${b}" fill="none" stroke="${colB}" stroke-width="12" stroke-linecap="round"/>`;
  out += `</g>`;
  return out;
}
function plaitAt(cx, cy, len, thick, n, vertical, colA, colB) {
  const x = cx - len/2, y = cy - thick/2;
  if (vertical) return `<g transform="rotate(90 ${cx} ${cy})">${plait(x, y, len, thick, n, colA, colB)}</g>`;
  return plait(x, y, len, thick, n, colA, colB);
}
function weave(x0, y0, w, h, nx, ny, tones, gap) {
  const cw = w / nx, ch = h / ny, c = Math.min(cw, ch);
  const t = c * 0.62, lw = Math.max(2, c * 0.09), half = (t + 2 * lw) / 2;
  let out = `<rect x="${x0}" y="${y0}" width="${w}" height="${h}" fill="${gap}"/>`;
  for (let i = 0; i < nx; i++) {
    const x = x0 + (i + 0.5) * cw;
    out += `<rect x="${x - t/2}" y="${y0}" width="${t}" height="${h}" fill="${tones[i % tones.length]}" stroke="#1C1A17" stroke-width="${lw}"/>`;
  }
  for (let j = 0; j < ny; j++) {
    const y = y0 + (j + 0.5) * ch;
    out += `<rect x="${x0}" y="${y - t/2}" width="${w}" height="${t}" fill="${tones[(j + 1) % tones.length]}" stroke="#1C1A17" stroke-width="${lw}"/>`;
  }
  for (let i = 0; i < nx; i++) for (let j = 0; j < ny; j++) {
    if ((i + j) % 2 === 0) continue;
    const x = x0 + (i + 0.5) * cw, y = y0 + (j + 0.5) * ch, id = 'mw' + (cid++);
    out += `<clipPath id="${id}"><rect x="${x - half}" y="${y - half}" width="${half * 2}" height="${half * 2}"/></clipPath>`;
    out += `<g clip-path="url(#${id})"><rect x="${x - t/2}" y="${y0}" width="${t}" height="${h}" fill="${tones[i % tones.length]}" stroke="#1C1A17" stroke-width="${lw}"/></g>`;
  }
  return out;
}
let cid = 0;
const R = [];
// frame
R.push(`<rect x="0" y="0" width="900" height="1200" fill="#EFE3C8" stroke="#1C1A17" stroke-width="10"/>`);
R.push(`<rect x="18" y="18" width="864" height="1164" fill="none" stroke="#B23A2C" stroke-width="26"/>`);
R.push(`<rect x="36" y="36" width="828" height="1128" fill="none" stroke="#1C1A17" stroke-width="4"/>`);
R.push(`<rect x="44" y="44" width="812" height="1112" fill="none" stroke="#E0A32E" stroke-width="8"/>`);
R.push(`<rect x="54" y="54" width="792" height="1092" fill="none" stroke="#1C1A17" stroke-width="4"/>`);
// crosses in the red border
for (const [x,y] of [[300,18],[600,18],[300,1182],[600,1182],[18,300],[18,900],[882,300],[882,900]]) {
  R.push(`<path d="M ${x-14} ${y} L ${x+14} ${y} M ${x} ${y-14} L ${x} ${y+14}" stroke="#E0A32E" stroke-width="8"/>`);
}
// heading + small cross
R.push(cross(450, 94, 0.42));
R.push(`<text x="450" y="162" text-anchor="middle" font-family="Noto Serif Ethiopic, serif" font-weight="bold" font-size="30" fill="#B23A2C">ወንጌል ቅዱስ</text>`);
// small interlace band under the cross
R.push(`<rect x="330" y="188" width="240" height="30" fill="#223E66" stroke="#1C1A17" stroke-width="4"/>`);
R.push(plait(336, 191, 228, 24, 5, '#E0A32E', '#B23A2C'));
// canon table
const x0=90, x1=810, bayW=(x1-x0)/3;
const spring1=410, top1=250, spring2=740, top2=570;
// columns
for (let i=0;i<=3;i++) {
  const x = x0+i*bayW;
  const colY = top1 - 30, colH = spring2 - top1 + 70;
  R.push(`<rect x="${x-11}" y="${colY}" width="22" height="${colH}" fill="#B57A3E" stroke="#1C1A17" stroke-width="4"/>`);
  R.push(plaitAt(x, colY + colH/2, colH - 8, 22, 14, true, '#E0A32E', '#B23A2C'));
  R.push(`<rect x="${x-18}" y="${spring1-10}" width="36" height="20" fill="#E0A32E" stroke="#1C1A17" stroke-width="4"/>`);
  R.push(`<rect x="${x-18}" y="${spring2-10}" width="36" height="20" fill="#E0A32E" stroke="#1C1A17" stroke-width="4"/>`);
  R.push(`<rect x="${x-18}" y="${spring2+10}" width="36" height="16" fill="#E0A32E" stroke="#1C1A17" stroke-width="4"/>`);
}
// arches + bays
const nums1 = ['፩','፪','፫'], nums2 = ['፬','፭','፮'];
const lines = [
 ['ጴጥሮስ ወእንድርያስ','ያዕቆብ ወዮሐንስ','ፊልጶስ ወበርተሎሜዎስ','ቶማስ ወማቴዎስ'],
 ['ያዕቆብ ወሰምዖን','ይሁዳ ወታዴዎስ','ማትያስ ወመርቆስ','ሉቃስ ወስምዖን'],
 ['ጴጥሮስ ወጳውሎስ','እንድርያስ ወፊልጶስ','በርተሎሜዎስ ወቶማስ','ማቴዎስ ወያዕቆብ'],
];
for (let row=0; row<2; row++) {
  const spring = row===0?spring1:spring2, top = row===0?top1:top2;
  const nums = row===0?nums1:nums2;
  for (let i=0;i<3;i++) {
    const a = x0+i*bayW, b = x0+(i+1)*bayW, mid=(a+b)/2;
    const arch = `M ${a} ${spring} L ${a} ${top+40} C ${a} ${top+10} ${mid-20} ${top} ${mid} ${top} C ${mid+20} ${top} ${b} ${top+10} ${b} ${top+40} L ${b} ${spring} Z`;
    R.push(`<path d="${arch}" fill="#F2E8D5" stroke="#1C1A17" stroke-width="5"/>`);
    R.push(`<path d="M ${a+10} ${spring-6} L ${a+10} ${top+44} C ${a+10} ${top+18} ${mid-18} ${top+10} ${mid} ${top+10} C ${mid+18} ${top+10} ${b-10} ${top+18} ${b-10} ${top+44} L ${b-10} ${spring-6}" fill="none" stroke="#B23A2C" stroke-width="3"/>`);
    R.push(`<text x="${mid}" y="${top+70}" text-anchor="middle" font-family="Noto Serif Ethiopic, serif" font-size="30" fill="#B23A2C">${nums[i]}</text>`);
    for (let k=0;k<2;k++) {
      R.push(`<text x="${mid}" y="${top+108+k*36}" text-anchor="middle" font-family="Noto Serif Ethiopic, serif" font-size="15" fill="#1C1A17">${lines[i][k]}</text>`);
    }
  }
}
// woven spandrel panels, birds nested on them
for (const [bx, by] of [[180,205],[720,205],[180,525],[720,525]]) {
  R.push(weave(bx-62, by-28, 124, 56, 10, 5, ['#E0A32E','#B23A2C','#2E4E7E','#F2E8D5'], '#EFE3C8'));
}
R.push(bird(180, 205, 0.85, 1));
R.push(bird(720, 205, 0.85, -1));
R.push(bird(180, 525, 0.85, 1));
R.push(bird(720, 525, 0.85, -1));
// text columns
const col1 = [
 'በስመ አብ ወወልድ',
 'ወመንፈስ ቅዱስ።',
 'አሐዱ አምላክ አሜን።',
 'ጸሐፍኩ ለውሉድ።',
 'ትምህርተ ጽድቅ።',
 'አስተምህሮ ሐዋርያት።',
 'ወነቢያት ወመምህራን።',
 'ለዓለም ዓለም አሜን።',
];
const col2 = [
 'ወተነበበ ወንጌል',
 'ቅዱስ በቤተ ክርስቲያን።',
 'በዓለ ልደቱ ለእግዚእነ።',
 'ኢየሱስ ክርስቶስ።',
 'ሰላም ለማርያም።',
 'ወለዮሴፍ ወለሕፃናት።',
 'አክብሩ ሰንበተ።',
 'ለዓለም ዓለም አሜን።',
];
function textCol(x, lines) {
  let out = '';
  lines.forEach((line,i) => {
    out += `<text x="${x}" y="${862+i*31}" font-family="Noto Serif Ethiopic, serif" font-size="17" fill="${i===0?'#B23A2C':'#1C1A17'}">${line}</text>`;
  });
  // red initial
  out += `<rect x="${x-24}" y="${842}" width="14" height="14" fill="#B23A2C" stroke="#1C1A17" stroke-width="2"/>`;
  out += `<path d="M ${x-21} ${846} L ${x-13} ${846} M ${x-17} ${842} L ${x-17} ${850}" stroke="#E0A32E" stroke-width="2"/>`;
  return out;
}
R.push(textCol(100, col1));
R.push(textCol(470, col2));
// bottom tailpiece
R.push(`<rect x="330" y="1120" width="240" height="24" fill="none" stroke="#1C1A17" stroke-width="3"/>`);
R.push(plait(336, 1123, 228, 18, 5, '#B23A2C', '#2E4E7E'));
document.getElementById('root').innerHTML = R.join('');
</script>
</body></html>
```

### 11.3 Cross ornament: processional cross, 900x1200

```html example:ornament
<!doctype html>
<html><head><meta charset="utf-8"><style>html,body{margin:0;background:#111}svg{display:block}</style></head><body>
<svg xmlns="http://www.w3.org/2000/svg" width="900" height="1200" viewBox="0 0 900 1200">
<rect width="900" height="1200" fill="#1C1A17"/>
<g id="root"></g>
</svg>
<script>
const BLACK='#1C1A17', OP1='#F2C75C', OP2='#E0A32E', OP3='#B87A18';
const VERM='#B23A2C', WHITE='#F2E8D5', CREAM='#F2E8D5', MAL='#3E6B4F', OCHRE='#B57A3E', LIGHT='#D19A55';
const INDIGO='#2E4E7E', FIELD='#1C1A17', FIELD2='#3A2416';
// Multicolour mineral lattice on a soot ground: no all-gold field, no gradient.
let cid=0;
function weave(x0,y0,w,h,nx,ny,tones,gap){
  const cw=w/nx, ch=h/ny, c=Math.min(cw,ch), t=c*0.62, lw=Math.max(2,c*0.09), half=(t+2*lw)/2;
  let out=`<rect x="${x0}" y="${y0}" width="${w}" height="${h}" fill="${gap}"/>`;
  for(let i=0;i<nx;i++){const x=x0+(i+0.5)*cw;
    out+=`<rect x="${x-t/2}" y="${y0}" width="${t}" height="${h}" fill="${tones[i%tones.length]}" stroke="${BLACK}" stroke-width="${lw}"/>`;}
  for(let j=0;j<ny;j++){const y=y0+(j+0.5)*ch;
    out+=`<rect x="${x0}" y="${y-t/2}" width="${w}" height="${t}" fill="${tones[(j+1)%tones.length]}" stroke="${BLACK}" stroke-width="${lw}"/>`;}
  for(let i=0;i<nx;i++)for(let j=0;j<ny;j++){
    if((i+j)%2===0)continue; const x=x0+(i+0.5)*cw, y=y0+(j+0.5)*ch, id='wv'+(cid++);
    out+=`<clipPath id="${id}"><rect x="${x-half}" y="${y-half}" width="${half*2}" height="${half*2}"/></clipPath>`;
    out+=`<g clip-path="url(#${id})"><rect x="${x-t/2}" y="${y0}" width="${t}" height="${h}" fill="${tones[i%tones.length]}" stroke="${BLACK}" stroke-width="${lw}"/></g>`;}
  return out;
}
function terminal(cx,cy,R){
  let out=`<circle cx="${cx}" cy="${cy}" r="${R+4}" fill="${BLACK}"/>`;
  for(const a of [-90,0,90,180]){const r=a*Math.PI/180, lx=cx+Math.cos(r)*R*0.96, ly=cy+Math.sin(r)*R*0.96;
    out+=`<circle cx="${lx}" cy="${ly}" r="${R*0.52+4}" fill="${BLACK}"/>`;}
  out+=`<circle cx="${cx}" cy="${cy}" r="${R}" fill="${OCHRE}"/>`;
  for(const a of [-90,0,90,180]){const r=a*Math.PI/180, lx=cx+Math.cos(r)*R*0.96, ly=cy+Math.sin(r)*R*0.96;
    out+=`<circle cx="${lx}" cy="${ly}" r="${R*0.52}" fill="${a===0?LIGHT:OCHRE}"/>`;}
  out+=`<circle cx="${cx}" cy="${cy}" r="${R*0.62}" fill="none" stroke="${BLACK}" stroke-width="3"/>`;
  out+=`<circle cx="${cx}" cy="${cy}" r="${R*0.34}" fill="${CREAM}" stroke="${BLACK}" stroke-width="4"/>`;
  out+=`<circle cx="${cx}" cy="${cy}" r="${R*0.20}" fill="${VERM}" stroke="${BLACK}" stroke-width="3"/>`;
  out+=`<circle cx="${cx}" cy="${cy}" r="${R*0.07}" fill="${OP2}"/>`;
  return out;
}
const R=[];
// dark diaper field
for(let y=70;y<1140;y+=96)for(let x=70;x<860;x+=96){
  R.push(`<path d="M ${x-6} ${y} L ${x+6} ${y} M ${x} ${y-6} L ${x} ${y+6}" stroke="${FIELD2}" stroke-width="3" opacity=".8"/>`);
}
const cross='M 330 110 L 570 110 L 570 480 L 810 480 L 810 720 L 570 720 L 570 1090 L 330 1090 L 330 720 L 90 720 L 90 480 L 330 480 Z';
R.push(`<clipPath id="crossClip"><path d="${cross}"/></clipPath>`);
R.push(`<g clip-path="url(#crossClip)"><g transform="rotate(-45 450 600)">${weave(450-820,600-820,1640,1640,32,32,[OCHRE,VERM,INDIGO,LIGHT,OCHRE],FIELD)}</g></g>`);
R.push(`<path d="${cross}" fill="none" stroke="${BLACK}" stroke-width="11" stroke-linejoin="round"/>`);
R.push(`<path d="${cross}" fill="none" stroke="${OP2}" stroke-width="5" stroke-linejoin="round" opacity=".95"/>`);
R.push(terminal(450,110,52));
R.push(terminal(450,1090,52));
R.push(terminal(90,600,52));
R.push(terminal(810,600,52));
function cartouche(x,y,w,h,label,fs){
  return `<g><rect x="${x}" y="${y}" width="${w}" height="${h}" rx="3" fill="${OCHRE}" stroke="${BLACK}" stroke-width="5"/>
    <rect x="${x+5}" y="${y+5}" width="${w-10}" height="${h-10}" fill="none" stroke="${BLACK}" stroke-width="2"/>
    <text x="${x+w/2}" y="${y+h/2+fs*0.36}" text-anchor="middle" font-family="Noto Serif Ethiopic, serif" font-weight="bold" font-size="${fs}" fill="${BLACK}">${label}</text></g>`;
}
R.push(cartouche(352,246,196,62,'መስቀል ቅዱስ',28));
R.push(cartouche(352,856,196,56,'ወልደ አምላክ',24));
R.push(cartouche(142,558,148,80,'ማርያም',22));
R.push(cartouche(610,558,148,80,'ዮሐንስ',22));
R.push(`<g transform="translate(450 600)">
  <circle r="128" fill="${WHITE}" stroke="${BLACK}" stroke-width="8"/>
  <circle r="118" fill="none" stroke="${VERM}" stroke-width="5"/>
  <circle r="110" fill="none" stroke="${OP2}" stroke-width="3"/>
  <rect x="-7" y="-76" width="14" height="152" fill="${OCHRE}" stroke="${BLACK}" stroke-width="4"/>
  <rect x="-72" y="-22" width="144" height="13" fill="${OCHRE}" stroke="${BLACK}" stroke-width="4"/>
  <circle cx="0" cy="-46" r="15" fill="#7B4A2A" stroke="${BLACK}" stroke-width="3"/>
  <circle cx="0" cy="-46" r="22" fill="none" stroke="${OP2}" stroke-width="4"/>
  <path d="M -13 -30 C -13 -12 13 -12 13 -30 L 13 6 L -13 6 Z" fill="#7B4A2A" stroke="${BLACK}" stroke-width="3"/>
  <path d="M -14 4 L 14 4 L 19 24 L -19 24 Z" fill="${WHITE}" stroke="${BLACK}" stroke-width="3"/>
  <path d="M -11 24 L -15 64 L 15 64 L 11 24 Z" fill="#7B4A2A" stroke="${BLACK}" stroke-width="3"/>
  <path d="M -13 -26 L -72 -26 M 13 -26 L 72 -26" stroke="#7B4A2A" stroke-width="8"/>
  <path d="M -72 -26 L -78 -14 M 72 -26 L 78 -14" stroke="#7B4A2A" stroke-width="6"/>
  <g transform="translate(-88 30)">
    <circle r="8" fill="#7B4A2A" stroke="${BLACK}" stroke-width="2"/><path d="M -14 -4 L 14 -4 L 18 42 L -18 42 Z" fill="${INDIGO}" stroke="${BLACK}" stroke-width="3"/>
    <circle r="11" fill="none" stroke="${OP2}" stroke-width="3"/>
  </g>
  <g transform="translate(88 30)">
    <circle r="8" fill="#7B4A2A" stroke="${BLACK}" stroke-width="2"/><path d="M -14 -4 L 14 -4 L 18 42 L -18 42 Z" fill="${VERM}" stroke="${BLACK}" stroke-width="3"/>
    <circle r="11" fill="none" stroke="${OP2}" stroke-width="3"/>
  </g>
</g>`);
// thin frame, so the cross fills
R.push(`<rect x="0" y="0" width="900" height="1200" fill="none" stroke="${BLACK}" stroke-width="26"/>`);
R.push(`<rect x="26" y="26" width="848" height="1148" fill="none" stroke="${OCHRE}" stroke-width="12"/>`);
R.push(`<rect x="40" y="40" width="820" height="1120" fill="none" stroke="${OP2}" stroke-width="3"/>`);
for(const [x,y] of [[33,33],[867,33],[33,1167],[867,1167]]){
  R.push(`<rect x="${x-20}" y="${y-20}" width="40" height="40" fill="${VERM}" stroke="${BLACK}" stroke-width="4"/>`);
  R.push(`<path d="M ${x-11} ${y} L ${x+11} ${y} M ${x} ${y-11} L ${x} ${y+11}" stroke="${OP2}" stroke-width="6"/>`);
}
document.getElementById('root').innerHTML=R.join('');
</script>
</body></html>
```

## 12. Pastiche self-check (run before shipping)

Render at the exact viewport. Answer yes/no; fix every P and every missing C.

**C cues (want yes).**
C1 round moon face (w/h 0.70-0.85). C2 almond eyes, tapered corners, thick upper lid, thin lower, large iris. C3 two arched brows with a gap. C4 two-lip mouth on a dark line. C5 tapering nose, curved base, wings, nostrils. C6 headcloth/hair covers crown and sides. C7 continuous black contour. C8 flat mineral colour, three bands on faces **and garments**, no gradient. C9 registers/ground lines. C10 hierarchy of scale, frontal holy figures. C11 round halo. C12 integral frame/border. C13 real Ge'ez naming a figure. C14 orpiment, not metallic gold.

**P cues (want no).**
P1 oversized cartoon eyes: height/width above 0.55, round pupil, tall opening.
P2 neon or gradient palette: fluorescent pink/cyan/lime, or a screen gradient.
P3 missing black contour: soft or airbrushed edges, forms float.
P4 register collapse: a crowd on one undivided plane, no ground line.
P5 faux Ge'ez: decorative squiggles that form no words.
P6 gold everywhere: metallic gold on every halo, robe and frame edge.
P7 one fixed meaning per colour: a one-to-one legend treated as doctrine.

**P2 and P6 are mechanical checks.** Search the file for `<radialGradient`,
`<linearGradient`, `fill="url(#`, `filter=`, `GaussianBlur`. Any one is a hard
P2: the centre panel is flat. A one-colour all-gold object is P6; a three-colour
orpiment lattice is not.

**Ornament checks (want yes).**
O1 the object fills at least 0.88 of W and 0.88 of H.
O2 every visible arm or band is woven edge to edge; no flat arm.
O3 at least 8 bands across a frame band and 10 across a border strip; 6-8 on a
cross arm.
O4 the over-under is visible (the over-patches are present, not a flat grid).
O5 the Ge'ez programme is legible, along the band, never mirrored, and not a
separate cartouche that cuts the plait.
O6 the terminals are lobed and bossed (cross or frame).
O7 a border strip is a band, not a scene; a cross has no figures outside the
central medallion.
O8 a border is a two-strand plait, not a basket; a frame has a continuous
programme and a flat centre.

**Ship rule.** Any P: fix and re-render. Any Ornament O false: fix and
re-render. Fewer than 12 of 14 C: fix the weakest two and re-render. A
1024x1024 render under 12 KB is blank: fix it. Check the first stable frame.

**Mechanical check.** With Chromium:
`chromium --headless --no-sandbox --disable-gpu --hide-scrollbars --force-device-scale-factor=1 --window-size=W,H --screenshot=out.png --virtual-time-budget=6000 file:///abs/answer.html`
Then confirm `out.png` is larger than 12 KB and the page loads no external
image, stylesheet, link or import tags. Only the pinned anime.js URL is allowed;
the static frame never needs it.

## 13. Sources

Short source ids; links are https.

- `gnisci-2019` — round faces, almond eyes, pursed lips, comb brows. https://ora.ox.ac.uk/objects/uuid:d743db19-64d2-4af0-9fbb-dafa23b7528e (all rights reserved; short quotation).
- `walters-technique` — distemper, three bands, black contour, registers, inscriptions, frame. https://journal.thewalters.org/volume/78/note/ethiopian-icon-paintings (all rights reserved; short quotation).
- `eotc-colours` — five-colour catechesis, attested denominational meaning, not technical analysis. https://eotcmk.org/e/picture-of-salvation (denominational quotation; short spans).
- `walters-w838` — canon-table interlace, curtains, birds. https://thedigitalwalters.org/Data/WaltersManuscripts/html/W838/ (CC-BY).
- `met-open-access` — reference provenance. https://www.metmuseum.org/art/collection/search/309529 (CC0).
- `anime-npm` — anime.js 4.5.0, MIT; https://cdn.jsdelivr.net/npm/animejs@4.5.0/+esm.
- `paperjs` — MIT; https://paperjs.org/about. `roughjs` — MIT; https://github.com/rough-stuff/rough.
- `konva` — MIT; https://konvajs.org/docs/about.html. `twojs` — MIT; https://two.js.org/.
- `agentskills-spec` — one-file skill and frontmatter; https://agentskills.io/specification.
- `anthropic-skills` — fresh-context activation and the paired arms; https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills.
