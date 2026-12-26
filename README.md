# 7 days to die server hosting xbox: Crossplay Rules, Real Costs and Which Plan to Buy

If you want **Xbox Series X|S players to share a server with Steam players**, buy for the crossplay rules first and the advertised slot count second. A 16-slot PC package does not give you a 16-player Xbox server.

On 7d2d.net, that makes **Plan M at $9.99/month the sensible starting point**. Plan S costs less, at $5.99/month, but the company explicitly describes it as PC-only. Plan M supports a freshly generated 8K map and gives PC groups up to 16 slots; switch crossplay on and the whole group—PC, PS5 and Xbox combined—is capped at eight.

I earn a commission if you buy through my links. That does not change the recommendation: for a small vanilla Xbox crossplay group, Plan M is the right 7d2d.net tier, while larger groups and heavy mod users should look elsewhere.

👉 [Start at 7d2d.net and select Plan M for an Xbox crossplay server](https://7d2d.net?fpr=li-878011)

## 7d2d.net plans and monthly prices

The company publishes four monthly price tiers. Its public pages clearly document Plan S and Plan M, while giving less detail about the two larger tiers, so I have not invented slot or RAM figures for them. All four amounts below come from 7d2d.net’s own published plan pricing; confirm the final configuration shown at checkout before paying.

Plans renew for the selected billing period until cancelled. The 8K-plan page states monthly billing and “cancel anytime.”

| Plan | Price and billing | What matters for Xbox | Buy |
| --- | ---: | --- | --- |
| **Plan S** | **$5.99/month** | Eight PC slots and fresh random worlds up to 6K. Described by 7d2d.net as **PC-only**, so do not buy it for console crossplay. | [ Open 7d2d.net to review Plan S](https://7d2d.net?fpr=li-878011) |
| **Plan M** | **$9.99/month** | Fresh random generation up to 8K and 16 PC slots. This is the company’s recommended starting tier for PS5/Xbox crossplay, with crossplay capped at eight total players. | [ Choose Plan M on 7d2d.net for Xbox crossplay](https://7d2d.net?fpr=li-878011) |
| **Higher tier above Plan M** | **$17.99/month** | More capacity than Plan M. Useful mainly for a larger PC group or more demanding setup; it does not remove the eight-player crossplay cap. Check its exact slots, RAM and map options on the live plan page. | [ Compare the larger plans on 7d2d.net](https://7d2d.net?fpr=li-878011) |
| **Highest published tier** | **$29.99/month** | The top published price tier. Worth considering only when your PC workload justifies it. A vanilla crossplay group still cannot exceed eight players or use mods on console. | [ Review all four tiers on 7d2d.net](https://7d2d.net?fpr=li-878011) |

A practical way to choose:

- **Two to eight players on Xbox, PS5 and PC together:** Plan M.
- **Six PC players wanting a fresh 8K random world:** Plan M; Plan S’s random-world generator stops at 6K.
- **PC-only group happy with Navezgane, a stock map or random generation up to 6K:** Plan S may be enough.
- **More than eight people all playing at once, with Xbox included:** no plan solves that. Move the whole group to PC, or run separate PC and console games.
- **Darkness Falls, Undead Legacy or another overhaul, with Xbox players joining:** that combination does not work on a console-joinable server. Run the overhaul on a PC-only server.

All purchase links above use the tracked 7d2d.net address. Once there, select the plan name in the table rather than relying on whichever package is preselected.

## Which Xbox consoles work?

The modern console version is for **Xbox Series X|S**. It can share a server with:

- Steam on PC
- PS5
- Other modern PC clients through the game’s Epic Online Services crossplay system

It does **not** include the discontinued 2014 Xbox One build. That older version is effectively a separate game. Xbox Series X|S and Xbox One crossplay is therefore not something a better hosting plan can unlock. The same applies to PS4, and there is no Nintendo Switch version of the current game.

Crossplay on dedicated servers arrived with **V2.0 “Storm’s Brewing” in June 2025**. Since then, PC, PS5 and Xbox Series X|S players have been able to share a properly configured server. That is different from simply renting an “Xbox server”: in practice, you are renting a compatible PC dedicated server and configuring it for crossplay.

## The crossplay settings that actually decide whether Xbox players can join

An eight-slot package is only the beginning. The server also has to satisfy The Fun Pimps’ crossplay rules. A console will not appear able to join merely because its players have the same game version.

In `serverconfig.xml`, the crossplay-relevant settings are:

| Setting or condition | Required value |
| --- | --- |
| `ServerAllowCrossplay` | `true` — it is not enough to assume this is enabled by default |
| `EACEnabled` | `true` |
| `ServerMaxPlayerCount` | `8` or less |
| Mods | None in the active server `Mods` setup; keep the server vanilla |
| `ServerVisibility` | `2` for a public server |
| `IgnoreEOSSanctions` | `false` |
| World size | **8192 or smaller** for console crossplay |
| Game branch | Use the **stable** build, not experimental |
| Network protocols | Do not disable `LiteNetLib`; console clients use it |

Also check that your crossplay configuration does not set console-unsupported sandbox values. Crossplay providers summarize this as keeping settings within what the console version supports. The number of slots alone is not a compatibility test.

Port 26900 is the game’s default `ServerPort`, but you normally do not need to forward ports yourself on a rental. Use the connection address and port supplied in the hosting panel. For consoles searching by server name, public visibility is especially important.

### How an 8K world fits into these rules

An **8K world means 8192 × 8192 blocks**, which is the maximum world size for console crossplay. It is not too large by itself. An 8192 map is approximately 78% larger in area than a 6144 map, which matters when six people spread out to loot and then meet for horde night.

Two details prevent expensive mistakes:

1. **Plan S’s 6K restriction is about fresh random-world generation.** A compatible named prebuilt map is a separate option; check which stock worlds your build offers before paying for more capacity.
2. **A world seed is not a world save.** A seed can reproduce terrain generation, but it will not restore your base, inventory, vehicles or explored map. Moving an existing PC world requires migrating the compatible save and map files, with a backup made first.

For a fresh 8K server on Plan M, choose random generation, set the world size to **8192**, record the seed, and start it before inviting everyone. Join once yourself to verify that the map and game version are right.

## Setup: from checkout to your Xbox friend joining

1. **Rent Plan M rather than Plan S.** Even if there are only two console players today, Plan S’s PC-only positioning makes it the wrong starting point for this job.
2. **Choose the closest sensible region and a server name you can find easily.** Avoid an extremely generic name if you plan to locate the server through console search.
3. **Match the stable game build.** Everyone’s client version must match the server. Keep the server on stable for crossplay, and do not let an experimental update strand the group.
4. **Create the world before making mod changes.** Pick Navezgane, a compatible prebuilt world or RWG. For RWG, set 8192 at most and save the seed.
5. **Apply every crossplay requirement together.** Enable `ServerAllowCrossplay` and EAC, keep slots at eight or fewer, remove mods, keep `IgnoreEOSSanctions` at `false`, make the server public and use supported sandbox settings.
6. **Restart and test from a PC client first.** Confirm that the server loads the intended world, allows the expected number of players and has no startup errors.
7. **On Xbox, open Join a Game and search for the exact server name.** Do not rely solely on an IP address supplied by a PC panel.
8. **Only after it works, invite the rest of the group.** Test one Steam player and one Xbox player together if cross-platform play is the whole reason you rented.

If nobody can find it, check public visibility and the exact server name before touching world settings. If Steam players can join but Xbox players cannot, check the crossplay-specific restrictions: eight players total, vanilla files, EAC on, world at most 8192, stable branch and crossplay explicitly enabled.

If someone is kicked after joining, compare game versions, server branch, password and EAC status. A Steam branch mismatch is also a common reason a server “disappears” after an update.

## V3 settings: do not follow an outdated configuration tutorial blindly

V3.0, **“Dead Hot Summer,”** went stable on **June 29, 2026**, for PC and current consoles together. It introduced roughly **150 sandbox options** and presets covering difficulty, zombie behaviour, loot, blood moons and other world rules.

For server owners, the important consequence is that many older instructions are now incomplete. Gameplay settings that used to be edited as individual XML properties can now be governed through sandbox settings and a generated **SandboxCode** placed into the server configuration. Ports, password, player cap and crossplay server properties remain server configuration concerns.

PingPerfect offers a free online Sandbox Code Generator that can build and preview those settings without launching the game. You do not have to buy hosting there to use that kind of generator: generate the code, then paste it into the appropriate setting on your own server. Keep a copy of the working configuration before changing difficulty or blood-moon rules mid-world.

Also be careful with older hosting pages that still tell you loot, XP and difficulty are all ordinary `serverconfig.xml` fields. Those pages may describe an older game branch. The safest rule is simple: match the server software, client build and documentation version before editing.

## What mods and overhauls do to an Xbox server

Console players cannot join a modded dedicated server. Removing one small modlet is not a crossplay loophole; the crossplay setup is expected to be vanilla.

That creates a real choice:

- **Same world with Xbox friends:** vanilla, EAC on, crossplay on, eight players maximum.
- **Darkness Falls, Undead Legacy or a larger overhaul:** PC-only server, with matching client files where required and a compatible game version.

7d2d.net promotes one-click installation for overhauls such as Darkness Falls and Undead Legacy. That is useful for a PC group, but it does not make those overhauls compatible with Xbox players. Overhauls can also lag behind a game update. If you buy hosting primarily for one overhaul, confirm that the pack supports your chosen server version before paying; being able to roll the server back to an older branch only helps if the host permits it and every PC player uses that branch too.

Higher plans are not a way around this restriction. Plan M’s 16 PC slots and a $29.99 tier both become eight-player vanilla servers when console crossplay is active.

## How 7d2d.net compares on price and features

The cheapest advertised number is not necessarily an equivalent Xbox crossplay setup. These are published prices and limits, not a claim that every provider performs identically:

| Provider | Published entry information | Crossplay picture | Who it may suit |
| --- | --- | --- | --- |
| **7d2d.net** | Plan S $5.99/month; Plan M $9.99/month | Plan M is the documented crossplay starting point; eight players total, vanilla, up to 8K | Small crossplay groups wanting 8K and simple plan choice |
| **GPORTAL** | Xbox hosting advertised from **$3.85**; console plans 6–8 slots | PC, PS5 and Xbox crossplay; PC participation in crossplay limited to eight slots | Buyers prioritizing the lowest advertised entry price, large backup allocation and broad provider scale |
| **Host Havoc** | 8 slots at **$10/month** in the page configuration | Crossplay supported under eight-slot, EAC, vanilla and world-size limits | Buyers who want its TCAdmin-based panel and one-click PC mod installers |
| **RespawnHost** | 4 GB at **€7.99/month**; 8 GB at **€15.99/month**; pay-per-use also offered | PC, PS5 and Xbox crossplay, with eight-slot vanilla rules | Groups that play irregularly and can save money by stopping the server when idle |
| **PingPerfect** | From **$15.26/month** | Crossplay for Xbox Series X | S and PS5 under the same eight-player vanilla conditions \| PC modpack users, version rollback needs and buyers wanting extensive control tools |
| **berrybyte** | **$5.95/month** for its smallest one-player, 6 GB plan; $19.95 for 24 PC slots and 8 GB | Explicitly states the eight-player, vanilla, EAC and crossplay requirements | PC groups wanting clear memory allocations and included migration help |

GPORTAL’s $3.85 headline deserves a direct comparison at checkout: verify the slot count, rental duration and whether the selected configuration is the one you need. A very low entry price can still be the better deal, especially if GPORTAL’s interface, backup storage or support model suits you. Its 6–8 console-slot structure and 50 GB backup space are genuine advantages for some buyers.

RespawnHost’s pay-per-use model can beat every flat monthly price for a group that only plays for a few hours each week. Its published example says a server must run roughly **seven hours a day** before its prepaid option becomes the better value. The trade-off is discipline: you need to stop the server when nobody is playing.

## The uncomfortable part about 7d2d.net

7d2d.net’s advantages are clear: low published prices, a crossplay-oriented Plan M, 8K world support and one-click PC overhaul options. Its independent reputation is much less clear-cut, and you should factor that into a purchase rather than discover it after renewal.

On the Trustpilot page captured in June 2026, **7d2d.net had a 2.4 rating from 13 reviews**. That is a small sample, so it is not a precise measurement of every customer’s experience. Still, the complaints are specific and repeat concerns you should take seriously:

- A cluttered or confusing control panel, with ordinary functions buried in menus
- Complaints about lag, crashes or instability
- Slow, unhelpful or poorly handled support responses
- Difficulty getting refund issues resolved

Older Reddit comments describe similar support and stability frustrations, although they are anecdotal and some date back years. I would not treat them as proof of how every server runs today. They are enough to say that **7d2d.net is not the cautious choice for a community that cannot tolerate downtime**.

Its comparison page also openly says it ranks itself first, while positioning itself as cheaper and fan-site-oriented rather than enterprise-scale. It describes its support as English-only and its regional footprint as smaller than Nitrado’s. Those are sensible limitations to know before ordering if your group needs multilingual help or a location in Asia or South America.

My honest buying advice is therefore conditional:

**Buy 7d2d.net Plan M when** your group is eight or fewer, everyone can play vanilla on stable, your budget matters, and you are comfortable testing a small provider. Keep your own world backups and verify that you can tolerate the panel before committing to anything beyond monthly billing.

**Pay more elsewhere when** you are hosting a public community, need dependable escalation for a non-technical owner, require specific international locations or multilingual support, or cannot afford lost playtime during a horde-night weekend.

👉 [Open the tracked 7d2d.net page and review Plan M before ordering](https://7d2d.net?fpr=li-878011)

## Backups, renewal and avoiding an annoying bill

The advertised price is only half of the ownership cost. Your time spent migrating or rebuilding a broken world is the other half.

Before any update or mod experiment:

- Download or otherwise secure a real backup of the save, not just the seed.
- Record the server configuration and SandboxCode that worked.
- Confirm the client branch everyone will use.
- Keep a separate copy of your own admin settings so you can rebuild them elsewhere if needed.

For a crossplay-only world, use monthly billing initially. Four to eight real sessions will tell you more about stability, panel usability and support than a sales page can. Check the renewal date in the dashboard and cancel in advance if the server is not earning its monthly cost. Do not assume a refund will be easy simply because another host advertises a money-back period; 7d2d.net’s public pages cited here do not give me a verified refund guarantee I can promise you.

## The short decision

For the search **“7 days to die server hosting xbox,”** the answer is not an expensive 16- or 32-player package. It is a compliant dedicated server with **Xbox Series X|S support, eight total crossplay slots, vanilla files, EAC enabled, public visibility, stable game files and a world no larger than 8192**.

7d2d.net’s **Plan M at $9.99/month** is the tier I would choose for that exact job. Plan S is cheaper but aimed at PC-only play. Spending more at 7d2d.net only makes sense for the PC side of your group, because the larger price tiers do not buy more console crossplay capacity.

👉 [Rent Plan M from 7d2d.net for an eight-player PC, PS5 and Xbox crossplay world](https://7d2d.net?fpr=li-878011)
