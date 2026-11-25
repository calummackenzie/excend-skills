# Process map builder

Your company already has processes. It just calls them habits. This skill writes them down.

It walks whoever knows the office best through the business one function at a time, suggests sensible defaults based on how small contractors actually work, and records only what happens today. The result is a complete list of every process the company runs: the foundation for roles, tasks and standard operating procedures later.

## The seven functions

| | Function | Covers |
|---|---|---|
| 1 | Win work | From someone first hearing your name to a signed order |
| 2 | Set up jobs | Everything between winning a job and starting on site |
| 3 | Run jobs | Everything while a job is live, through to handover |
| 4 | Buy and subbies | Buying in and paying others, from price to payment |
| 5 | Get paid | Turning finished work into money in the bank |
| 6 | People | The team, from joining to leaving |
| 7 | Compliance | Staying legal, insured and safe |

These are the starting set. Any function can be marked not applicable, and you can add your own.

## How it works

The map uses an office building as its picture of the business:

| Building | Map | Example |
|---|---|---|
| Room | Function | Win work |
| Cupboard | System (an area of work) | Pricing |
| Storage box | Thing (a noun) | Quotes |
| Label | Action (a verb) | Send |

Label plus box is a process: **Win work › Pricing › Quotes › Send quotes**.

- Four quick questions about the company (name, office size, site size, domestic or commercial) shape the defaults.
- Choose **guided** (with explanations) or **quick** (just the questions).
- Map one function at a time, in any order, and stop whenever you like. Each takes about 10 to 15 minutes.
- Everything is a first draft. Come back any time to change a room.
- A tidy-up at the end merges anything that's really one area of work.

## What you get

- **`process-map.html`**: a branded page showing every function, system and process
- **Markdown files**: one per function (`01-win-work.md` and so on) plus a combined `process-map.md`, so you can pick up where you left off
- **Notion (optional)**: two linked databases, Systems and Processes, grouped by function and kept in sync. Syncing never deletes a process page that already has content in it.

**[View the example process map](https://calummackenzie.github.io/excend-skills/process-map-builder/examples/caulderbrook/process-map.html)** (opens as a web page), or browse the files in [`examples/caulderbrook/`](examples/caulderbrook/). It's a full map from a sample domestic contractor (3 in the office, 6 on site): 7 functions, 25 systems, 99 processes. Some rooms in the example were filled with defaults while testing and are marked as not yet checked.

## Install

See the [install steps in the main README](../README.md#install-a-skill). Then start a chat and say "Help me map my processes".

To save the map to Notion, connect Notion to your assistant first. In Claude, use the Notion connector in Settings. The skill walks you through the rest.

## Files

```
process-map-builder/
├── SKILL.md        the skill itself
├── README.md       this file
└── examples/
    └── caulderbrook/
        ├── 01-win-work.md … 07-compliance.md
        ├── process-map.md
        └── process-map.html
```
