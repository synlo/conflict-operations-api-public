# Investigate a client and server addon mismatch

A player says they cannot join after a mod update. First check whether the client and server list the same addon IDs and versions in the same order. This exercise gives a coding assistant enough information to answer that question before anyone reinstalls a mod or changes a live server.

The two IDs below are fictional. No Workshop download, game account or access to a server is needed. Use the public companion with a local MCP client, such as Claude Code. [Connect the companion](AGENT_GUIDE.md#try-northbank-with-claude-code)

## 1. Find the version difference

Ask your assistant to call `compare_addons` with these arguments and report which side has which version.

```json
{
  "client": [
    {"id": "00000000000000A1", "version": "1.0.0"},
    {"id": "00000000000000B2", "version": "2.0.0"}
  ],
  "server": [
    {"id": "00000000000000A1", "version": "1.0.0"},
    {"id": "00000000000000B2", "version": "2.1.0"}
  ]
}
```

The reference run returned **`issue`**. The second addon was present on both sides. Its client version was **2.0.0** and its server version was **2.1.0**. That observation identifies one discrepancy a maintainer can investigate without guessing which package a player should install.

## 2. Replay two controlled changes

For each row below, start again from the example above. Keep the server list intact and call the same tool.

| Single change to the client list | Observed status | Finding |
| --- | --- | --- |
| Remove the entire second client entry. | `issue` | The addon ending in `B2` was reported missing on the client. |
| Keep both entries and change the second client version to `2.1.0`. | `ok` | Both entries matched by ID, version and order. |

These three cases were run on November 29, 2026 with the public **0.3.0** companion over local stdio MCP. The companion and sample archives matched the checksums in the public download manifest. All three observations concern the submitted lists. [Get the release and verify its checksums](https://addonrelay.freeddns.org/downloads/manifest.json)

## 3. Hand the next test to a person

A maintainer could hand off the corrected example in three sentences.

> Both submitted lists now contain the same two IDs, versions and order. The first comparison showed the client on 2.0.0 for the second addon while the server listed 2.1.0. We changed only the example client entry. A fresh multiplayer join is still untested.

For a real report, collect fresh lists from the affected client and intended server build, compare again, then have the player join and spawn. Record the platform, the result they actually saw, and any remaining error in reviewed, non-sensitive language. A matching list alone establishes neither the installed package bytes nor a successful join. [How to carry a reviewed finding into your next session](https://addonrelay.freeddns.org/docs/handbook/your-project#resume-in-your-own-coding-agent)
