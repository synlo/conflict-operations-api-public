# Conflict Operations API

Conflict Operations API is the framework behind our persistent Cold War campaign on Everon for **Arma Reforger**. Up to 128 players on PC, Xbox and PlayStation can fight for the US or Soviet side. Infantry, armor, aviation and the crews bringing up supplies all share the same battlefield.

[Play on Everon](https://reforger.armaplatform.com/workshop/214D2C8E8B057F3C) · [Try the supply run](#try-the-supply-run) · [Join the Discord](https://discord.gg/JhcPQbXdEB)

![Conflict Operations campaign artwork for Cold War Everon](assets/conflict-operations-everon.png)

## Try the supply run

Two trucks reach Morton. The first driver radios in twice. **How many crates does the depot actually have?**

This fictional example starts the depot with 10 crates. The first truck brings 8 and the next brings 4. Each delivery gets a receipt ID. A second call with the same ID and count adds nothing. If the driver reports a different count for an existing receipt, the example flags the discrepancy and keeps the original entry.

From the repository folder, run this with Python 3.9 or newer. The example works offline and uses only Python's standard library.

```sh
python3 examples/supply_receipts.py
```

```text
Morton depot opens with 10 crates.
RUN-01 | received 8 crates | 18 in stock
RUN-01 | repeat report | 18 in stock
RUN-02 | received 4 crates | 22 in stock
```

**Try one change.** In `reports`, give the second entry the ID `RUN-03` and run it again. Now the second call represents a separate delivery of 8 crates, and the depot finishes with **30**. The example keeps its receipts in memory for one run. [Read the complete example](examples/supply_receipts.py).

## On the horizon

Convoys on the roads, aircraft overhead and reinforcements arriving while your squad is already out on an objective. That's the next chapter we're building for Everon. We share previews and release announcements in the [community Discord](https://discord.gg/JhcPQbXdEB).

## For mod authors and server owners

If you're trying to figure out why a mod or a server is misbehaving, AddonRelay is our public collection of diagnostic tools. [Explore AddonRelay](https://addonrelay.freeddns.org/).

For campaign ideas or questions, find `@ohhsyn` on Discord. See [community feedback](CONTRIBUTING.md) for bug reports and showcase corrections.

This repository contains the public showcase and the standalone teaching example. The campaign framework is developed privately. [Rights notice](NOTICE.md).
