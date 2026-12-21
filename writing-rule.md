# Writing rules for this blog

Instructions for any AI agent that drafts, edits, or publishes posts here. They come from the author's feedback
while writing "A dF/F baseline that ignores sustained activity in inhibitory neurons" (December 2026). A direct
instruction from the author in the current session overrides anything here.

---

## 1. Before drafting

- **Read the author's own writing first.** Open one or two posts in `posts/*/index.qmd` and any source document the
  author provides. Match their voice, section structure, length, and how many references they use.
- **Fact-check every claim** against the code and data before writing it. Keep track of what is confirmed and what
  is assumed. Report findings the author should know but that don't belong in the post (e.g., what a cited paper
  actually did) in chat, not in the post.
- **Ask instead of guessing** about genotypes, contributor roles, dataset provenance, and results you can't find.
- **If you can run sub-agents,** have reviewers with distinct expertise read the first full draft: domain
  scientist, instrumentation expert, methods/signal-processing expert, science editor. Check every claim they make
  yourself before you apply it.
- **Draft in `posts/YYYY-MM-<slug>/`** with `index.qmd`, `figures/`, `references.bib`, and `ieee.csl`. Preview
  with `quarto preview`.

## 2. Voice and tone

- **Blunt, concise, kind, delightful.**
- **Use American English** in text, captions, and figure labels: "color", "behavior", "gray", "analyze",
  "modeling", "labeled", "center" (not "colour", "behaviour", "grey", "analyse", "modelling", "labelled", "centre").
- **No cocky, cheesy, or salesy phrasing.** No punchy one-line closers.
- **Don't undersell either.** If the work fixes a problem, say so: "To fix this, we built a new baseline."
- **Never frame the work as unoriginal** ("None of this is new on its own"). To place it in context, name the
  fields where similar approaches are used and cite them.
- **First-person opinion is welcome when it is an opinion:** "In my opinion, visual QC is the most important
  groundwork for developing a protocol like this." Flat declaratives ("Visual QC drove the development.") read dry.
