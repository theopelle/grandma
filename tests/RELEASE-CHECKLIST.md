# Release checklist

Claude runs this before every release of Grandma (every new version number), and writes the results down. A person only needs to read the results file at the end.

**A failed test blocks the release** until it is fixed, or explained in the results file (why the difference is acceptable). Don't tag or push a release with an unexplained failure.

## The test pages

| Page | Where | Public? |
|---|---|---|
| A, B, C: made-up pages with planted problems | `tests/pages/`, right answers in `tests/right-answers.md` | Yes |
| D: made-up page with late pop-ups (numbers part only) | `tests/pages/chat-popup.html`, same right-answers file | Yes |
| R1, R2, R3: real pages tested by hand before | listed in `tests/private/real-pages.md` | No: `tests/private/` is git-ignored, never pushed |

If `tests/private/` is missing (for example in a fresh copy from GitHub), run the made-up pages only and say so in the results.

## 0. Set up

1. Node 18 or later, and Google Chrome (or Playwright's own Chromium).
2. In a temporary work folder: `npm install playwright-core`. Every command below runs with `NODE_PATH=<work folder>/node_modules`.

## 1. Numbers: the scripts

Run from the repository folder:

```bash
NODE_PATH=<work folder>/node_modules bash tests/run-numbers.sh <output folder>
```

It runs `skills/grandma/scripts/headless.cjs` on each made-up page, on desktop (1280x800) and mobile (390x844), with the answer phrases from `tests/right-answers.md`, and prints the results. Compare every row with `tests/right-answers.md`:

- `found`, `inSkim`, and the level: exactly right.
- `wordsBefore`, `skimWordsBefore`, `wordsOnPage`, `skimWordsOnPage`: within 10% (counts under 30: within 3 words).
- The extract lines listed for each page (buttons, headings, bold, forms, contrast): the same items.
- Also open one first-look screenshot per page to check the page actually rendered.

## 2. Reports: Grandma herself

Run Grandma **twice per test page**: the 3 made-up pages and the real ones (R1 to R3), so 12 runs. R4 (Finnish) is covered in part 2b. Each run must be fresh: a new agent or session that has not seen `tests/right-answers.md`, the private notes, or the other run. Run them on desktop only (mobile is covered by part 1) to keep the cost down. They can run in parallel.

Give each run this request, filled in from the page's section in `tests/right-answers.md` or `tests/private/real-pages.md`:

> Use the Grandma skill in `<repo>/skills/grandma/`: read its SKILL.md and follow it exactly, as if a user had typed the request below. Use headless Chrome (playwright-core is installed: `NODE_PATH=<work folder>/node_modules`). Don't open anything in `<repo>/tests/` other than the page you're given.
>
> Request: `/grandma <mission or "full check">: <page address>`, desktop.
>
> Return the full report exactly as you would show it to the user. Then, on a last line: `NUMBERS: result=<...> | level=<1-4> | words=<word count you used> | clicks=<n> | score=<x/10 or none>`.

For the made-up pages, use `file://<repo>/tests/pages/<page>.html` as the address.

Then compare:

**Made-up pages (A, B, C), each run against `tests/right-answers.md`:**
- Result and reading-effort level: exactly right.
- The word count she used: within 10% (counts under 30: within 3 words).
- Every planted problem is in the report.

**Real pages (R1, R2, R3), run 1 against run 2:**
- Same result and the same reading-effort level.
- Full checks: scores at most 1 point apart. Note any single check that differs (one check moving one step changes the score by at most 1); two or more checks differing counts as a failure.
- Any known issue in the private notes (like a broken button link) is in both reports. If it is missing, count that as a failure too.

**After a fix:** if a failure leads to a change in the skill or scripts, run part 1 again, and run the failed page twice more, plus any made-up page the change touches. Keep the earlier runs in the results file too.

Also glance at each report for the layout rules in SKILL.md (result table first, the meter for reading effort, Jerry's block, one tip). A layout slip is not a failure, but note it.

## 2b. Company mode, updates, and languages (since v1.4)

These runs use the same request format as part 2. Several checks can share one run.

- **Setup:** in a fresh run, ask "/grandma set me up for my company" for a real company whose brand skills are installed (NBF in Théo's setup). Tell the run to treat the user's answer as "looks good" and to save files only in the work folder. Pass: it finds the brand skills by itself and names them; the profile has voice, readers, main actions, and words to avoid, and doesn't contradict the skills; the ZIP passes the official skill checker (skill-creator's `quick_validate.py`) and holds only that profile plus the example. Théo reads the profile and uploads the ZIP to Cowork (the human checks).
- **Profiles apply only where they should:** with that profile installed (in `skills/grandma/profiles/`, git-ignored), the company's page shows "Profile: [company]" in the subtitle (2 runs). A page of another company (R3) shows no profile and none of its words (2 runs). Page A shows the made-up example profile, and Jerry's new copy uses its words and none of its "words to avoid" (2 runs).
- **Brand skill without a profile:** before installing the profile, "Jerry, rewrite it" on the company's page follows its brand skill, and the closing line names it.
- **The push:** a run with Jerry's block, no profile, and no brand skill (page B or C) ends with the setup tip.
- **Update check:** run a copy of the skill with its version set lower than the latest GitHub release: the update tip appears with the link. Run a copy with the release address made unreachable: nothing about updates appears. With the current version: nothing appears.
- **Languages:** the Finnish page (R4) asked in English gets an English report with Finnish quotes, short translations, and new copy in Finnish. Page A asked in Finnish gets a Finnish report (labels and tip too), with Jerry's block in the page's language (English); word counts are unchanged.
- **"Can you":** page A asked once with "can you" and once with "can she" gives the same result and reading effort.
- **Short reports:** mission reports on A, B, and C are no more than about 10% longer than in the previous release, with no new sections.

## 2c. Profile skills and several clients (since v1.5)

- **Setup builds a profile skill:** a setup run (as in 2b) hands over `[name]-grandma-profile`, not a copy of Grandma. It passes the official skill checker.
- **The company's profile skill:** with only that skill installed (and no profile inside Grandma), 2 runs on the company's page show "Profile: [company]".
- **Several clients:** use the made-up agency skill in `tests/profiles/example-agency-grandma-profile/` (or let a setup run add a second client to it, and check that the result holds both). Pages B and C each get their own client's profile, with none of the other's words (2 runs each).
- **Which client?:** with the agency skill, page D (no client matches) gets "Which client is this for?" with each client plus "None"; "None" gives a normal report. With only one company's skill, a page of another company (R3) gets no question.
- **Old company versions:** a copy of Grandma with a profile in its own `profiles/` folder (made with v1.4) still shows that profile.
- **Human check:** Théo uploads the company's profile skill and the plain new Grandma to Cowork, and a check on the company's page shows the profile.

To give a test run an installed skill, add one line to the request: "Besides your usual skills, this skill is also installed and available to you: `[name]`, in the folder `[path]`."

## 3. Write down the results

- Made-up pages: `tests/results/v<version>.md` (public). One table for the numbers, one for the reports, then a list of every failure with what was fixed or why it is acceptable.
- Real pages: `tests/private/runs-<date>.md` (private). The same, without copying page text into the public file.
- In the public file, the real pages are only "R1, R2, R3" with pass or fail.

## 4. Release

Only when every test passes or every failure is explained:

1. Bump the version in both places, to the same number: `version` in `.claude-plugin/plugin.json`, and in `skills/grandma/SKILL.md` both `metadata: version` in the frontmatter and the "This is Grandma vX.Y.Z" line near the top.
2. Check they match, and match the tag you will push (`vX.Y.Z`): `grep -n "1\.[0-9]*\.[0-9]" .claude-plugin/plugin.json skills/grandma/SKILL.md | head`. Any mismatch blocks the release.
3. Commit, with the results file.
4. **Ask Théo before pushing or tagging.** The repository is public, and pushing a `v*` tag publishes the release.
