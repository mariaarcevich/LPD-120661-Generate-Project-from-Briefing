# Generate Project from Briefing

> **Concept prototype, subject to change.** This is a design exploration, not a product commitment: features, names and flows may change or never ship. All data shown is fictitious.

Clickable prototype of the **Generate Project from Briefing** agent in Liferay CMS Projects (CMP), for epic [LPD-120661](https://liferay.atlassian.net/browse/LPD-120661) · From briefing to planning: generate CMP projects and tasks from campaign documents. Part of the initiative [LPD-120660](https://liferay.atlassian.net/browse/LPD-120660) · AI-assisted content lifecycle for marketing teams.

**Live:** https://mariaarcevich.github.io/LPD-120661-Generate-Project-from-Briefing/

## What it shows

Five guided flows, picked from the "Guided" selector at the bottom left:

1. **From the Briefing to the Project.** A marketer uploads campaign documents (a campaign idea and kickoff notes) in the AI Assistant. AI proposes the project: description, goals, and tasks and subtasks, each with a description and a brief, and a deliverable when it produces one. Before planning the tasks, AI checks the personas and funnel stages in Liferay; when they don't fit the project, the Personas and Funnel Stages agent proposes new ones in two cards and the person chooses which to create, or keeps the current ones. The person then reviews the tasks one by one in a card (Add, Remove, clear subtasks, or type what to change) or adds them all, checks a compact summary where any task can be edited or added back, and creates the project. The documents become the project's attachments, in its Details tab.
2. **A Campaign Idea Without a Due Date.** The description has no due date, a required field: AI asks for it before planning, with a date field in its message, and the person picks it or types it.
3. **Two Documents Disagree.** The campaign idea and a revised briefing give different launch dates: AI asks which one to use, and the person decides.
4. **A File Without Context.** A file sent with no message, whose content doesn't say what it is for: AI asks what to do with it before doing anything.
5. **Update a Project with New Material.** New meeting notes for an existing project. AI suggests updates to the current tasks (a new date, a new subtask, an updated brief), one card each, says what is already covered, and applies only the ones the person adds. It never creates a duplicate project or tasks.

Every question in the chat is a decision card: the suggested options first and, last, a field to type another answer.

## MVP

**Live:** https://mariaarcevich.github.io/LPD-120661-Generate-Project-from-Briefing/mvp/

A simplified first version of the agent, with two guided flows (From the Briefing to the Project, and A Campaign Idea Without a Due Date). The person uploads one document from the agent's message (Upload File), or types a description; AI asks only for the required data that is missing (the due date, with a date field to pick it), then goes straight to the proposal: the person reviews the tasks one by one in a card, or adds them all, and checks the summary before creating the project. Once created, the project is first in the Projects list and the chat links to it (it doesn't open by itself). The project's Details show its description and goals; the MVP doesn't keep the documents as project attachments.

Left for later: uploading several documents at once, asking what a proposed task is about (nice to have), the personas and funnel stages step, the project card and Show What I Understood in the proposal, the project's Attachments section in Details (the documents kept as context for the next agents), documents that disagree, asking about a task in the chat, tasks added by company rules (Legal reviews), updating a project with new material, attaching files in the chat (and files without context), Add Attachments › Upload, quick actions, the banner and the composer placeholder per step.

## Design

- Figma: [AI Use Cases in Liferay · LPD-120661](https://www.figma.com/design/yONBp5dNrvS29pjxmsIACN/AI-Use-Cases-in-Liferay?node-id=36-2)
- Built with Lexicon Vanilla (plain HTML + CSS, Lexicon tokens and icons). Opens without a server.
