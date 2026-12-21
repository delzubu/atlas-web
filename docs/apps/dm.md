---
title: DM
parent: Hobby
grand_parent: Apps
nav_order: 6
---

# DM

Use DM to play a Dungeons & Dragons adventure with an AI agent as your game master. The agent narrates and decides. DM remembers the campaign, rolls the dice, checks the rules and keeps the world moving, so a story can continue tomorrow, in a new conversation, exactly where it stopped.

This guide describes DM as released in Hobby 2.3.1. You can play in the conversation with your agent in ChatGPT or Claude Code, or in DM’s own page, where the story, your character and the dice are on one screen. Both use the same campaign.

## Turn it on

DM is part of the Hobby apps. Connect your agent to it the same way as to the other Atlas tools: install the Atlas plugin for ChatGPT or Claude Code, and sign in with Atlas. Your agent then has the DM tools and the Atlas DM skill, and the playbooks `dm-play` and `rpg-design-adventure` are in the library for it to follow.

You need a workspace you can write to. A campaign is stored there, and a workspace can hold as many campaigns as you like.

## Start a campaign in DM’s page

1. Open DM. **Continue** lists every campaign of your workspaces, each a row you can open on its own.
2. To start a new one, describe the tale you want to play (the world, the mood, what is at stake), choose a workspace and press **Prepare the campaign**. The game master prepares the first adventure, which takes a minute or two; **Stop** ends it and loses nothing. A new tale never opens or overwrites a campaign you already have.
3. In **session 0**, talk your character through: who they are, what drives them, who they care about. You can edit any field yourself. **Begin the adventure** waits for a **motivation** and a **bond**.
4. Play: say what you do and press **Send**. Dice are rolled by DM and show as a small card under the answer. The panel beside the story shows your sheet, pack, spells and journal. After a long gap the page offers **Remind me where we are**.

DM’s page uses the assistant your administrators name for DM (see [Identity]({{ site.baseurl }}{% link docs/apps/identity.md %}#assistants-per-app)), so the same game master carries on in a new conversation without asking you to start one.

## Start a campaign with your agent

Say what you want in a sentence, for example:

> Tell me a tale in Numbelnost; today I am playing Erean.

The agent creates the campaign in the workspace, sets up your character, designs an adventure (a hook, places, people, opposition and a way for the story to end) and opens it with only what your character would know. You play by saying what your character does.

Behind the scenes the agent asks DM to roll every uncertain outcome. Checks, attacks, saving throws, damage, rests and time follow the D&D 5.5e (2024) rules, and a result that has been rolled is recorded and never rolled again.

## What is stored, and where

A campaign is a folder named after it, `.adventure/<name>`, at the root of a workspace: `.adventure/the-salt-road`, `.adventure/glass-tower` and so on, each with no state in common with the others. The folder name is the campaign’s identity. It is a short lowercase name (letters, digits, `-` and `_`), made from the title when you start the campaign, and it does not change when you retitle the campaign. A campaign folder holds the campaign’s clock, its people and places, what each of them knows, the adventures with their milestones, planned and finished encounters, and a journal of what happened. You can read the files with Workspace like any other, and the workspace’s history keeps every change. DM only ever writes inside this folder.

## Resume

Start a new conversation and ask the agent to continue the campaign in that workspace. When a workspace holds several campaigns, the agent asks you which one; name it, for example “continue the salt road”. With one campaign it needs no name. DM gives it the clock, your character, the current scene and what has happened recently, so nothing depends on the earlier conversation.

## The world keeps moving

Time passes only when the agent advances the clock after something that takes time. Activities that were under way finish, triggers fire, and people who have plans of their own act in the background. You are told what your character could observe; the rest stays recorded.

## What DM will and will not do

- **Secrets stay secret.** The player view contains only what your character knows or has observed. The adventure’s secrets, the opposition’s plans and what other people believe are left out by DM itself, not by the agent’s discretion. A workspace writer can read the full campaign with the game master view when preparing.
- **Canon is never changed.** NPC registers, the knowledge base, maps and the library are read with your own access and never written. A campaign copies what it needs into its own folder.
- **No arithmetic or dice by the model.** Numbers come from DM and are recorded with their results.
- **Adventures are designed first.** An adventure is saved as a framework (dungeon, investigation, social conflict or a mix) before the agent narrates it. A milestone moves only because something recorded in the journal happened, and an outcome that has happened is never rewritten.
- **Current limits.** Death saves, grid movement, cover and concentration are not modelled yet, so the agent rules on them by judgement. A campaign made before named folders, at `.adventure` itself, is not opened: move it into `.adventure/<name>/` first. DM does not fetch maps or knowledge itself: the agent uses the Map, Mapper and Search tools and passes the facts it needs.

## Playbooks supporting play

The [campaign playbooks]({{ site.baseurl }}{% link docs/playbooks/hobby.md %}#run-an-adventure) cover running a session and designing an adventure. To give a campaign people with depth, use the [NPC playbooks]({{ site.baseurl }}{% link docs/apps/npc.md %}#playbooks-supporting-work).
