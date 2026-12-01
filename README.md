# Excend skills

Free AI skills for small UK contractors, built by [Excend](https://excend.io).

A skill is a set of instructions your AI assistant follows the same way every time. These skills use the open [Agent Skills](https://agentskills.io) format (a folder with a `SKILL.md` file), so they work in Claude, ChatGPT and Microsoft Copilot.

## Skills

| Skill | What it does | Time |
|---|---|---|
| [Process map builder](process-map-builder/) | Walks you through the seven functions of your business and writes down every process the company already runs. Produces a branded HTML process map, markdown files, and an optional sync to Notion. | 10 to 15 minutes per function |
| [Idea capture](idea/) | Type `/idea` and dictate an idea however it comes out. It suggests a name, checks you haven't logged it before, asks up to five follow-ups in one go and saves it to a Notion Ideas database, with optional research. | 2 to 3 minutes per idea |

## Install a skill

1. Download the skill folder (or the whole repo as a zip using **Code › Download ZIP**).
2. Zip the skill's folder, e.g. `process-map-builder/`, so the zip contains the folder with `SKILL.md` inside it.
3. Upload it to your assistant:
   - **Claude:** turn on *Code execution and file creation* in Settings › Capabilities, then upload the zip in Customize › Skills. [Claude's guide](https://support.claude.com/en/articles/12512180)
   - **ChatGPT:** go to Skills, select Create, then Upload from your computer. [ChatGPT's guide](https://help.openai.com/en/articles/20001066)
   - **Microsoft Copilot:** open Agents & Skills and upload the `SKILL.md` or the zip. [Copilot's guide](https://support.microsoft.com/en-us/microsoft-365-copilot/create-edit-skills-copilot)
4. Start a new chat and ask for what the skill does, e.g. "Help me map my processes".

Skills have been built and tested in Claude. They follow the open format, so they should work elsewhere, but features such as creating files and syncing to Notion depend on what your assistant supports.

## Before you install

Read the `SKILL.md` first. It's plain text, so you can see exactly what the assistant will be asked to do. Only install skills from sources you trust.

## Examples

Each skill has an `examples/` folder with real output from a sample company, so you can see what you'll get before you start.

- [Process map builder: example map](https://calummackenzie.github.io/excend-skills/process-map-builder/examples/caulderbrook/process-map.html)

## Feedback

Spotted something that doesn't fit how contractors work? Open an issue or get in touch at [excend.io](https://excend.io).

## Licence

MIT. Use, adapt and share these skills freely. See [LICENSE](LICENSE).
