# AddonRelay for Arma Reforger

AddonRelay helps mod authors and community server admins answer a familiar question: *my configuration checks out, so why won’t the mission start?* Try a public example in your browser, or connect Claude Code to the same sample on your own computer.

**[Try the failed-boot example](https://addonrelay.freeddns.org/workspace?sample=northbank-boot)** · **[Connect Claude Code](Docs/AddonRelay/AGENT_GUIDE.md#try-northbank-with-claude-code)** · **[Read the handbook](https://addonrelay.freeddns.org/docs)**

[![AddonRelay’s Northbank example. A startup error on line 2 identifies a mission header the server could not read.](https://addonrelay.freeddns.org/brand/share-home.jpg)](https://addonrelay.freeddns.org/workspace?sample=northbank-boot)

## Try the Northbank investigation

Northbank is a small fictional addon supplied with the public companion. The browser example runs on the sample files without an account. You can reproduce the same investigation with the downloadable project and a local MCP client.

| Question | What the public sample shows |
| --- | --- |
| Is the server configuration valid? | The configuration passes the structural check. It names a mission in the expected format. |
| Where did startup fail? | Line **2** of the sample startup log reports that the server could not read the mission header. The final line only reports that startup failed. |
| How would you prove a repair? | Check that the intended mission is in the installed package, then start the same build again. A fresh log that reaches the game with that mission supplies the missing evidence. |

There is also a **26-second M113 simulation**. Switch between the stuck and passing runs at the same timestamp. In both runs the tracks turn. Watch the hull against the painted start line to see which vehicle actually moved. [Compare the two runs](https://addonrelay.freeddns.org/?run=stall&t=0#northbank-preview)

## Use it with your own project

- **Server admins** can inspect a selected log, check a configuration or compare client and server addon lists in the free browser workspace. [Open the workspace](https://addonrelay.freeddns.org/workspace)
- **Mod authors** can locate the file that declares a script symbol or references a resource, then check it in the active Workbench project. [Get the companion and sample project](https://addonrelay.freeddns.org/downloads)
- **Claude Code and other local MCP clients** can use six read-only tools on a project folder you select. Start with Northbank and ask for the exact finding and the next test. [Follow the worked example](Docs/AddonRelay/AGENT_GUIDE.md#try-northbank-with-claude-code)

## Where the project comes from

We built AddonRelay while maintaining **Conflict Operations**, a public Arma Reforger crossplay campaign on Everon. The release history shows the kinds of questions modders face. Version **2.4.11** added a shuttle’s response to crossing aircraft. Version **2.4.12** addressed what happens to the original crew when an AI squad recovers a vehicle. Both are behaviors a player can observe in a running game. [Read the campaign release history](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C/changelog)

On November 29, 2026, Bohemia’s Workshop displayed **452 downloads** for the **Conflict Operations Runtime**. Its Everon scenario lists **128 player slots**. These figures describe the game addon and the capacity of its scenario. [Runtime listing](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C) · [Everon scenario](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C/scenarios)

## Availability and contributions

The browser workspace and local diagnostic companion are available today. The broader public integration for native Workbench runs, automated recovery, persistent project knowledge and a linked activity dashboard is on the roadmap. The implementation is maintained privately. This repository publishes the guides, examples and supported integration contract. [Capability status](Docs/AddonRelay/CAPABILITIES.md) · [Roadmap](Docs/AddonRelay/ROADMAP.md) · [Privacy](Docs/AddonRelay/PRIVACY.md) · [Rights notice](NOTICE.md)

If an example gives a different result on your setup, include the companion version, the public sample you used, and what you observed. Reviewed examples and documentation corrections are welcome. [Contribute](CONTRIBUTING.md) · [Report a documentation issue](https://github.com/synlo/conflict-operations-api-public/issues) · [Report a security concern](SECURITY.md)

## Optional Discord release announcements

Maintainers can send a public GitHub release to a text channel in the Conflict Operations Discord. The announcement includes the release title, tag, link and a link to the sample investigation in the browser. It uses a standard GitHub-hosted runner, which is free for public repositories.

1. In Discord, open **Server Settings → Integrations → Webhooks**. Create a webhook for the announcements text channel and copy its URL.
2. In this GitHub repository, open **Settings → Secrets and variables → Actions → New repository secret**. Name it `DISCORD_RELEASE_WEBHOOK` and paste the URL there. Keep the URL out of issues, releases and source files.
3. With GitHub Actions enabled, publish a stable release under **Releases → Draft a new release**. The workflow posts when the release is published. Drafts, prereleases and routine commits produce no announcement. Removing the secret turns delivery off.

If a delivery fails, check the channel before rerunning the job to avoid a duplicate. [Discord webhook setup](https://support.discord.com/hc/en-us/articles/228383668-Intro-to-Webhooks) · [GitHub Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions)
