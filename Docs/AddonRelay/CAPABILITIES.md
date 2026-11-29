# Capability status

The [public browser workspace](https://addonrelay.freeddns.org/workspace?sample=northbank-boot) and [downloadable diagnostic companion](https://addonrelay.freeddns.org/downloads) are available. The remaining rows identify which parts of the broader framework still need their own public release.

| Capability | Status |
|---|---|
| Browser checks on selected files | Available in the public workspace. The Northbank sample runs without an account. |
| Local stdio MCP connection | Available in the diagnostic companion. The [Claude Code example](AGENT_GUIDE.md#try-northbank-with-claude-code) includes reference results for version 0.3.0. |
| Symbol and resource lookup | Implemented read-only tools within the selected project. |
| Workflow guidance, log/configuration checks, addon-list comparison | Implemented read-only tools with bounded inspection scope. |
| Local use without an AddonRelay key | Existing diagnostic path; omit legacy hosted settings. |
| Complete standalone native framework installer | Planned; not supplied by this repository. |
| Supported Workbench execution and interruption recovery | Planned public integration, requiring its own qualification. |
| Supported in-game diagnostic actions | Planned public integration; each action needs its own compatible runtime and observed result. |
| Persistent project Brain | Planned public integration. |
| Supporting setup/diagnostics CLI | Planned; no general CLI commands are announced here. |
| Responsive browser project dashboard | Planned: project activity, result scope, freshness, usage, credits and connections on computers/phones. |
| Scoped agent/backend activity connection | Planned; supported fields and permissions will be published with acceptance. |
| Separate desktop GUI | Not required for the intended product. |
| New public dashboard/account access | Closed pending account, privacy, isolation and browser acceptance. |
| GitHub and Google sign-in | GitHub is the initial public account direction; Google is an additional planned option. Public registration and account linking are not established by these docs. |
| Hosted paid investigations and billing | Closed; qualified independently from monitoring. |
| Optional monthly plan | Future consideration after prepaid service delivery, costs and recurring value are established; no plan or price announced. |

## What a result means

The six existing tools are `find_symbol`, `resolve_resource`, `guidance`, `diagnose_log`, `check_server_config`, and `compare_addons`. Their actual arguments and connection instructions are in the [agent guide](AGENT_GUIDE.md).

A static finding does not establish a successful native compile, runtime behavior, multiplayer compatibility, or a repaired defect. Current local report records use `engine-not-tested`. Read coverage and limitations with the result.

No complete controller source, Brain implementation, private corpus, game addon, provider bundle, or production access is distributed by this documentation repository.

The intended customer journey is one supported agent connected to a selected addon, a scoped result retained for later use, and that same result visible through an explicitly linked browser dashboard. Successful private development work does not by itself qualify that journey for unrelated customer projects.
