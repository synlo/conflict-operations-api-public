# Conflict Operations API and the Everon campaign

Conflict Operations began with a multiplayer problem. A server operator can see that a mod loaded. A player can still join the campaign, respawn, and find that the equipment they saved is gone. Those observations describe different stages of the same release. We develop the game addon, the testing framework and the public diagnostic tools around that gap.

## What each part does

| Part of the project | Who uses it and for what | Where to explore it |
| --- | --- | --- |
| **Conflict Operations Runtime** | Players and Game Masters use the released addon in a Cold War campaign on Everon. US and Soviet factions compete for objectives and supply routes, with AI-controlled FIA resistance. The runtime brings together campaign rules, equipment, vehicles, AI, ranks and supplies. | [Playable scenario](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C/scenarios) · [Workshop releases](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C/changelog) |
| **Conflict Operations API (COAPI)** | The maintainers use a private development and testing framework for investigations that span game builds or sessions. It helps connect a reported symptom to the build, the relevant Workbench or gameplay check, and the observation worth repeating after a change. | [Public description of the framework](https://addonrelay.freeddns.org/docs/handbook/capabilities#what-the-conflict-operations-framework-adds) |
| **AddonRelay** | Mod authors, server operators and coding assistants can inspect selected files in a browser or through a local companion. Six read-only tools cover symbols, resources, logs, server configuration, addon lists and workflow guidance. | [Browser example](https://addonrelay.freeddns.org/workspace?sample=northbank-boot) · [Local agent guide](AddonRelay/AGENT_GUIDE.md) |

This GitHub repository is the public guide to those parts. The playable addon is distributed through Bohemia’s Workshop. The diagnostic companion and its sample are distributed on the AddonRelay site. The framework implementation and private project records are maintained separately. [Downloads](https://addonrelay.freeddns.org/downloads) · [Repository rights](../NOTICE.md)

## What counts as a working change?

Consider a player who reconnects and finds their loadout missing. A configuration check can show that the expected addon was listed. Opening a resource in Workbench can show that the game resolves it. To answer the player’s question, someone still needs to save a known kit, reconnect to the test campaign, and inspect what the returning player actually has. An observer can check the visible uniform; the returning player must check the contents of their pockets.

A maintainer can ask four different people or tools for evidence on the same build:

| Where the check happens | A question that belongs there |
| --- | --- |
| Project files | Does the selected configuration name the resource and version we intended? AddonRelay can help gather this evidence locally. |
| Enfusion Workbench | Can the engine open the resource and compile the affected project? A successful compile still leaves the original player report to test. |
| Packaged game on a private dedicated server | Does the intended mission start, can an ordinary player join it, and does the action work in that build? A server without a rendered player view cannot show how an interior texture looks. |
| A player client, then the released package | What does the player see after reconnecting? For a shared action, does a second client see the same result? A claim about a public release also needs the identity of the package that was actually distributed. |

### Examples from the public release history

The following entries summarize the maintainers’ published observations.

| Release | What the public record covers | What it lets a reader conclude |
| --- | --- | --- |
| **2.4.4 · Saved equipment** | An authenticated player’s saved equipment and ammunition were restored on the delivered test package. | There is an observed restoration case on that package. The same notes leave broader gameplay, controller and populated-server checks open. |
| **2.4.5 · Vehicles and flight** | Private tests covered a player joining and spawning, driving the M113 and HEMTT, and flying and landing the Mi-1. | The notes identify both the vehicle and the action. Physical console input, cross-platform voice and performance under heavy multiplayer load remained separate questions. |
| **2.4.12 · AI crews** | The release describes squads recovering usable vehicles while keeping their original crew together and protecting player-owned vehicles and occupied seats. | For a repeat test, watch the eligible crew board a usable vehicle, then check that the same process leaves a player’s occupied vehicle alone. The published notes describe the behavior. This proposed check still needs a run. |

[Original Workshop release notes](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C/changelog)

## A release decision you can check for yourself

In Core **2.2.4**, the team moved capture centers and task positions to the command posts at **37 objectives**. Both the PC and headless server builds compiled. Workbench also packaged the change in a separate run. The published record left two questions open. Could a player actually capture the objective at the post? Where did the assigned marker appear in their world view? [Workshop changelog, entry 2.2.4](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C/changelog)

A maintainer picking up that case in a new session has enough information to choose a field test:

1. Record the package version, scenario, platform and one named objective. Version 2.2.4 used an earlier scenario, so a run on a later Everon build needs its own record.
2. Join as an ordinary player, take the objective task, and note where the assigned marker appears relative to the command post.
3. Attempt the capture at the post. Record whether ownership changes and whether the marker appeared in the expected place. A pass at one named objective covers that location.

A useful handoff before that test would read, “2.2.4 built for PC and headless and was packaged in Workbench. We still need a player to take the task, compare the marker with the post, and attempt the capture.” This is a proposed replay. The historical result above comes from the release notes.

### Apply the same question to AI flight

Core **2.4.13** describes an ordinary AI pilot taking off and flying a short route in a supported helicopter. For a report about a different helicopter, record the aircraft variant and who occupied the pilot seat. A report about an AI pilot staying on the ground calls for observing that pilot lift off. A report about a human pilot seeing the aircraft stutter calls for observing the human pilot’s view during flight. The two reports can involve the same aircraft and still need different tests. [Workshop changelog, entry 2.4.13](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C/changelog)

## Following an investigation across sessions

The private framework and its project memory, called **Brain**, were built for questions that outlast one chat. If a test is interrupted, the maintainer needs to know whether it finished. If a fix changes one vehicle, they need to know which other vehicle shared that behavior. Remembering the build, what failed, what changed and what passed makes it possible to choose the next test without treating an old result as fresh evidence.

There is a public way to try part of that workflow today. In the browser workspace, review the finding, record what you tried and the test still outstanding, then save the investigation you want to share. A fresh coding session connected to the selected project can read that handoff. The broader public roadmap covers authorized native Workbench checks, interrupted-run recovery, in-game observations, automatic project memory and a dashboard for linked activity. Each capability has its own release status. [Resume a saved investigation](https://addonrelay.freeddns.org/docs/handbook/your-project#resume-in-your-own-coding-agent) · [Capability status](AddonRelay/CAPABILITIES.md) · [Roadmap](AddonRelay/ROADMAP.md)

## Reproduce a result yourself

- **A mission fails to start.** Northbank’s configuration passes a structural check while its sample log identifies a mission-loading failure on line 2. [Try Northbank](https://addonrelay.freeddns.org/workspace?sample=northbank-boot)
- **A client and server disagree about a mod.** Supply two short addon lists, identify the mismatched version, and replay the comparison after changing one input. [Run the three addon comparisons](AddonRelay/ADDON_JOIN_EXAMPLE.md)
- **A vehicle appears to drive.** The public M113 simulation lets you compare moving tracks with the hull’s actual travel. It illustrates the observation a vehicle test needs. [Compare the simulated runs](https://addonrelay.freeddns.org/?run=stall&t=8#northbank-preview)
