# Visual roles

| Role | Light | Dark | Icon | Meaning |
|---|---|---|---|---|
| You decide | `#b51f33` | `#ff6470` | person | Your core message, choices, activity, verdict and own words |
| Your agent | `#2f5bea` | `#7c9cff` | checkbox | Technical work: building, testing, hosting and checks |
| Route and what you keep | `#0e7c7b` | `#2fb8b0` | knotted thread | The route, named methods, the method card and what you keep |
| Neutral | `#59636e` | `#9198a1` | none | Infrastructure, notes and facts |

Where each role appears:

- **README pictures:** `present-together-header-*` is the header and carries the legend (person for
  You decide, checkbox for Your agent, knotted thread for Route and what you keep),
  `present-together-proof-*` Lea's predict-then-reveal example with simulated votes, and
  `present-together-route-*` the main diagram (one route, two roles).
- **Earlier pictures**, no longer shown in the README and kept in this folder: `route-*` (the earlier
  route diagram), `competence-*` (the coaching principle) and `reveal-*` (the earlier version of Lea's
  example: teal for interest on interest, grey for the comparison). The social preview
  `social-preview.jpg` is the riso print.
- **Icons:** a 14 px `icon-you.svg` marks the four moments where your view comes first
  (`alt="your view first"`), in the route of `docs/START-HERE.md`.
- **Mermaid:** the sequence diagram in `docs/START-HERE.md` groups its actors in transparent role
  tints.

For new visuals:

- Supply matching light and dark SVGs with the same geometry and wording, viewBox width 880 (the
  README pictures; the earlier pictures use 1100).
- Font stack: `-apple-system,BlinkMacSystemFont,'Segoe UI','Noto Sans',Helvetica,Arial,sans-serif`.
- `role="img"`, a title and a description (a title suffices for an icon), full alt text where
  embedded, no metadata or editor attributes.
- Colour never works alone: pair it with a label or icon. No coloured emoji or gradients. The only
  fills besides the page colour are the canon soft fill (`#f6f8fa`, dark `#161b22`) for panels and
  bars and the light archive mat (`#ecebe5`) behind an illustration in the dark theme.
- Preview both themes at desktop width (1280 px) and on phones at 390 px and 320 px; keep PNG
  previews outside the repository.
