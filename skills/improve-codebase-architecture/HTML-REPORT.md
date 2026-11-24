# Review deck format

The architecture review is a Work App plan deck at
`.work/plans/<slug>/index.html`, shown with the `plan` tool. Follow
`skill://work-plan` for everything not covered here. The app injects the house
stylesheet (light and dark), the annotation overlay, the deck runtime and
mermaid, so:

- **No** CDN links, Tailwind, mermaid `<script>`, external fonts, annotation
  script or table of contents.
- **Prefer no CSS.** Any rule you add uses only the injected tokens (`--bg`
  `--fg` `--muted` `--accent` `--card` `--border`, plus `--ok` `--danger`
  `--accent-2`) or `currentColor`. A hardcoded colour breaks dark mode.
- The page ends with a literal `</body>`.

## Scaffold

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>Architecture review: {{area}}</title>
</head>
<body data-deck>

<section class="slide title" id="deck-title">
  <p class="kicker">Architecture review · {{repo}} · {{date}}</p>
  <h1>{{N}} deepening opportunities in {{area}}</h1>
  <ul class="pts">
    <li>Scope: {{hot spots or the user's direction}}</li>
    <li>Top pick: {{candidate name}}</li>
    <li>Legend: <span class="tag">module</span> dashed edge = seam,
        <span class="tag gone">leak</span>, highlighted node = deep module</li>
  </ul>
</section>

<!-- one slide per candidate, strongest first -->
<section class="slide" id="cand-order-intake">…</section>

<section class="slide" id="top-recommendation">…</section>

<section class="slide" id="explore" data-question="pick">…</section>

</body>
</html>
```

## Candidate slide

The diagram carries the weight; prose is sparse and uses the vocabulary from
SKILL.md without ceremony. The section `id` is `cand-<slug>`; comments come back
keyed by it.

```html
<section class="slide" id="cand-order-intake">
  <p class="kicker">
    <span class="tag have">Strong</span> <span class="tag">ports &amp; adapters</span>
  </p>
  <h2>Collapse the Order intake pipeline into one deep module</h2>
  <ul class="pts">
    <li>Problem: four shallow modules, pricing leaks across the seam</li>
    <li>Solution: one Order intake interface; pipeline becomes implementation</li>
    <li>
      <details><summary>Wins: locality and leverage</summary>
        <div class="deep">
          <ul>
            <li>locality: intake bugs concentrate in one module</li>
            <li>leverage: one interface, 6 call sites</li>
            <li>tests hit one interface; delete 4 shallow wrappers</li>
          </ul>
        </div>
      </details>
    </li>
    <li>
      <details><summary>Files</summary>
        <div class="deep"><ul>
          <li><code>orders/handler.go</code></li>
          <li><code>orders/validator.go</code></li>
        </ul></div>
      </details>
    </li>
  </ul>
  <div class="side">
    <pre class="mermaid">
flowchart LR
  subgraph Before
    H[OrderHandler] --> V[OrderValidator] --> R[OrderRepo]
    R -. leak .-> P[PricingClient]
  end
  subgraph After
    I[Order intake] -. seam .- A1[(Postgres adapter)]
    I -. seam .- A2[(In-memory adapter)]
  end
  classDef changed stroke-width:3px
  class I changed
    </pre>
  </div>
</section>
```

- **Kicker**: strength badge — `tag have` = Strong, `tag ext` = Worth
  exploring, plain `tag` = Speculative — plus a plain `tag` for the dependency
  category (`in-process`, `local-substitutable`, `ports & adapters`, `mock`).
- **Headline** names the deepening as a full claim.
- **Bullets**: Problem (one line), Solution (one line), Wins and Files as
  drill-downs. Wins bullets are ≤6 words, in vocabulary terms: never "easier to
  maintain" or "cleaner code".
- **ADR conflict**: an extra bullet, `<div class="note warn">` inside its
  drill-down: "Contradicts ADR-0007; worth reopening because …".
- **Side**: the before/after diagram. No paragraphs to explain it; if it needs
  one, redraw it.

## Diagram patterns

Vary them; not every candidate is a flowchart. All of them fit in the `.side`
column.

- **Mermaid before/after** (the workhorse): one `flowchart` with `Before` and
  `After` subgraphs, as above. `class X changed` (with a `classDef changed …`
  line) highlights the deepened module; the rest renders as context. Dotted
  edges for seams, a `leak`-labelled edge for leakage. A `sequenceDiagram`
  works for "before: 6 round-trips; after: 1".
- **Cross-section** (layered shallowness): inline SVG, horizontal bands for the
  layers a call passes through. Before: six thin bands each doing nothing.
  After: one thick band labelled with the consolidated responsibility.
- **Mass diagram** ("interface as wide as implementation"): inline SVG, two
  rectangles per module, interface vs implementation height. Shallow: nearly
  equal. Deep: short interface, tall implementation.
- **Call-graph collapse**: before, nested boxes of calls; after, one box with
  the now-internal calls faded inside.

Inline SVG rules: `viewBox` sized for the side column (~480×320), colours only
via `currentColor` and `var(--…)` tokens, `stroke-dasharray` for seams,
`var(--danger)` for leaks, `var(--accent)` for the deep module. Labels as
`<text>` at small size, uppercase reads as schematic. No scripts, no animation.

## Top recommendation slide

```html
<section class="slide" id="top-recommendation">
  <p class="kicker">Top recommendation</p>
  <h2>Start with the Order intake module</h2>
  <ul class="pts">
    <li>One sentence on why it goes first</li>
    <li><a href="#cand-order-intake">See the candidate</a></li>
  </ul>
</section>
```

## Explore ballot

The last slide asks which candidate to grill. One option per candidate,
`data-option` = the candidate's slug (without `cand-`), the top recommendation
tagged:

```html
<section class="slide" id="explore" data-question="pick">
  <p class="kicker">Next</p>
  <h2>Which candidate do you want to explore?</h2>
  <div data-options>
    <div data-option="order-intake" data-label="Collapse Order intake" data-tag="recommended">
      <p>Strong. Highest locality win, hot spot in the last 40 commits.</p>
    </div>
    <div data-option="pricing-seam" data-label="Real seam for pricing">
      <p>Worth exploring. Needs a second adapter to justify it.</p>
    </div>
  </div>
</section>
```

This is the only ballot in the deck. Do not ask interface questions here.

## Tone

Plain English, concise, architecture nouns and verbs straight from the
vocabulary table. Phrasings that fit:

- "Order intake module is shallow: interface nearly matches the implementation."
- "Pricing leaks across the seam."
- "Deepen: one interface, one place to test."
- "Two adapters justify the seam: HTTP in prod, in-memory in tests."

No hedging, no throat-clearing. If a sentence could be a bullet, make it a
bullet; if a bullet could be cut, cut it.
