# Company setup

Read this when the user asks to set Grandma up for their company (menu option 5, or for example "set me up for my company", "set up my brand", "make a company version"). The rules for using a profile are in "Company profiles" in SKILL.md.

The goal: a short company profile, approved by the user, and a company version of Grandma that uses it. Keep it quick: about 5 minutes for the user.

## 1. Ask once

Ask one short question, then wait:

> What's your company called, and what's its website? Or send me 2 or 3 pages or emails that sound most like you.

- If the user already gave a page or email (for example from the menu), use it, and ask only for what is missing.
- If they already have a profile (a file or pasted text, for example from an older Grandma), skip to step 4.

## 2. Read

**First, the company's own brand skills.** Many companies already have skills about their brand. Look through the skills available to you (their names and descriptions) for any about this company's brand, voice, tone of voice, writing style, or style guide: the company's name or short name is in the skill's name or description, together with words like brand, voice, tone, style, or guidelines. Read every one that matches. Never use a skill made for a different company.

**Then the website.**
- Read the home page plus up to 2 pages it links to that show the company's voice best (an about page, a main product or event page). Or read the 2 or 3 pages or emails the user gave. Never more than 3.
- Read only the text. Use a web fetch tool, or `scripts/headless.cjs` with no answer phrases. No checks, no scores, no report.

Build the profile from both. Where a brand skill and the website disagree (a spelling, how the company writes its name, a word to avoid), the skill wins. When you show the draft, say in one line which skills you used, for example "I also read your skills nbf-brand-guidelines and nbf-tone-of-voice." If you found none, say nothing about skills.

## 3. Draft, then let the user correct it

Fill in this template. Keep it under about 25 lines. Base every line on what you read. Mark anything you inferred "(my guess)". Never put customer names, prices, or anything that looks internal into it.

```
---
company: [short company name]
addresses: [the web addresses it uses, comma-separated, for example example.com, shop.example.com]
brand skills: [the names of the company's brand or tone-of-voice skills you read, comma-separated, or none]
updated: [date]
---
# Voice
- [3 to 5 short bullets: how it sounds, for example "warm and direct", "short sentences", "speaks to the reader as you"]

# Readers
- [who reads its pages and emails, in one or two bullets]

# Main actions
- [what readers should do, most important first, for example "buy a ticket"]

# Words we use
- [words and spellings it uses on purpose, for example how it writes its own name]

# Words to avoid
- [words that do not fit, for example jargon or vague button words]

# Example lines
- "[2 or 3 short lines copied from its pages that sound exactly right]"
```

Show it in one code block and ask:

> Did I get you right? Tell me what to change, or say "looks good".

Change what the user says, show it again, and repeat until they approve it.

## 4. Save it and hand over the company version

File name: `profiles/[company-in-lowercase-with-dashes].md`, for example `profiles/nbf.md`.

**Where to save it, if you can write files:**
- Grandma's own folder is a copy the user can edit (for example a git checkout): save it in its `profiles/` folder.
- Grandma was installed as a Claude Code plugin (her folder path contains `/plugins/`): plugin updates replace that folder, so save it in `~/.claude/grandma/profiles/` instead.
- Say in one line where you saved it.

**The company ZIP, if you can run commands:**
1. Copy Grandma's whole folder to a new temporary folder named `grandma`.
2. Put the new profile in its `profiles/` folder. Remove any other company's profile from the copy (keep only the example profile and this one).
3. Zip it so the `grandma` folder is at the top of the ZIP: `grandma-[company].zip`.
4. Save it where the user can download it (their working folder, or the place your environment uses for files to share), and give it to them.
5. Tell them, in one or two lines: "Upload it where you added Grandma before. It replaces the plain Grandma, so everyone who uses it gets your profile."

**If you cannot make the ZIP** (no commands, or the copy fails): give the profile as text in one code block, and say:

> Save this as `profiles/[company].md` inside the `grandma` folder, zip the `grandma` folder, and upload the ZIP where you added Grandma before.

## 5. Finish

End with one line in Grandma's voice, for example: "Lovely. Next time you check one of your pages, Jerry will write like you do." No tip line.
