# Idea capture

Ideas turn up at the worst times: on site, in the van, halfway through a quote. This skill gets them out of your head and into one place in a couple of minutes, without filling in a form.

You dictate the idea however it comes out. The assistant suggests a name, checks you haven't logged it before, asks up to five follow-up questions in one go, then saves it to an **Ideas** database in Notion. If the idea depends on facts worth checking, it offers to research it for you.

## How it works

1. **Brain-dump.** Type `/idea` and say everything, or put the idea straight after the command.
2. **Name.** The assistant suggests a short working title. Keep it or change it.
3. **Duplicate check.** If you've logged something similar, it offers to merge the new thinking into the existing idea instead of creating a new one.
4. **Follow-ups.** Up to five numbered questions covering whatever you left out: the problem, who it's for, the solution, the cost, and what's at stake. "Dunno yet" is a fine answer.
5. **Summary and save.** You see a short summary with suggested tags, then say "save it".
6. **Research (optional).** Only offered when it's useful, with the specific questions it would answer.

### Example

> **/idea** Jet from Gladiators to host a Millennium Barn Dance at Yeovil Aerodrome
>
> The assistant suggests *Gladiators Millennium Barn Dance*, finds nothing similar, and asks who it's for, who's promoting it and what it costs. You answer: 40- to 50-year-olds, a friend helping with promotion, £600 in costs and £12.50 a ticket. The summary shows a break-even of 48 tickets and tags it **Area: Other**, **Impact: New venture**. You say "save it", and it offers to check Jet's booking fee and whether the aerodrome hosts private events.

## What you get

A row in your Notion **Ideas** database for every idea, with:

- Name, one-line summary, problem, who it's for, solution, cost and stakes
- Area, Impact, Status (New › Researching › Exploring › Doing, or Parked / Killed) and Research status
- Links to related ideas
- Your own words in the page under **Brain-dump**, and any research under **Research** with sources

On the first run the skill finds your Ideas database or creates one with the right fields. If you don't use Notion, it can keep an `ideas.md` file instead.

## Install

See the [install steps in the main README](../README.md#install-a-skill). Connect Notion to your assistant first (in Claude, use the Notion connector in Settings). Then start a chat and type `/idea`, or say "I've got an idea".

## Files

```
idea/
├── SKILL.md        the skill itself
└── README.md       this file
```
