# Generate Project from Briefing

Clickable prototype of the **Generate Project from Briefing** agent in Liferay CMS Projects (CMP), for epic [LPD-120661](https://liferay.atlassian.net/browse/LPD-120661) · From briefing to planning: generate CMP projects and tasks from campaign documents. Part of the initiative [LPD-120660](https://liferay.atlassian.net/browse/LPD-120660) · AI-assisted content lifecycle for marketing teams.

**Live:** https://mariaarcevich.github.io/LPD-120661-Generate-Project-from-Briefing/

## What it shows

Two guided flows, picked from the "Guided" selector at the bottom left:

1. **From the Briefing to the Project.** A marketer uploads campaign documents (a campaign idea and kickoff notes) in the AI Assistant. AI proposes the project: description, goals, and tasks and subtasks, each task with a description, a brief and a deliverable. The person asks about tasks, removes, adds or changes them, and creates the project. The documents are attached to the project as assets, like task assets.
2. **Update a Project with New Material.** New meeting notes for an existing project. AI suggests updates to the current tasks (a new date, a new subtask, an updated brief), says what is already covered, and applies only the selected updates. It never creates a duplicate project or tasks.

## Design

- Figma: [AI Use Cases in Liferay · LPD-120661](https://www.figma.com/design/yONBp5dNrvS29pjxmsIACN/AI-Use-Cases-in-Liferay?node-id=36-2)
- Built with Lexicon Vanilla (plain HTML + CSS, Lexicon tokens and icons). Opens without a server.
