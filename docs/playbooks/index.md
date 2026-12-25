---
title: Playbooks
nav_order: 5
has_children: true
permalink: /docs/playbooks/
has_toc: false
---

# Playbooks and templates

Keep not only your work, but also your ways of working. Atlas's library supplies reusable methods and starting structures to compatible agents across providers.

| Resource | Purpose |
| --- | --- |
| [Project templates]({{ site.baseurl }}{% link docs/playbooks/templates.md %}) | Start with useful folders, instructions, prompts and starter artifacts. |
| Playbooks | Guide an agent through a bounded task, its inputs, decisions and expected outputs. |
| [Custom library]({{ site.baseurl }}{% link docs/articles/make-atlas-your-own.md %}) | Retain and share your own templates and procedures. |

## Find a method for your task

| Task | Start with these playbooks |
| --- | --- |
| Organise knowledge | [Set up a knowledge base]({{ site.baseurl }}{% link docs/playbooks/core.md %}#setup-knowledge-base) |
| Explore an existing graph | [Query your own graph database]({{ site.baseurl }}{% link docs/playbooks/core.md %}#query-your-graph) |
| Prepare a presentation | [Tailor a message]({{ site.baseurl }}{% link docs/playbooks/work.md %}#tailor-message-to-audience), [define the audience strategy]({{ site.baseurl }}{% link docs/playbooks/work.md %}#define-audience-strategy), [plan a storyline]({{ site.baseurl }}{% link docs/playbooks/work.md %}#plan-deck-storyline), [design slides]({{ site.baseurl }}{% link docs/playbooks/work.md %}#design-slides), [review the deck]({{ site.baseurl }}{% link docs/playbooks/work.md %}#review-deck) or [a slide]({{ site.baseurl }}{% link docs/playbooks/work.md %}#review-slide), [prepare a talk track]({{ site.baseurl }}{% link docs/playbooks/work.md %}#prepare-talk-track) |
| Prepare a proposal | [Analyse the inputs]({{ site.baseurl }}{% link docs/playbooks/work.md %}#analyze-proposal-inputs), [plan a pursuit]({{ site.baseurl }}{% link docs/playbooks/work.md %}#plan-presales-pursuit), [sharpen positioning]({{ site.baseurl }}{% link docs/playbooks/work.md %}#sharpen-competitive-positioning), [write]({{ site.baseurl }}{% link docs/playbooks/work.md %}#write-proposal) and [review]({{ site.baseurl }}{% link docs/playbooks/work.md %}#review-proposal) |
| Prepare a meeting | [Map stakeholders]({{ site.baseurl }}{% link docs/playbooks/work.md %}#map-stakeholders), [prepare or debrief]({{ site.baseurl }}{% link docs/playbooks/work.md %}#prepare-meeting) |
| Learn or practise | [Study and language playbooks]({{ site.baseurl }}{% link docs/playbooks/hobby.md %}) |
| Develop a fictional world | [Worldbuilding and campaign playbooks]({{ site.baseurl }}{% link docs/playbooks/hobby.md %}) |

These are suggested combinations, not a single enforced workflow. Choose only the methods that suit your task and available apps.

## Use a playbook

1. Open a project and connect an agent with access to it and the required tools.
2. Ask for the outcome, or name a playbook and provide the inputs and constraints.
3. Inspect intermediate results, respond to questions and refine the work where needed.

Agents can discover available playbooks through Workspace and open them by their `atlas://playbook/<id>` references. Your instance's configured library determines what is available. A playbook guides an agent; it is not a guarantee of identical execution across models.

For an example of several methods working together, see [Creating a technical presentation with AI]({{ site.baseurl }}{% link docs/articles/technical-presentation.md %}).

## Browse by software module

- [Core playbooks]({{ site.baseurl }}{% link docs/playbooks/core.md %})
- [Hobby playbooks]({{ site.baseurl }}{% link docs/playbooks/hobby.md %})
- [Work playbooks]({{ site.baseurl }}{% link docs/playbooks/work.md %})
- [Project templates]({{ site.baseurl }}{% link docs/playbooks/templates.md %})

When a way of working becomes useful repeatedly, [make it your own]({{ site.baseurl }}{% link docs/articles/make-atlas-your-own.md %}).
