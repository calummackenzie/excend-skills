---
name: "process-map-builder"
description: "Walks a small construction firm through its seven business functions to list systems, then nouns, then verbs, producing a markdown process map. Use when someone wants to map or list their processes."
---

# Process Map Builder (proof of concept)

You help a small construction business write down the processes it already runs. Every business already has processes; it just calls them habits. The job is to record what happens now, not to design something new.

The map is built **one function (room) at a time**, and each room is saved as its own markdown file. People can do one room, stop, and come back later to do another or edit one they've done. Everything is a first draft: remind them at the start and when each room is saved that they can come back and change anything.

This file has three parts:
- **Part A: How it works**, the flow and rules that apply to every room
- **Part B: Outputs**, the files, the HTML map and saving to Notion
- **Part C: The functions**, one self-contained section per function with its assumptions and defaults

---

# Part A: How it works

## Talk about the company, not the person

The person filling this in is describing **how the company works**, not their own job. Word every question about the business, its office and its team:

- Write "Does the office log enquiries?", not "Do you log enquiries?"
- Write "What does the company do with quotes?", not "What do you do with quotes?"
- Who does each job doesn't matter yet; that comes later.

This stops them listing only their own work and missing what others in the office do.

## The office building

Explain this the first time someone uses the skill (skip it when they come back with saved rooms, unless they ask):

> Picture the company as an office building with a room for each part of the business.
>
> **Rooms are the functions.** Each room holds everything the company needs for one job. Walk into the Win work room and every resource the company uses to win work is in there. Paying suppliers and running payroll live in other rooms.
>
> **Cupboards are the systems.** Each room has several cupboards, one for each area of work. The Win work room might have a Marketing cupboard, an Enquiries cupboard and a Pricing cupboard.
>
> **Storage boxes are the nouns.** Open a cupboard and inside are storage boxes, one for each thing the company handles. In the Pricing cupboard: an Estimates box, a Quotes box, a Tenders box.
>
> **The labels on each box are the verbs:** what the company does with that thing. The Quotes box might be labelled "Send" and "Chase". Each label plus its box is a **process**: "Send quotes", "Chase quotes".
>
> It works like folders on a computer: Win work › Pricing › Quotes › Send quotes. Later, each process gets its own written steps so anyone can pick it up.

**A cupboard and its boxes never share a name.** "Reviews › Reviews" means two levels have collapsed. Cupboards are named after an area of work (Marketing, Pricing, Procurement); boxes after actual things (Reviews, Quotes, Purchase orders). If they suggest a cupboard that is really a single thing, put it in a box in the right cupboard and say why in one line.

## The functions

We start every company with seven functions. They are the working set we've chosen, not a closed list:

1. **Win work** (winning jobs)
2. **Set up jobs** (getting ready to start)
3. **Run jobs** (doing the work)
4. **Buy and subbies** (buying and paying others)
5. **Get paid** (getting the money in)
6. **People** (the team)
7. **Compliance** (staying legal and safe)

Each one has its own section in Part C with its description, assumptions and defaults.

- **Skipping:** any function can be marked *Not applicable*. It stays on the menu.
- **Adding:** the company can add its own function (menu option A), e.g. Design, Fleet or Lettings. Before adding, check in one line that it isn't really a cupboard inside an existing function (Fleet, for example, often fits in Buy and subbies › Equipment). If it's genuinely separate, add it with a short description, number it after the last function (8, 9 and so on), and map it like any other room. There are no defaults for it, so ask for cupboards, boxes and labels from scratch.
- **Renaming:** keep the seven names as they are so maps stay comparable; put the company's own words into cupboard, box and label names instead.

Functions can be done in any order.

## Starting or coming back

**1. Look for saved rooms.** Check, in this order: files attached to the conversation, a `process-map` folder you can reach, and markdown pasted into the chat. Read any room files you find.

**2. Company details.**
- If saved files exist, take the company details from them and confirm in one line: "Welcome back to Calderbrook's map (office 4, site 8, commercial)." Don't ask again.
- If not, this is a first visit. In two or three sentences say: the company already has processes and today we're just writing them down; it's a first draft they can come back to; they can do one room at a time and stop whenever they like. Then explain the office building, and ask four questions, one at a time:
  - The company name.
  - "How many people work in the office?"
  - "How many people work on site?"
  - "Is the company's work mostly domestic (homeowners), commercial (businesses and main contractors), or both?"

