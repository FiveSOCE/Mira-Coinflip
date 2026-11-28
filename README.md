# Mira-Coinflip

Player-to-player 50/50 coinflip games for the Mira Paper server suite.

Mira-Coinflip is designed for item wagers, matched Vault-backed money wagers, escrowed stakes, player-controlled self-exclusion, match history and secure reward collection.

## Downloads and compatibility

| Server target | Java | Final JAR name | Download |
| --- | --- | --- | --- |
| **Paper 1.18.2** | 17 | `MiraCoinflip_1.18.2.jar` | [Download 1.18.2 JAR](https://github.com/FiveSOCE/Mira-Coinflip/releases/download/dev-1.18.2/MiraCoinflip_1.18.2.jar) |
| **Paper 1.21.11–26.2 / modern target** | Java 21 baseline; Paper 26.2 may require Java 25 | `Mira-Coinflip-26.2-0.1.0-dev.jar` | [Download modern JAR](https://github.com/FiveSOCE/Mira-Coinflip/releases/download/dev-26.2/Mira-Coinflip-26.2-0.1.0-dev.jar) |

**Build status:** Version-specific direct links are provided where published. A GitHub Actions or Releases link means the corresponding versioned JAR has not been verified. Compilation alone does not establish in-game compatibility; intermediate versions 1.19–1.21.10 remain unverified unless specifically documented.

**Installation:** Back up plugin data, remove older JAR copies and install only the build matching your server. Never install both builds together.

[Legacy source](https://github.com/FiveSOCE/Mira-Coinflip/tree/compat/1.18.2) · [Modern source](https://github.com/FiveSOCE/Mira-Coinflip) · [All releases](https://github.com/FiveSOCE/Mira-Coinflip/releases)


## Development status

**v0.1.0-dev** — development foundations for Paper/Minecraft **26.2** (Java 25) and **1.18.2** (Java 17).

**Not production ready.** The current development code provides the `/cf` lobby placeholder and persistent self-exclusion. Wager creation, escrow, rolling, payouts, history and collections are **not implemented or enabled**. Development JARs are available, but no production-ready gameplay release has been verified.

[View releases](https://github.com/FiveSOCE/Mira-Coinflip/releases)

## Requirements

- Paper 26.2 with Java 25, or Paper 1.18.2 with Java 17, depending on branch
- Vault and a Vault-compatible economy provider for planned **money** wagers
- No MiraCore dependency
- No economy dependency for planned **item-only** wagers

## Coinflip Games

A game is designed to support:

- a single creator and a single challenger
- exactly 50/50 winning odds
- item wagers of up to 10 inventory items per player
- creator approval of a challenger's proposed item offer
- money stakes matched exactly 1:1
- locked, persistent escrow before a listing becomes available
- game cancellation and return of uncommitted stakes
- a rolling animation that reveals, but cannot alter, the selected winner
- persistent winning-item storage and safe later collection
- history, wins, losses and calculated win percentage
- recovery of pending games and settlements after server restarts or crashes

Settlement must be idempotent and recovery-safe to avoid duplicate payments or lost stakes. The gameplay features above are **planned**, not yet released.

## Money Coinflips

Players will create money listings with `/cf <amount>`. The challenger must match the exact amount. Money is intended to enter escrow before the listing or acceptance commits.

Vault integration must fail safely if the economy provider is unavailable.

## Item Coinflips

Players will use `/cf hand` to choose up to 10 inventory items. Challengers can propose item offers, with the original creator required to approve the precise offer before the game rolls.

Won items will be retained in persistent storage until collected using the GUI or `/cf collect`.

## Self-Exclusion

Players can self-exclude from coinflip participation with:

```text
/cf exclude <days>
```

The minimum duration is **10 days**. Longer exclusions are supported and an existing exclusion cannot be shortened.

Self-exclusion records are stored in:

```text
plugins/Mira-Coinflip/self-exclusions.yml
```

This is implemented in the development branches.

## Commands

| Command | Permission | Purpose |
| --- | --- | --- |
| `/cf` | `miracoinflip.use` | Opens the coinflip lobby GUI (placeholder implemented). |
| `/cf hand` | `miracoinflip.use` | Creates an item coinflip (planned). |
| `/cf <amount>` | `miracoinflip.use` | Creates a matched money coinflip (planned). |
| `/cf collect` | `miracoinflip.use` | Collects stored winnings (planned). |
| `/cf cancel` | `miracoinflip.use` | Cancels an open game and refunds escrow (planned). |
| `/cf history` | `miracoinflip.use` | Shows match history and win percentage (planned). |
| `/cf exclude <days>` | `miracoinflip.use` | Sets self-exclusion for at least 10 days (implemented). |

## Permissions

| Permission | Default | Purpose |
| --- | --- | --- |
| `miracoinflip.use` | Everyone | Access to Mira-Coinflip commands. |

There are no administrative commands for influencing winners or changing the odds.

## Data Files

```text
config.yml          - plugin settings and message configuration
self-exclusions.yml - persistent self-exclusion end dates
```

Persistent match escrow, history and reward queues are planned but are not yet stored by the development implementation.

## MiraCore Integration

Mira-Coinflip is **standalone** and does not require MiraCore.

## License

Copyright © 2026 FiveSOCE. **All Rights Reserved.**

[View LICENSE](https://github.com/FiveSOCE/Mira-Coinflip/blob/feature/coinflip-26.2/LICENSE).

## Dependencies and installation

- **Required:** No mandatory plugin dependencies declared; matching Paper version and Java runtime.
- **Optional integrations:** Vault.
- Back up plugin data, remove old JARs, and restart after installing the appropriate release.
