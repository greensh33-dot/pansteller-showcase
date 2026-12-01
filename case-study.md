# Pansteller development case study

[Showcase home](README.md) · [Gameplay and Arena](gameplay.md) · [Roadmap](roadmap.md)

Spending energy lets a fleet maneuver and fight. The resulting emission can reveal its position. That decision inspired **Pansteller**, my independent, agent-assisted strategy simulation built in C# and Godot.

## Requirements and design goals

- **Make power and doctrine readable.** Players should be able to weigh acting now against giving away their position, then issue fleet orders and see the consequences in the battle report. Given the same starting conditions and orders, the simulation should reproduce the outcome so a player can learn from it.
- **Let exploration unlock real choices.** A player can know two star systems exist while the route between them remains hidden and unavailable for travel. A survey can reveal a route and make it an option when other travel conditions are met. Scouting matters because it changes where a fleet can actually go.
- **Make paid work survive a restart.** When a player pays for a fleet upgrade, a reload must preserve what was paid, where the fleet is being serviced, and how much work remains. Charging twice or resetting progress would turn a planned period of downtime into an unexpected setback.

## Current development

The internally playable **Frequency War** theater spans five star systems. Players can survey, secure supply routes, claim sites, and build infrastructure. They can watch battles and issue standing orders or let the game resolve them. Survivors bring damage back to the campaign, where players can repair, refit, and redeploy them. The automated baseline exercised both factions on the same Release build, covering opening and battle return, servicing, redeployment, campaign history, and fresh-process reload.

### Arena play

The internal Arena offers two ways to play a standalone battle.

- **Authored scenarios.** Choose a prebuilt battle and play its configured matchup.
- **Custom matchups.** Set up an open clash by choosing the sides and fleet size for each.

In either format, pause or step through combat, issue Hold, Press, or Withdraw orders, and review the after-action report. Reuse the same setup and seed to compare how different orders affect the outcome.

![Isolated route-discovery test. Before discovery, both Frontier and Anchor are visible with no connecting link. After discovery, one admitted link connects them and travel is available.](assets/pansteller-route-discovery.png)

*Isolated test evidence. This diagram summarizes the Iron Hegemony map check. Both systems stayed visible before discovery. Admitting the active route exposed the connection and enabled relocation in the test. The full galaxy’s live map and routing are still in development.*

| Requirement | Evidence |
| --- | --- |
| Readable orders and reproducible battles | **Exercised in the internal game.** Automated playthroughs issued orders during watched battles and reproduced tactical outcomes and campaign settlement records for the two factions. |
| Route discovery changes travel options | **Verified in isolated testing.** Two known systems remained visible while their undiscovered connection stayed off the map and offered no relocation. Explicit discovery exposed the expected connection in a separate positive check. **Open:** integrating that behavior into the full galaxy map and routing. |
| Paid upgrade survives reload | **Exercised in the internal game.** The Iron Patrol committed a paid refit, completed the work through ordinary campaign actions, and redeployed. A fresh process reopened the saved result. |

**One engineering example.** I directed the project to use playthrough findings to prioritize fixes. During an automated run, Codex found that a patrol with three prior losses could preview a paid refit but could not commit it. The game failed to put the survivors into the required shipyard downtime. Codex diagnosed and corrected that transition, then compared saved campaign state before payment, during work, and after completion. The reserve went from six service units to zero on commitment. Later gains matched ordinary route income, and the payment record stayed consumed throughout. The fleet completed the refit and redeployed. A subsequent tactical return and fresh reload preserved the completed order and prior losses, with no additional refit debit. The upgrade advanced the fleet’s recorded drive rating while each ship kept its installed drive. My manual retest remains open.

## Future roadmap

The v1 goal is a real-time-with-pause strategy game spanning roughly **1,000 star systems**, with the **Free Worlds Compact** and **Iron Hegemony** as its two selectable factions. The next stages bring the generated galaxy, faction-specific map knowledge, and compatible saves into live play. Exploration should open routes that supply fleets and settlements. Production should turn those supply lines into usable forces, diplomacy should shape access and trade, and tactical results should change what each faction can do next. The larger campaign still needs content, balancing, accessibility, and playtesting.

Later plans include additional playable civilizations as their content and controls mature. Species catalogs, deeper ground combat, and expanded mod tooling are design directions that still need scope or activation decisions. Data-driven mod support is already a development requirement. The game is in internal development, with no public playable sample.