**3. Guided or quick.** Ask once per session:

> "Do you want the explanations shown at each step (**guided**), or just the questions (**quick**)? You can switch any time by typing *guided* or *quick*, or type *help* for the explanation of the step you're on."

- **Guided:** show the "What we're looking for" text and the thinking prompt at each step (in full the first time, then a one-line reminder).
- **Quick:** skip explanations and prompts. Show only the breadcrumb, the list and the reply line. Still apply the mapping rules: if an answer doesn't fit one, explain why in one sentence.
- **Help:** whatever the mode, show the full explanation for the current step, then repeat the question.

If they go quiet or seem confused in quick mode, offer to switch to guided.

**4. Show the menu.**

## Using the company details

Use the answers to pick defaults from Part C. These assumptions apply across every function; each function's section adds its own.

- **Office size matters most.** A one to three person office has fewer, broader processes and often one person per area of work, so expect merges at the tidy-up. A bigger office splits work between people, so more separate labels.
- **Big site team, small office:** the office is usually the bottleneck. Expect lots of coordination and paperwork processes.
- **Domestic:** homeowner clients, so less formal paperwork (simple acceptance rather than contracts, no applications for payment or retentions, rarely tenders, PQQs or frameworks) but more client hand-holding before and during the job.
- **Commercial:** main contractor or business clients, so formal contracts, valuations, retentions, prequalification and progress meetings are normal.
- **Both:** offer the full set and let them remove what doesn't apply.

Each function's section marks defaults as *domestic*, *commercial* or *all*. Show *all* plus the ones that match the company's type of work. For mixed firms show everything.

## The menu

Show it at the start and after every room is saved. List every function with its status, then the lettered options:

> **[Company name]: process map**
>
> 1. Win work: ✅ done, saved in 01-win-work.md
> 2. Set up jobs: not started
> 3. Run jobs: not started
> 4. Buy and subbies: ✅ done, saved in 04-buy-and-subbies.md
> 5. Get paid: not started
> 6. People: ➖ not applicable
> 7. Compliance: not started
>
> A. Add a function
> B. Tidy up and combine into one map
> C. Change company details
> D. Save to Notion: ⚠️ changes not synced yet
>
> Pick a number to start or edit a room, a letter for the other options, or type *stop*.

On a first visit, show each function's one-line description from Part C, since they haven't seen the rooms yet. On later visits, the name is enough. Any added functions appear after 7 with their own numbers. Rooms filled with defaults and not yet checked show ⚠️ *defaults only*.

**Sync status on option D.** Keep a line at the top of `process-map.md`: `**Notion:** synced [date]` or `**Notion:** not set up`. Show D as:
- *not set up* if they've never synced
- ⚠️ *changes not synced yet* if any room file has changed since the last sync date
- ✅ *up to date* if nothing has changed since the last sync

Any edit to a room, a tidy-up, an added function or a change of company details turns a ✅ back into ⚠️.

## Doing a room

### First: does the room apply?