- **Speculate in a professional, measured way:** "…are likely affected as well", not "It is easy to imagine…".
- **Drop self-deprecating hedges** that only lower the post ("We have only started on…", "a sanity check, not a
  proof"). Keep real caveats, ideally with a practical recommendation.
- **Bold the one or two statements a reader must not miss**, e.g., "**Importantly, we are not trying to recover a
  firing-rate baseline**".
- **Biology generalizations: "many" or "some", not "all".** For example, not all inhibitory neurons track running,
  and sustained activity is often, but not always, movement-related.

## 3. Structure

- **Plain-language explanation first.** Technical and setting-specific detail goes in collapsible callouts:
  `::: {.callout-note collapse="true" title="Details: …"}`. This covers parameter bounds, optimizer settings,
  fallback passes, filter definitions, and supplementary figures.
- **Section titles describe the content and fit the kind of work.** Avoid cute or moralizing titles.

  | Avoid | Use |
  |---|---|
  | "Fitting from below" | "Finding the lower envelope" |
  | "Keeping the fit honest" (what would be dishonest?) | "Keeping the fit stable" |
  | "Does it work?" (doesn't fit a methods post) | "Testing on different datasets" |

- **Every important section needs a visual.**
- **State practical caveats with a recommendation.** Example: high activity at session start can't be told apart
  from bleaching, so we recommend 1–2 minutes of imaging before the session starts.
- **End with the bigger purpose,** with a link to the relevant project page, plus what getting it wrong would cost
  downstream.
- **Order:** Contributors block at the top → body → Summary → Resources (public code only) → References.
- **No notes about AI tools** unless the author asks for one.
- **Tags:** add the relevant categories, e.g., `signal processing`.

## 4. Editing the author's text

- **Make minimal, targeted edits.** If asked to change one thing, change only that. The author's complaint on one
  draft was "you changed too much".
- **When the author gives exact wording, use it verbatim.**
- **If a sentence is hard to interpret, rewrite it plainly or remove it.** Don't patch it.
- **Back up the current version** before any large rewrite.

## 5. Accuracy

- **Every number in text and captions must come from a script you ran.** When data change, recompute and update
  the text, the captions, and the Summary together.
- **Be ready to prove a figure is real.** If asked "is this real?", give the source (session, cell, file) plus a
  numerical match to the stored result.
- **Name what is being counted,** e.g., optimizer steps vs. outer iterations. A mislabeled count can make a figure
  look implausible.
- **Never attribute a dataset or source without the author's confirmation.** A filename is not confirmation.
- **Read a paper's methods before citing it for a methods claim.** Keep references few and relevant, like the
  previous posts.
- **Use public, consistent naming:**
  - Use brain areas ("VISp neurons") and official allele names (e.g., *Slc32a1-Cre;TIT2L-GCaMP8s*,
    *SNAP25-Cre;TIT2L-RiboL1-GCaMP8s*).
  - No internal line codes, mouse IDs, or session dates in text or figures.
  - Spell names identically in text and figure labels.
- **When new data contradict a claim, tell the author and rewrite the claim.** Don't pick examples to protect it.
- **Code links must be public.** Check that the linked code does what the post describes, and flag any mismatch.
- **Check that the settings you describe are what actually ran,** e.g., window lengths that depend on a
  frame-rate argument.

## 6. Contributors and affiliations

- **Format:** `- **Name** — Role.`, sorted by last name.
- **Roles are precise and modest, in the author's words.** Minimal contributions get minimal labels ("Early
  exploration"). Don't repeat roles in the body text.
- **Check name spelling against official institutional pages** (e.g., "Jérôme Lecoq").
- **Affiliations:**
  - Put the author in the front matter:
    ```yaml
    author:
      - name: Jinho Kim
        affiliations:
          - name: Allen Institute, Neural Dynamics
    ```
  - Contributors header: `**Contributors** (Allen Institute, Neural Dynamics, unless noted)`.
  - External contributors get their affiliation in parentheses, checked on their institution's page.

## 7. Figures

- **Redesign every figure.** Never paste figures from internal documents.
  - Keep one script per figure, plus a shared style module (font: Source Sans 3).
  - Keep one color per method across all figures: previous method orange `#f47230`, new method blue `#257de0`,
    raw gray `#b9b9b9`.
- **Heatmaps: viridis.**
- **Guide the reader's eye:** an arrow at the event of interest; highlight bands dark enough to see (`#e2e2e2` with
  dashed edges).
- **Panel titles must explain themselves.** Remove or explain cryptic labels such as mouse IDs and dates. Use
  "Session 1", "M1", etc.
- **Show the context needed to read the result**, e.g., how much each mouse ran.
- **Choosing examples:**
  - Don't overrepresent one subject.
  - Include contrasting conditions, e.g., a mouse that rarely ran.
  - Pick examples by a stated criterion and give it in the caption.
  - Prefer criteria that measure what matters; a coefficient of variation, for instance, favors subjects that
    barely move.
- **Don't let the layout imply a relationship the data don't support.** For example, per-session panels ordered by
  a behavioral variable suggest that variable explains the effect. If the claim is about the pooled effect, show
  pooled data and add a compact per-group summary so outliers stay visible.
- **Image + GIF that belong together go under one caption.**
- **Supplementary figures go inside the detail callouts.**
- **Use static images, not client-rendered diagrams.** Mermaid showed an error inside a collapsed callout.
- **After every render, open the image.** Check for overlaps, clipped labels, and unbalanced empty space.

## 8. Pre-publish checklist

- [ ] No placeholders. Search for `XX`, `[RESULT`, `[UPDATE`, `TODO`, `TBD`, and stray bracketed notes. Ask the
      author to resolve each one; never publish with a placeholder.
- [ ] American spelling throughout text, captions, and figure labels.
- [ ] Date set as the author specifies (front matter `date:`).
- [ ] Every citation resolves; every external link returns HTTP 200.
- [ ] `quarto render posts/<slug>/index.qmd` runs with no warnings, and all `#figure-N` / `#table-N` anchors exist
      in the HTML.
- [ ] Text, captions, and Summary match the final figures and numbers.
- [ ] No internal paths, mouse IDs, private repositories, or internal line codes.
- [ ] Explicit go-ahead from the author before commit, push, or publish. If the author says "stop", stop at once and
      report what has and hasn't been done.

## 9. Publishing

1. `git add posts/<slug>`, commit (with whatever attribution line your environment requires), then
   `git push origin main`.
2. `quarto publish gh-pages --no-prompt --no-browser`. This builds `_site/` and pushes it to the `gh-pages` branch;
   `_site/` itself is git-ignored.
3. After 1–2 minutes, check the live page: title, date, one figure URL, and the post listed on the home page.
4. For small follow-up edits to an approved post, repeat steps 1–3 and tell the author what changed.

## 10. Quarto notes

- Manual anchors: `{#figure-N}` on images; link with `[Figure N](#figure-N)`.
- `.lightbox` on an image drops its id. Wrap the image in a `::: {#figure-N}` div instead.
- An image and a GIF under one caption: a raw HTML `<figure>` with a single `<figcaption>`.
- Front matter used: `bibliography: references.bib`, `csl: ieee.csl`, `link-citations: true`,
  `toc-location: right`.
- `quarto preview` doesn't always re-render on file touch. Run `quarto render <file>` explicitly before checking.
- This file is excluded from the site build in `_quarto.yml`. Keep it that way.

---

## Appendix: phrasing, before → after

| Before | After | Why |
|---|---|---|
| "The goal is narrow, though." | "Importantly, …" | odd framing |
| "This post describes the baseline we use instead." | "To fix this, we built a new baseline." | claim the fix |
| "None of this is new on its own." | "Asymmetric fitting like this is common wherever a smooth background sits under one-sided signals, such as continuum fitting of astronomical spectra and baseline correction in spectroscopy [@mazet2005]." | context, not self-deprecation |
| "Visual QC drove the development." | "In my opinion, visual QC is the most important groundwork for developing a protocol like this." | too dry |
| "It is also easy to imagine how this could affect analyses of …" | "Analyses of … are likely affected as well." | professional tone |
| "jGCaMP8s is sensitive, and its decay is still slow compared with these firing intervals." | Explain the real trade-off: even the best indicators decay slowly, and faster kinetics need higher frame rates, which cost neuron count or SNR. | wrong logic |
| "…the asymmetric fit, which Johannes designed for this protocol" | (removed) | the Contributors list covers roles |
| "We have only started on pan-neuronal data; a systematic comparison … is still to do." | (removed) | unnecessary hedge |
