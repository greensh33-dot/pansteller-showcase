# Gameplay and Arena

[Showcase home](README.md) · [Development case study](case-study.md) · [Roadmap](roadmap.md)

## The Frequency War

The current internal campaign is an authored five-system theater. It puts the Free Worlds Compact and Iron Hegemony in a contested region where scouting, infrastructure, and fleet losses affect what each faction can do next.

- **Explore and secure routes.** Survey systems, reveal opportunities, and keep supply lines open. A system can be known before the route to it has been discovered.
- **Build and recover.** Use claims and infrastructure to support operations. Repair surviving damage, commit a fleet to shipyard work, and redeploy when it becomes available.
- **Watch or resolve engagements.** During a watched battle, pause to read the report and issue fleet orders. Unwatched engagements run through the deterministic combat engine. The campaign then records the outcome, including damage and losses.

## Arena play

The internal Arena runs standalone battles with two setup options.

- **Authored scenarios.** Pick a prebuilt battle with a configured matchup.
- **Custom matchups.** Build an open clash by choosing the sides and fleet size for each.

Pause or step through a battle, issue **Hold**, **Press**, or **Withdraw**, and review the after-action report. Reuse the same setup and seed to compare orders under reproducible starting conditions.

## Design principles

**Power creates a tradeoff.** Using Bender Energy helps a fleet act and can produce a detectable emission. Standing orders guide ships between decisions, so timing and positioning matter.

**Knowledge changes what you can do.** Two systems can appear on a map without a travel link between them. The [route discovery diagram](case-study.md#current-development) illustrates an isolated map test for the wider galaxy. Live galaxy integration remains planned.

**Battle outcomes persist.** Damage and losses affect the next deployment. Paying for a refit commits resources and ties up the fleet until the work is done. The state should survive a restart without duplicate charges.