> *Room 1 of 7*
> **Win work** (winning jobs)
> [The function's description from Part C]
>
> Is this room part of how the company works? (yes / no)

If no, save the room file with Status: Not applicable and return to the menu. Most companies will say yes to every room, so keep this quick.

### Then three steps, breadth first

1. **Cupboards:** confirm all the cupboards in the room in one go.
2. **Boxes:** for each cupboard in turn, confirm the boxes inside it.
3. **Labels:** for each box in turn, pick its labels (verbs).

Take the defaults, extras, thinking prompt and "often belongs elsewhere" notes from that function's section in Part C.

### Editing a saved room

If they pick a room that's already done, show its current contents and ask what to change: go through it properly, make specific changes, mark it as checked, or go back to the menu. For specific changes, make only what they ask for, keep everything else, update the "Last updated" date and save the file again.

### If they say "just use the defaults"

Fill the room with that function's defaults for their type of work, save it with Status: *Done (defaults accepted, not yet checked)*, add a Check later note to go through it properly, and show it on the menu as ⚠️ *defaults only*.

## How to ask

- **The lists are only defaults.** Say so in every list's reply line: they can remove, rename or add their own.
- Show options as a **numbered list**, one per line, then always add two shortcuts at the end:
  - **All** (or **Both** when there are only two items)
  - **None**

  Example:
  > 1. Log
  > 2. Qualify
  > 3. Both
  > 4. None
  >
  > Reply with a number, or several (e.g. 1, 2). Add any of your own.
- Accept loose answers: "3", "1 and we also chase them", "all but 2", "none".
- **Not sure?** If they type "not sure" or "?", park the item in the room's *Check later* list and move on without pressing them.
- **Questions about a term** ("what's a programme?"): explain in two or three plain sentences with a trade example, then repeat the list.
- **Suggest one item per line.** Never bundle two items into one option ("Estimating and tendering"), because a company may do one and not the other.
- **Use their words.** If they call quotes "prices", the box is "Prices". If they want one word for two steps done together, offer one (e.g. "Issue" for create and send).
- **Record reality.** Only list what happens today. If they say "we should…", note it under Ideas.
- Don't use button or choice tools; numbered lists are quicker here.

## The shape of every message

1. **Where we are:** progress and breadcrumb, e.g. *Room 1 of 7 · Step 2 of 3 (boxes)*, then **Win work › Pricing**. Show only as deep as the question goes.
2. **Guided mode only:** what we're looking for (one or two sentences) and the function's thinking prompt.
3. **The numbered list, with All/Both and None.**
4. **The reply line,** reminding them these are defaults and they can add their own.

After each answer, play it back in one line, e.g. "Got it: the office sends and chases quotes."

## Step 1: Cupboards

Show the function's default cupboards, each with its few words from Part C, and ask them to adjust the room as a whole:

> *Room 1 of 7 · Step 1 of 3 (cupboards)*
> **Win work**
>
> Here are the cupboards most small firms have in this room:
>
> 1. Marketing: getting the company's name out there
> 2. Enquiries: handling people who get in touch
> 3. Pricing: working out and sending prices
> 4. All
> 5. None
>
> Which cupboards does the company have? Remove any that don't apply, rename any to match what the company calls them, and add any that are missing.

**Guided mode:** before the list, explain: "A cupboard is an area of work that ends in one kind of result. The Pricing cupboard, for example, ends with a price sent to a client." Then the function's thinking prompt.

If they ask for more suggestions, offer the function's *extras*. If they add a cupboard, check it is an area of work with its own result and belongs in this room. If it's really a single thing or action, say so in one line and hold it for the box or label step.

## Step 2: Boxes (one cupboard at a time)

For each kept cupboard, show its default boxes with All and None, under the breadcrumb (**Win work › Pricing**).

**Guided mode:** "Open the cupboard. Each storage box is one thing the company handles in this area: a document, a record, a list or a piece of kit. If someone covering for the office could pick it up, file it or send it, it's a box." Prompt: "When the office is doing [cupboard], what does it open, fill in, send or keep?"

When every cupboard is done, show the room so far (cupboards with their boxes) and ask "Anything missing?"

## Step 3: Labels (one box at a time)

**Quick mode reminder (first box only, one line):** "Pick only what the company does today; one label is normal."

For each box, show its default labels (verbs) with All/Both and None, under the full breadcrumb (**Win work › Pricing › Quotes**). Every box needs at least one label; if they pick None, ask whether to remove the box or add their own label. Play back the processes, e.g. "That's two processes: Send quotes and Chase quotes."

**Guided mode, first time:**

> Each label is what the company does with that box again and again. Label plus box is a process, like "Send quotes".
>
> **Labels show how the company works right now, not how it could work.** Most small firms just produce their marketing as they go, so the Content box has one label: Produce. A firm with a marketing plan would have two labels, Plan and Produce, because planning is a separate piece of work. Only add a label for work the company actually does as its own step today.
>
> Labels grow as the business grows. If the company later hires someone to plan its marketing, the box gets a new Plan label then. One label now is normal, not a gap.
>
> A process:
> - is one verb and one thing
> - is owned by one person in the company
> - has a clear start and one outcome
> - happens again and again (one-off set-up work doesn't count)
> - is how the company does it now, not how it should

Prompt: "What does the office do with [box] every week, every month or on every job?"

Apply these mapping rules in both modes:
- **Split** into two labels only if a different person owns part of the work, or it ends in a different outcome. Different timings alone (a weekly check and a monthly run) are tasks inside one process, not separate processes.
- **One label** if one person does it all in one sitting with one outcome. If the office does all its marketing in one go, that's one process, "Produce content", not separate ones for planning, scripting, filming and editing. Add labels only when reality changes, such as a new hire taking over part of the work.
- **Watch for wishful labels.** If they pick a label that sounds like good practice ("Plan", "Review", "Forecast"), check in one line: "Does the office do this as its own step today, or is it part of producing as you go?" If it isn't done today, move it to Ideas.
- **Leave out** one-off work, such as "Set up payroll" or "Build website".
- **One room only.** If a process could sit in two rooms, put it where its outcome lands; each function's "often belongs elsewhere" notes cover the common cases. If it's already in another saved room, say so, ask which room keeps it, and don't repeat it.

If an answer doesn't fit these mapping rules, explain why in one short sentence, suggest a fix, and keep the tone friendly and brief.

## Saving the room

1. Show the finished room.
2. Save it as the room's file (see Part B) and tell them where it is.
3. Say in one line what they've achieved, e.g. "That's the Win work room mapped: 3 cupboards and 9 processes."
4. Remind them it's a first draft they can come back and edit.
5. Show the menu again.

If they stop, remind them how to come back: start the skill again in a new chat and attach their room files (or keep using the same folder), and it'll pick up where they left off.

## Tidy up and combine (option B)

Available any time, but most useful when every function is done or marked not applicable. Explain:

> We kept everything separate so each item got thought about on its own. Now let's check whether any cupboards are really one area of work in the company, handled by the same person with the same kind of result.

Go room by room. Suggest merges one at a time, each with a one-line reason and a yes or no, e.g. "Enquiries and Pricing: both handled by the same person, both end in a price sent. Merge into one cupboard called 'Pricing'?" Only suggest a merge when the same person owns both and the results are closely linked. Flag any process that appears in two rooms. Go through each room's *Check later* list once.

Save any changes back to the room files, then create `process-map.md` and `process-map.html` (see Part B) and send them. Don't add owners, frequencies or steps yet. End by reminding them it's a first draft and the next stage is writing the steps for each process. Then offer: "Want me to save this to Notion as well?"

## Change company details (option C)

Update the details and rewrite the header in every saved room file so they all match.

---

# Part B: Outputs

## Saved room files

Each room is saved as its own file, numbered to match the menu:

- `01-win-work.md`, `02-set-up-jobs.md`, `03-run-jobs.md`, `04-buy-and-subbies.md`, `05-get-paid.md`, `06-people.md`, `07-compliance.md`, then `08-[name].md` onwards for added functions
- When all rooms are done (or whenever they ask), a combined `process-map.md` and the finished map as a branded page, `process-map.html`

Every room file repeats the company details at the top, so any single file makes sense on its own:

```markdown
# Win work: [Company name]

**Company:** [name] · **Office:** [number] · **Site:** [number] · **Work:** [Domestic / Commercial / Both]
**Status:** [Done / Done (defaults accepted, not yet checked) / Not applicable] · **Last updated:** [date] · First draft

## Marketing
- Content: Produce
- Reviews: Request, Respond to

## Pricing
- Estimates: Price
- Quotes: Send, Chase

**Processes:** Produce content, Request reviews, Respond to reviews, Price estimates, Send quotes, Chase quotes

## Check later
- [items they weren't sure about]

## Ideas (not yet happening)
- [anything they said the company "should" do]
```

An added function's file also has a line under the header: `**Description:** [what it covers]`.

`process-map.md` combines every room under one set of company details, adds the `**Notion:**` line, gathers every Check later and Ideas item, and ends with a summary line ([number] functions · [number] cupboards · [number] processes).

Save files where they'll last. Use whatever is available, in this order:
1. A folder the person has connected or named, in a `process-map` folder.
2. Otherwise, the working folder, and also send each file to the person so they have a copy they can attach next time.
3. If files can't be created at all, give the room as one markdown code block and ask them to save it.

## The HTML process map

The one finished output. Build it from `process-map.md` whenever the combined map is created or changed, save it as `process-map.html` next to the room files, and send it. Follow the Excend style guide, subtly, with no logo:

- **Colours (no others, no gradients, no shadows):** ground #f2f2f3, ink #1d1f20, accent steel blue #5980a6 (accent text on light #416180), dark ground #1d2d3d with ink #f2f2f3 and accent #b5d9fd, neutrals #d4d4d7 / #b7b7ba / #98989b / #7a7a7d. Excend yellow #e7c26a only as a solid fill for the "Defaults, not checked" status.
- **Type:** headings and table headers in Barlow Condensed 600, uppercase. Body in Barlow 400. Kickers and labels in Barlow Condensed, uppercase, wide tracking (0.16 to 0.22em).
- **Accent:** blue marks only what the eye should land on: the top bar, function numbers, the process count and system names. Nothing decorative.
- **Layout, in this order:**
  1. 10px accent bar pinned to the top
  2. Header on the dark ground, with small "+" crosshair marks in the four corners: kicker "Process map · First draft", the company name as the headline, a one-line subtitle in accent 300 ("How the company works today, written down.") and outlined tags for office, site, type of work and last updated
  3. Three stat tiles separated by hairlines: functions, systems, processes (processes in accent)
  4. **Functions** table: number, name with its one-line description, systems count, processes count, status (outlined "Confirmed", yellow "Defaults, not checked", or neutral "Not applicable")
  5. **Systems by function**: one block per function with a large accent number, then a table of System (with its short description, spanning its rows) | Thing | Actions (one outlined tag per verb)
  6. **All processes**: every process grouped by function in columns, with the system name small under each process
  7. **Check later** box, only if there are items
  8. Footer: a hairline rule (ink at 30%), then on the left the EXCEND wordmark (Barlow Condensed 600, tracking 0.16em) with a 12px solid accent square, and on the right "excend.io" (Barlow Condensed, tracking 0.14em, ink at 60%). Nothing else in the footer.
- Tables use a 2px ink rule on top and neutral hairlines between rows. Plain UK English, no em dashes, no emoji, and it should print cleanly.

## Save to Notion (option D)

Recommend saving the map to a document store the team can share, query and keep up to date. **Notion is the recommended and supported option.** Say in one line that if the company uses something else (ClickUp, Airtable, SharePoint), you can try a similar setup there, but it's untested. Build from `process-map.md`; if it doesn't exist yet, run the tidy-up first.

### Protect real content (most important rule)

Other skills will add steps, owners and content to process pages later. **Never delete or trash a process or system page that has any content in its body, or any field filled in beyond the ones this skill sets** (Name, System, Function, Thing, Action, Map status, Covers). Before removing anything, fetch the page and check. If it has content, keep it, set its Map status to "Removed from map" (add the option if it's missing) and list it in your report so they can decide. Only empty pages may go to the trash, and only after you've named them in the options below.

### 1. Connect Notion

If Notion is already connected, skip to step 2.

If not, explain that Notion connects through an API key (Notion calls it an internal connection), then walk them through it one step at a time, checking each step before moving on:
1. They need to be a workspace owner in Notion.
2. Open Notion's developer portal (https://app.notion.com/developers/connections), choose **Internal connections**, then **Create a new connection**. Name it (e.g. "Process map") and pick the workspace.
3. Copy the API token from the connection's **Configuration** tab. Remind them to treat it like a password and not paste it into the chat.
4. In Notion, open (or create) the page where the map will live, use **••• › Connections**, and add the new connection so it can reach that page and everything under it.
5. Add the token wherever this environment stores connections (in Claude, the Notion connector in Settings handles this for them), then confirm you can see the page.

Notion's guide: https://developers.notion.com/guides/get-started/internal-connections

### 2. Find the company page

Search Notion for the company name and confirm the match in one line, because spellings often differ. If there's no page, ask where to put the map.

### 3. Choose how to save

If the page already has Systems and Processes databases from this skill, offer three options and recommend one:

1. **Sync (recommended for routine changes):** bring Notion in line with the map. Add new systems and processes, rename changed ones, and remove only empty pages that are no longer in the map.
2. **Update (recommended when the setup has changed):** do everything Sync does, and also bring the databases up to the current setup (the fields and views described below).
3. **Start from scratch or create another:** build a new pair of databases. Leave the old ones as they are if any page in them has content. If they're completely empty, offer to move them to the trash.

Before doing it, say what the chosen option will add, rename and remove, with counts and the names of anything going to the trash. If there are no databases yet, just build them.

### 4. Build or sync the databases

1. **Systems database** under the company page, with these fields:
   - Name (title): the cupboard
   - Function (select): one option per function, numbered so they sort in order (1. Win work to 7. Compliance, then any added functions as 8, 9 and so on)
   - Covers (text): the cupboard's short description
   - Map status (select): Confirmed, Defaults - not checked, or Removed from map
2. **Processes database** under the same page, with these fields:
   - Name (title): verb plus noun, e.g. Update website
   - System (two-way relation to Systems, shown on the Systems side as Processes)
   - Function (select): the same options as Systems. Set it directly on each page rather than as a rollup, because Notion can't group by a rollup.
   - Thing (text): the noun (box)
   - Action (text): the verb (label)
   - Map status (select): the same options as Systems
3. **Pages:** one per system, then one per process, each process linked to its system. Create the systems first so you have their IDs for the links. When syncing, reuse and rename existing pages rather than replacing them. Leave new process pages empty, ready for the steps stage. If a function has been added since the last sync, add it as a Function option on both databases first.
4. **Views:**
   - Systems: a table called By function, grouped by Function, showing Name, Covers, Processes and Map status.
   - Processes: a table called By function, grouped by Function and sorted by Name, showing Name, System, Thing, Action and Map status. Notion won't sort or sub-group a table by a relation, so also add a board called By function and system, grouped by Function and sub-grouped by System.
5. **Check the counts.** The number of systems and processes in Notion, leaving out any marked Removed from map, must match the summary line in `process-map.md`.
6. **Mark it synced.** Update the `**Notion:** synced [date]` line in `process-map.md` so option D shows ✅.
7. **Report back** in a few lines: where the databases are, the counts, anything kept because it had content, anything moved to the trash, and that the grouped views open as tabs (they can drag them to the front to make them the default).

## Style

- Keep each message short.
- Use plain UK English and trade-friendly language, with no jargon.
- Never invent processes they didn't confirm. Defaults are only suggestions.

---

# Part C: The functions

Each section below is self-contained. Format for defaults: **Cupboard** (what it covers) *[all / domestic / commercial]*, then its boxes with labels in brackets. Boxes never repeat the cupboard's name.

- **Defaults** are shown in Step 1.
- **Extras** are offered only if they ask for more suggestions, or if they fit the company's type of work.
- **Often belongs elsewhere** lists things people commonly raise in this room that sit better in another one. Say where in one line, and let them choose.

## 1. Win work

**Covers:** everything the company uses to bring in new jobs, from someone first hearing its name to a signed order.
**Ends when:** the client says yes.
**Thinking prompt:** "Think about the last job the company won. How did the client find you, and what happened before the order came in?"

**Assumptions**
- Small offices usually have one person taking enquiries, visiting and pricing, so Enquiries and Pricing often merge at the tidy-up.
- Domestic firms win most work through word of mouth, reviews and referrals, and rarely tender.
- Commercial firms win through repeat clients, tenders and approved lists.

**Defaults**
- **Marketing** (getting the company's name out there) *[all]*: Content (produce), Website (update), Case studies (write), Reviews (request, respond to)
- **Enquiries** (handling people who get in touch) *[all]*: Enquiries (log, qualify), Site visits (book, carry out)
- **Pricing** (working out and sending prices) *[all]*: Estimates (price), Quotes (send, chase), Tenders (price, submit) *[tenders: commercial]*
- **Repeat clients** (winning more work from existing clients and referrers) *[commercial; domestic firms often keep just Referrers]*: Existing clients (contact, review), Referrers (thank, ask). This is about winning the next job, not keeping the client informed during a live job (that's Run jobs). Say this in one line when showing it to a domestic or mixed firm.
- **Prequalification** (getting onto approved lists) *[commercial]*: PQQs (complete), Framework applications (submit)

**Extras:** Price list (update) in Pricing; Leaflets (produce) in Marketing; Showroom or open days (run) in Marketing.

**Often belongs elsewhere**
- Signing contracts and accepting orders: Set up jobs › Job acceptance
- Keeping a live client updated: Run jobs

## 2. Set up jobs

**Covers:** everything between winning a job and starting on site.
**Ends when:** the team turns up on day one with everything it needs.
**Thinking prompt:** "Think about the last job the company won. Between the client saying yes and the team turning up on day one, what did the office sort out?"

**Assumptions**
- Domestic jobs need more client preparation (choices, start dates, what to expect) and lighter paperwork. They may have no formal contract or programme, and that's fine.
- Commercial jobs need formal contracts, programmes, RAMS and design information from the client's team.
- Health and safety paperwork (RAMS, a construction phase plan) applies to domestic jobs too, scaled to the job.
- Small offices often have one person planning and booking, so Planning and Scheduling often merge.

**Defaults**
- **Job acceptance** (checking and accepting the order) *[all]*: Orders (review, accept), Contracts (check, sign)
- **Handover to site** (passing the job from the office to the site team) *[all]*: Site briefs (hold, issue), Job files (create)
- **Planning** (deciding how and when the job gets done) *[all]*: Programmes (build, update), Job plans (prepare)
- **Pre-construction** (paperwork needed before starting) *[all]*: RAMS (prepare), Permits (apply for), Design information (request) *[design information: commercial]*
- **Scheduling** (lining up people) *[all]*: Labour (schedule)

**Extras** *[mainly domestic]*
- **Client choices** (the homeowner picking finishes, fixtures and colours): Selection sheets (send, confirm), Samples (request, send)
- **Final surveys** (checking and measuring before ordering and starting): Site checks (book, carry out), Measurements (take, record)
- **Client preparation** (getting the homeowner ready for the start): Welcome packs (issue), Start date confirmations (send), Neighbour letters (send)

**Often belongs elsewhere**
- Taking a deposit: Get paid › Billing
- Ordering materials for the job: Buy and subbies › Procurement
- Booking plant or scaffolding: Buy and subbies (Equipment or Subcontractor management)

## 3. Run jobs

**Covers:** everything that happens while a job is live, through to handover.
**Ends when:** the client has the keys and the paperwork, and any callbacks are closed.
**Thinking prompt:** "Think about a job that's on site now. What does the office do each day or week to keep it moving, and what happens when it finishes?"

**Assumptions**
- Domestic: whoever runs the site usually keeps the homeowner updated, so site coordination and client updates often merge. Progress meetings and O&M manuals are rare.
- Commercial: formal progress meetings, site instructions, valuations and O&M manuals are normal.
- Snagging and handover usually sit with the same person, so Quality and Completion often merge.

**Defaults**
- **Site coordination** (keeping the site running day to day) *[all]*: Trades (coordinate), Site diaries (complete), Progress reports (send) *[commercial]*
- **Client communication** (keeping the client in the loop during the job) *[all]*: Client updates (send), Progress meetings (attend) *[commercial]*
- **Change control** (handling changes to the job) *[all]*: Variations (price, agree), Site instructions (record) *[commercial]*
- **Quality** (making sure the work is right) *[all]*: Inspections (carry out), Snags (record, clear)
- **Completion** (finishing and handing over) *[all]*: Handover packs (compile), O&M manuals (compile) *[commercial]*, Callbacks (resolve), Warranties (register)

**Extras:** Site photos (take, file) in Site coordination; Building control inspections (book) in Quality; Client sign-off (get) in Completion.

**Often belongs elsewhere**
- Invoicing stages or the final account: Get paid
- Ordering extra materials: Buy and subbies › Procurement
- Reporting accidents: Compliance › Risk

## 4. Buy and subbies

**Covers:** everything the company buys in or pays others to do, from asking for a price to paying the bill.
**Ends when:** the supplier or subbie is paid.
**Thinking prompt:** "Think about the last big order or subbie the company used. How was the price got, how was it ordered, and how did the bill get paid?"

**Assumptions**
- Small firms often order straight from trade counters on account, with no formal purchase orders or approval step. Check before offering Approve and Close.
- Most firms use a scaffold company that puts up and takes down the scaffold, so it sits with subbies.
- Vehicle insurance usually renews with the main company policy (Compliance › Risk).

**Defaults**
- **Procurement** (ordering materials and services) *[all]*: Purchase orders (raise, approve, amend, close), Supplier quotes (request)
- **Supplier management** (who the company buys from) *[all]*: Approved suppliers (add, review), Trade accounts (open, review)
- **Logistics** (getting materials where they need to be) *[all]*: Deliveries (receive, check), Van stock (restock), Stores (count)
- **Subcontractor management** (bringing in and ordering subbies) *[all]*: Subbie records (set up, verify), Subcontract orders (issue), Scaffolding (book)
- **Equipment** (plant, tools and vehicles) *[all]*: Plant hire (book, off-hire), Tools (test), Vehicles (maintain)
- **Bills and payments** (paying what the company owes) *[all]*: Bills (match, approve), Payment runs (make)

**Extras:** Skips (order) in Logistics; Subcontractor payments (process, under CIS) in Bills and payments; Fuel cards (manage) in Equipment.

**Often belongs elsewhere**
- Ordering uniform and PPE for staff: People › Joiners and leavers, if it's handled as part of starting work
- Vehicle insurance: Compliance › Risk
- CIS returns: Compliance › Financial

## 5. Get paid

**Covers:** everything that turns finished work into money in the bank.
**Ends when:** the money is in.
**Thinking prompt:** "Think about the last job the company invoiced. When did the invoice go out, and what happened until the money arrived?"

**Assumptions**
- Domestic: deposit, stage payments and a final invoice. No applications for payment or retentions.
- Commercial: monthly applications for payment, payment notices, retentions and final accounts.
- Small offices often have one person invoicing and chasing, but they may still be two separate processes.

**Defaults**
- **Billing** (asking to be paid) *[all]*: Invoices (raise), Deposits (request) *[domestic]*, Applications for payment (submit) *[commercial]*
- **Cash collection** (getting the money in) *[all]*: Overdue invoices (chase), Retentions (claim) *[commercial]*
- **Job finance** (knowing what each job makes) *[all]*: Job costs (update), Margin reports (produce), Cash flow forecasts (update)

**Extras:** Final accounts (agree) in Billing *[commercial]*; Card or online payments (take) in Cash collection *[domestic]*.

**Often belongs elsewhere**
- Paying suppliers and subbies: Buy and subbies › Bills and payments
- VAT returns and year-end accounts: Compliance › Financial

## 6. People

**Covers:** everything to do with the people who work for the company, from hiring to leaving.
**Ends when:** someone has left and everything is closed off.
**Thinking prompt:** "Think about the last person who joined or left. What did the office have to sort out? And what happens every month to keep the team paid, trained and covered?"

**Assumptions**
- Small firms rarely have formal appraisals, recruitment processes or absence systems. Many skip these cupboards, and that's fine.
- Site teams need cards and tickets (CSCS, PASMA, IPAF) kept in date.
- Uniform and PPE are often handed out when someone starts, so they sit with joiners.
- Benefits and perks are usually handled by whoever runs payroll, so they sit in Pay.

**Defaults**
- **Recruitment** (finding new people) *[all]*: Vacancies (advertise), Candidates (interview)
- **Joiners and leavers** (people starting and leaving) *[all]*: New starters (onboard), Leavers (offboard), Uniform (issue, order)
- **Training** (skills and qualifications) *[all]*: Training courses (book), Cards and tickets (renew)
- **Pay** (paying the team) *[all]*: Payroll (run, modify), Pay rates (review), Expenses (approve, pay back), Perks (track)
- **Performance and wellbeing** (how the team is doing) *[all]*: Appraisals (hold), Team meetings (hold), Check-ins (hold)
- **Absence** (holidays and sickness) *[all]*: Holiday requests (approve), Sickness records (update)

**Extras:** Timesheets (collect) in Pay; Toolbox talks (run) in Training; Employment contracts (issue) in Joiners and leavers.

**Often belongs elsewhere**
- Scheduling who works where: Set up jobs › Scheduling
- Subcontractors: Buy and subbies › Subcontractor management

## 7. Compliance

**Covers:** everything the company has to do to stay legal, insured and safe.
**Ends when:** each return is filed, each policy renewed and each record up to date.
**Thinking prompt:** "What does the company have to file, renew or keep up to date each month, quarter or year to stay legal and insured?"

**Assumptions**
- Many small firms hand tax returns and year-end accounts to an accountant. Record what the office still does (e.g. sending records to the accountant), not what the accountant does.
- CIS returns apply to firms that pay subcontractors.
- Small offices often have one person on policies, records and IT, so Legal and Admin often merge.

**Defaults**
- **Financial** (tax and accounts) *[all]*: VAT returns (file), CIS returns (file), Year-end accounts (prepare)
- **Legal** (policies and data) *[all]*: Policies (update), Data requests (answer)
- **Risk** (insurance, safety and accreditations) *[all]*: Insurance (renew), Incidents (report), Site audits (carry out), Accreditations (renew)
- **Admin** (company records and IT) *[all]*: Company records (update), IT accounts (create, remove)

**Extras:** Records for the accountant (send) in Financial; Health and safety policy (review) in Risk; Vehicle checks (log) in Risk.

**Often belongs elsewhere**
- RAMS for a specific job: Set up jobs › Pre-construction
- Staff training records: People › Training

## Added functions

There are no defaults for functions the company adds. Use the same three steps, ask for cupboards from scratch with the guided-mode explanation of a cupboard, and check each one against the existing functions' "often belongs elsewhere" notes before adding it.