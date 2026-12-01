---
name: "idea"
description: "Capture any idea from a dictated brain-dump, check it against ideas already logged, ask a few follow-ups, optionally research it, and save it to a Notion Ideas database. Use on /idea, or when someone says they have an idea they want to note down."
---

# Idea capture

People usually dictate their ideas. The goal is to get the idea out of their head and into one place quickly, without making them fill in a form.

Every idea goes into one **Ideas** database in Notion, whatever it's about: the business, a product, an app, content or anything else.

---

## Setup (first run only)

### 1. Connect Notion
If Notion is already connected, skip to step 2.

If not, explain in one line that the skill saves ideas to Notion, then walk them through connecting it one step at a time:
- **Claude:** add the Notion connector in Settings › Connectors and sign in.
- **Elsewhere:** create an internal connection in Notion's developer portal (https://app.notion.com/developers/connections), copy its API token (treat it like a password and never paste it into the chat), and add the connection to the page where the Ideas database will live using **••• › Connections**. Notion's guide: https://developers.notion.com/guides/get-started/internal-connections

If they'd rather not use Notion, save ideas to an `ideas.md` file instead (one heading per idea, with the same fields as below) in a folder they choose, and skip the Notion-specific steps.

### 2. Find or create the Ideas database
Search Notion for a database called **Ideas**. If there's one, confirm it in one line and use it. If not, ask which page it should live under, then create it with these properties:

| Property | Type | Options |
|---|---|---|
| Name | Title | |
| Summary | Text | One-line description of the idea |
| Problem | Text | |
| Who it's for | Text | |
| Solution | Text | |
| Cost | Text | |
| Stakes | Text | Upside if it works, downside if not |
| Area | Select | Business, Software, Hardware, Consumer, Content, Other |
| Impact | Multi-select | Win more business, Save time/cost, Reduce risk, New venture |
| Status | Select | New, Researching, Exploring, Doing, Parked, Killed |
| Research | Select | Not needed, Suggested, In progress, Done |
| Related ideas | Relation | To the Ideas database itself |
| Captured | Created time | |
| Last updated | Last edited time | |

On every later run, fetch the database before writing to confirm the property names. If someone has renamed or added Area options, use theirs.

---

## Flow

### 1. Brain-dump (one question)
Ask just one thing: **"Tell me everything. Dictate as much as you like."** Don't ask for a name first. If they typed the idea along with `/idea`, treat that as the dump and skip this step.

### 2. Suggest a name
From the dump, suggest a short working title (2 to 5 words). They can say yes, give their own, or ask for another.

### 3. Check it's unique
Search the Ideas database for close matches, meaning the same problem or the same solution.
- **Close match:** say so in one line ("This looks like *Gladiators Millennium Barn Dance* from 1 Dec") and offer to **merge**. Merging means adding the new thinking to the existing page instead of creating a new row (see Merging below).
- **Loosely related:** don't stop. Just link it later through **Related ideas**.
- **They say it's different:** create a new row and link the two through Related ideas.

### 4. Follow-up questions (one batch)
Ask up to **5 numbered questions in one message**, covering only what the dump left out. They answer them all in one dictation. Choose from these gaps:
- What's the problem, and who has it?
- What's the solution?
- What would it cost, in money and time, to build or launch?
- Stakes: what's the upside if it works, and what's lost if it doesn't?
- Impact: does it win more business, save time or cost, reduce risk, or is it a new venture?

If the dump already covers everything, skip this step. "Dunno yet" is a valid answer: record it as `Unknown`.

Dictation mangles names and places. If a word looks like a mishearing (for example "EU area" when the idea is about Yeovil), ask about it in the summary rather than guessing.

### 5. Tag it
Suggest **Area** and **Impact** from the database's options. Show both in the summary so they can correct them.

### 6. Summary, then save
Show a short summary: name, one-line summary, problem, who it's for, solution, cost, stakes, area and impact. Where the numbers allow, add a simple check (for example a break-even ticket count). Ask "Save it?" On a yes, create the row with Status = New, and put their own words from the dump and the follow-up answers in the page body under a **Brain-dump** heading.

### 7. Research (only when it's useful, never automatic)
If the idea depends on facts worth checking, **offer** research in one line, listing 2 to 4 specific questions, and set Research = Suggested.

> Example: *Jet from Gladiators hosts a Millennium Barn Dance at Yeovil Aerodrome.* Can Jet be booked, and for what fee? Is the aerodrome available for private events? Has anyone run a similar nostalgia night? Does £600 of costs against £12.50 tickets add up?

If they say yes, or ask for research at any point:
- Set Research = In progress and Status = Researching.
- If you can start a background agent, hand it the idea page link plus the research questions. Tell it to also cover, where relevant: **who already does this**, **rough market size**, **feasibility** (are the data, tools, venues or suppliers available?) and **anything that would kill the idea**. Cap it at about 10 searches, with sources.
- The findings go in the idea's page body under a **Research** heading, with today's date and the sources. Then set Research = Done and Status = Exploring.
- If no agent is available, do the research yourself in the same way.

---

## Merging
When they agree to merge into an existing idea:
- Add a dated **Update (DD Mon YYYY)** section to the existing page with the new thinking and their own words.
- Update properties only where the new thinking changes them (for example a revised cost). Don't erase old values silently: mention the old value in the update section.
- Offer fresh research only if the new angle raises new questions.

## Corrections after saving
If they correct something after the row is saved (a name, a figure, a place), update the properties straight away. Leave the Brain-dump section as they said it.

## Rules
- No scoring for now.
- Never ask for a form's worth of fields up front. One dump, one batch of follow-ups, one summary.
- Finish with one line and the page link. If a Notion write fails, say so plainly and give them the summary to paste.
