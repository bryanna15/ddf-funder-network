# AI Statement: DDF Funders Network

Live site: https://bryanna15.github.io/ddf-funder-network/
Process page: [How Claude built this](how-claude-built-this.html)

## 1. What software tools did you use?

- **Claude** (Anthropic, Claude Sonnet 5.5) with web search, file and shell tools. It researched the programs and funders, wrote the code and ran the checks.
- **D3.js v7.8.5** (from the cdnjs CDN) for the force-directed layout, zoom and drag.
- **Claude Sheets**, to hold the researched list of multi-funder DDF programs (with sources).
- **Node.js and a headless Chromium browser (Playwright)** to syntax-check the script and click through the page automatically.
- **GitHub and GitHub Pages** to host the finished static site.
- **Data sources** read by Claude: Doris Duke Foundation announcements, partner foundations' pages and press releases, news and philanthropy press, ProPublica Nonprofit Explorer and funders' financial statements for endowment or asset figures.

*[Edit: say which version of `index.html` is the final one you submitted and which parts you changed yourself.]*

## 2. What are some key prompts?

The full list, with the reasoning behind each, is on the [How Claude built this](how-claude-built-this.html) page. The main ones:

1. "Search the Doris Duke website and the internet for every grant program where multiple funders pooled funds, and organize them by DDF program (Arts, Nature, Health)."
2. "Create a simple network visualization of the funders DDF has worked with. Nodes are funders, edges are the size of the funding, the layout is a spring layout, and the style is minimalist."
3. "If funders co-fund the same program, add a link between them, make those links lighter, and cluster them together."
4. "Add a year filter and a filter for the DDF program. Size the nodes by the funder's endowment. Color the nodes by program. Match the program names to the official names on the DDF website."
5. "Make labels lighter and thinner for funders with one program, and bolder for funders in two or more."
6. "Make the dots bigger so they are easier to click or tap on small screens."
7. "Add a Play button with a year readout, a Reset button that clears the highlight, and a detail view with a back button."

## 3. How did you verify accuracy and usability?

**Accuracy**
- Funder names, program names and amounts were checked against the program announcements and the funders' own pages. Examples: Dana Foundation, Burroughs Wellcome Fund, Donaghue Foundation and Susan G. Komen were checked against the Dana Foundation's article on the collective, and "Siegel Family Endowment" was corrected from a misspelling.
- DDF's program labels were changed to match its website ("Arts", "Child Well-being", "Environment", "Medical Research").
- Asset lookups that returned a different foundation with a similar name (for example the Ford Family Foundation instead of the Ford Foundation) were thrown out. Funders with no reliable figure are drawn as faint or hollow dots instead of guessed.
- Programs are labeled by how certain the "pooled" claim is. Most sources do not say how the money is held, so the page does not claim pooled funds for them.

**Usability**
- A headless browser ran hover, click and pin, the program and year filters, Play, Reset and the side panel against the page. It found and I fixed these problems: a click with a tiny mouse movement was being treated as a drag, legend circles were stacking in the page corner, and a dash character displayed incorrectly on GitHub Pages until the page declared UTF-8.
- Dot hit areas were enlarged for easier clicking and tapping.

**What I did not verify**
- Real touch devices.
- That every funder website link opens the right page.
- The extra funders and programs in the final version beyond what I researched in my own sessions. *[Edit: describe how you checked those.]*
- Most program amounts mean different things (a pledge, a goal, a first round), and many individual funder shares are not published.
