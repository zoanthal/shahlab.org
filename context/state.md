# shahlab.org - Project State

## Last Updated: 2026-09-25

### 2026-09-25 Publications update
- Smooth embeddings paper (O'Reilly-Shah & Selvitella) converted from arXiv preprint to published: Journal of Computational Neuroscience 2026;54(3):423-458, doi 10.1007/s10827-026-00951-8, PMID 42599379 (verified via Crossref). Updated in publications.yaml (journal/volume/pages/doi/pmid, dropped type: preprint, kept philpapers ORESEI link which renders "Preprint") and in consciousness-science.md (Mathematical Foundations section + reference list).
- Added new 2026 paper: Jones IA, Li R, Wier J, O'Reilly-Shah V, Heckmann N, ten Berg M, Dieleman S. Preoperative inflammatory biomarkers identify dexamethasone responders in cardiac surgery: a post hoc analysis of the DECS trial. Anesth Analg 2026, doi 10.1213/ane.0000000000008357, PMID 42785343 (verified via Crossref). Tagged "Clinical Anesthesia".
- Mudumbai LLM paper (PMID 42133097) and Caveats (PMID 42311779) from the same pasted list were already present; no changes.
- Hugo build clean; both new cards verified in rendered public/publications/index.html.

## Last Updated: 2026-07-02

### 2026-07-02 Publications topic filters
- Added shareable topic-cluster filtering to the Publications page alongside the existing year filter.
- Every entry in `data/publications.yaml` now carries a `tags:` list. Cluster vocabulary (7): "Consciousness Science", "MPOG", "AI & Informatics", "Pediatric Anesthesia", "Global & Public Health", "Clinical Anesthesia", "Ion Channel Biophysics". Multi-tag allowed.
- Template `themes/shahlab/layouts/publications/list.html` tallies tag frequency and renders topic buttons dynamically (ordered by count, with counts shown); each card gets `data-year` + `data-topics` (urlize slugs) and visible clickable tag chips.
- JS `themes/shahlab/static/js/main.js` rewritten: combinable topic AND year filters, per-card show/hide, empties year-group headers, empty-state message, URL query sync (?topic=slug&year=YYYY) via history.replaceState, and a clear (×) control that appears when a filter is active. Tag chips reuse the same delegated handler.
- CSS `themes/shahlab/static/css/main.css`: added `.publication-filters`, `.filter-label`, `.filter-count`, `.filter-clear`, `.pub-tags`/`.pub-tag`, `.pub-link-ssrn`, `.pub-empty`.
- Verified: Hugo build clean; headless simulation of the filter decision against 79 rendered cards (topic counts match buttons; combined + empty combos correct; no card missing tags). Browser extension was not connected, so no live click test.
- Also added earlier this session: Temporal Structure preprint (SSRN+PhilPapers), Neural Manifolds preprint, PubMed links for Caveats (42311779) and El-Khatib (42231507), and fixed the smooth embeddings link to philpapers/ORESEI.
- Commit d0a8036 pushed to main.

## Last Updated: 2026-07-01

### 2026-07-01 Publications update
- Preprint label logic switched to host-based detection (any link containing rxiv/ssrn/philarchive/philpapers/osf.io renders "Preprint"; journal-hosted OA like NDPLS societyforchaostheory stays "Open Access"). Logic in `themes/shahlab/layouts/publications/list.html`.
- Added the "Temporal Structure Contains Geometric Structure: From Takens' Theorem to Structuralist Quality Spaces" 2026 preprint (SSRN abstract_id=6491118, PhilPapers ORETSC-3) to publications.yaml and the consciousness page.
- Added `ssrn:` field support to the publications template (renders an "SSRN" link).
- Fixed broken smooth embeddings preprint link: philarchive.org/rec/ORESEC -> philpapers.org/rec/ORESEI (publications.yaml + consciousness-science.md).
- Commit 4caf4e4 pushed to main.

## Last Updated: 2026-06-16

### 2026-06-16 Publications update
- Preprint links now labeled "Preprint" instead of "Open Access". Template logic in `themes/shahlab/layouts/publications/list.html` keys off `type: preprint`; consciousness-science.md preprint links (CDM, smooth embeddings, Chinese Rooms) updated by hand.
- Published-paper open-access copies (JCS, NDPLS) keep the "Open Access" label.
- Caveats paper updated from bioRxiv preprint to published: Neuroscience of Consciousness 2026;2026(1):niag027, doi 10.1093/nc/niag027 (verified via Crossref/OUP). Updated in both publications.yaml and consciousness-science.md.
- Added two 2026 journal articles (verified via Crossref): El-Khatib et al., intraoperative mechanical power and PPCs (J Anesth Analg Crit Care, doi 10.1186/s44158-026-00423-6); Mudumbai et al., LLMs for semantic interoperability (J Med Syst 2026;50, PMID 42133097, doi 10.1007/s10916-026-02404-2).
- Steck phosphate/lactic-acidosis paper was already present; not duplicated.

## Last Updated: 2026-04-07

## Status: Live (pending DNS propagation)

### What Was Built
- Hugo static site with custom "shahlab" theme (navy/teal academic design)
- 21 pages: homepage, 5 research areas, publications, software, collaborators, news
- 75 publications from Google Scholar + CV in data/publications.yaml
- Photos: headshot.jpg, vikas_dangerboy.jpg in static/img/
- GitHub Actions auto-deploy workflow on push to main

### Repos
- **zoanthal/shahlab.org** - Main Hugo site, deploys via GitHub Actions
- **zoanthal/orslab.org** - Redirect repo (meta-refresh to shahlab.org)

### DNS Status (as of 2026-04-07 evening)
- shahlab.org: A records changed at eNom from Google IPs to GitHub Pages IPs. Waiting for propagation.
- orslab.org: A records set at GoDaddy to GitHub Pages IPs. Brand new domain, waiting for propagation.
- Both have GitHub Pages enabled with custom domains configured.
- MX records for shahlab.org Google Workspace email are untouched.

### Content Tone
- First person, direct, professorial. Not blog-casual, not corporate.
- Consciousness science and perioperative data science are the two main research programs.
- No em dashes anywhere. Short sentences. No hedging or throat clearing.

### Key Decisions Made
- "O'Reilly-Shah Lab" branding (not "Shah Lab")
- Custom Hugo theme rather than HugoBlox (simpler, fully owned)
- No abstracts section on publications page (link to Google Scholar instead)
- Collaborators page has Active/Former sections for both collaborators and mentees
- Monica Vavilala removed from collaborators
- Craig Jabaley, Philip Chung (now at Stanford), Andrew Walters moved to Former
- Ian Jones added as active mentee

### Config Details
- hugo.toml: email voreill@uw.edu, GitHub zoanthal, Scholar ID 1iS-kdwAAAAJ
- Google Fonts: Inter + JetBrains Mono
- Color scheme: navy #1a1a2e, teal #16a085

### To Do
- Verify DNS propagation for both domains
- Verify HTTPS certificates auto-provision
- Review site content in browser once live
- Consider adding GoatCounter analytics
- Add more photos if desired
- Update Google Scholar ID link in footer template (currently uses config param)
