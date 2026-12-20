# On-screen stick: travel and arrow (issue 1400)

R = the well's radius.

- Knob: the skin's own art, unchanged, half the well across (radius 0.5 R), opaque.
- Travel of the knob's centre: 1.2 R, at least 48 dp and at most 2 R, in a circle.
- Landing: within a third of R of the centre, the touch is the neutral point. Further out, the push counts from that far out.
- Arrow: solid arrowhead with a notched back (longer than wide, so the direction reads at any angle), pointing in the direction of the push, about 0.46 R long, its centre 0.88 R from the knob's centre. White at 92%, dark outline at 60%.
- Arrow visibility: from 12% of the travel to the limit. Hidden at rest and on release. No animation.
- Order: page art, other controls, knobs, arrows.
- Edge of the screen: the knob stops before it is cut; the arrow stops at the edge, over the knob's rim.
- No text, so nothing to translate.
