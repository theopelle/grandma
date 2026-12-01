# Company setup

Read this when the user asks to set Grandma up for their company (menu option 5, or for example "set me up for my company", "set up my brand", "make a company version"). The rules for using a profile are in "Company profiles" in SKILL.md.

The goal: a short company profile, approved by the user, handed over as a small profile skill that Grandma finds by herself. Keep it quick: about 5 minutes for the user.

## 1. Ask once

Ask one short question, then wait:

> What's your company called, and what's its website? Or send me 2 or 3 pages or emails that sound most like you.

- If the user already gave a page or email (for example from the menu), use it, and ask only for what is missing.
- If they already have a profile (a file or pasted text, for example from an older Grandma), skip to step 4.
- If they want to change an existing profile, show it, make the changes they ask for, and go to step 4.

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

## 4. Hand over the profile skill

The profile becomes its own small skill, separate from Grandma. Grandma finds it by herself (see "Company profiles" in SKILL.md), so the company uploads it once, everyone who has Grandma uses it, and Grandma's own updates never touch it.

**Name:** `[company-in-lowercase-with-dashes]-grandma-profile`, for example `nbf-grandma-profile`: lowercase letters, numbers, and dashes only.
- **Adding a client:** if a profile skill is already available (for example an agency adding its next client), keep its name. Copy all of its profiles into the new version, then add the new one, and add the new client's name and web addresses to the description. Uploading it replaces the old version.
- **An agency starting fresh** (the user says they set Grandma up for clients): name it after the agency, and ask its name once if you don't know it.

**The skill is one file, `SKILL.md`:**

```
---
name: [name]-grandma-profile
description: "Grandma company profiles for [company or agency] ([its web addresses]). Read by the Grandma skill when it checks or rewrites these pages and emails. Not a skill to use on its own."
---
# Grandma company profiles: [company or agency]

The Grandma skill reads this file. Each "## Profile" section is one company or client.

## Profile: [company]
[the approved profile: the lines between the --- marks, then Voice, Readers, Main actions, Words we use, Words to avoid, and Example lines]
```

Keep the description in double quotes, with no double quotes or angle brackets inside it. For several clients, add one "## Profile: [client]" section per client, in the same file. If you can, check the folder with the skill-creator's `quick_validate.py` before handing it over.

**Make it:**
- **If you can run commands:** make a folder named after the skill, with `SKILL.md` in it, and zip it so the folder is at the top of the ZIP: `[name]-grandma-profile.zip`. Save it where the user can download it, and give it to them. In Claude Code, also install it for the user by copying the folder to `~/.claude/skills/`.
- **If you cannot make the ZIP:** give the whole `SKILL.md` in one code block.

**Then show the user these steps**, numbered, in their language, with the real names filled in. Keep the menu names exactly as written here (Claude's menus as of December 2026):

1. **Download** `[name]-grandma-profile.zip`. (No ZIP? Copy the text above into a file named `SKILL.md`, put it in a folder named `[name]-grandma-profile`, and zip that folder.)
2. **Upload it as a skill, next to Grandma.**
   - Just for you: **Customize › Skills**, then **+ › Create skill › Upload a skill**, and choose the ZIP.
   - For your whole team (Team or Enterprise plans): ask an owner of your Claude organization to go to **Organization settings › Plugins & skills › Add › Upload a skill** once. Everyone gets it.
3. **Start a new conversation.**
4. **Check that it works:** ask me to check one of [company]'s pages. Under the title, you should see "Profile: [company]".
5. **To change it or add a client later,** ask me ("change our profile", "add a client"), then upload the new ZIP the same way: it replaces the old one. Keep the plain Grandma: her updates never touch your profile.

In Claude Code, replace steps 1 to 3 with one line: "I've installed it for you, so it works from your next conversation. The ZIP is for sharing it with your team." Then give steps 4 and 5.

## 5. Finish

End with one line in Grandma's voice, for example: "Lovely. Next time you check one of your pages, Jerry will write like you do." No tip line.
