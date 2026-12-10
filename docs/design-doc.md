# Tailor Idle Game: Design Doc v0.3

Dec 10, 2026 · @John

## Overview

You grow a one-room alterations stall into a famous fashion house by taking orders, sewing garments and hiring staff who keep sewing while you are away. It is a premium idle game for Steam, built in Godot, made by a solo developer. Anything marked **(guess)** is a placeholder for John to confirm or change.

**Working title (guess):** *Thread & Thimble*. Other options: *Idle Tailor*, *Stitch Street*, *Sew Long*.

**Pitch (guess):** "A cozy idle game where every number that goes up is a garment someone ordered."

**Design pillars**

1. **Cozy, not frantic.** No timers that punish you, no fail states. Offline progress is generous.
2. **The shop grows where you can see it.** Every big upgrade changes the shop screen: a new machine, a new worker, a bigger window display.
3. **Orders feel personal.** Customers have names, faces and small requests, so the loop reads as tailoring, not just a cookie clicker reskin.
4. **Fair premium game.** One price, no ads, no energy. A small optional shop sells cosmetics and conveniences; nothing paid is needed to reach any content (updated Dec 10: John wants a cash shop, see Monetization).

**Target player (guess):** fans of cozy and idle games on Steam (the audience of games like *Melvor Idle*, *Unnamed Space Idle* and *Cozy Grove*), who play in short bursts and leave the game open on a second monitor.

**Platform and scope:** Windows first, with Mac and Linux from the same Godot project and Steam Deck verified as a stretch goal. A 1.0 should hold about 15 to 25 hours of content to the third prestige layer (guess).

## Core loop

The player runs every step by hand at first, then hires staff who run each step automatically, so the game shifts from clicking to managing.

_(The core loop diagram from the original doc is not included in this copy.)_

**Active play (first 10 minutes):** a customer walks in with an order card ("Hem these trousers, 12 coins"). You click the cutting table, then hold the sewing machine to fill a stitch bar, then click Deliver. Early orders take 5 to 15 seconds each (guess).

**Idle play:** each station (cutting table, sewing machine, pressing iron, counter) can get a worker. A staffed station repeats its step on its own. Once every station is staffed, orders flow through the shop with no clicks, and the player's job becomes choosing upgrades and which orders to accept.

**Idle and offline play (decided):** the game must be playable almost fully idle, with the player only checking in a few times a day. While the game is closed, the shop keeps earning at its full idle rate up to a **max AFK time**: 8 hours at the start (guess), raised to 24 hours through upgrades. Past the cap, earning stops, so the cap is what brings the player back. Each check-in is short: collect the "While you were away" receipt, spend it on upgrades, leave again.

**Active play is much faster (decided):** playing by hand stacks on top of idle income, so an engaged player progresses about 3 to 5 times faster than an idle-only player (guess). The tools for that:

- **Sewing rhythm:** each click on the machine adds to a combo that boosts the whole shop's speed up to x3, and fades after a few seconds without clicks.
- **Rush orders:** high-paying orders (x5) that only appear while the game is open and expire after a minute.
- **Order picking:** choosing the best orders from the board instead of letting staff take them in order.
- **Shop boosts:** a "Sale day" button that doubles income for 60 seconds, then recharges.

Rule for balance: active play speeds things up, but nothing in the game requires it. An idle-only player reaches every unlock, just later.

**Order board:** the counter shows 3 to 5 waiting orders. Each has a garment, a fabric, a deadline-free reward and sometimes a bonus request ("use silk", "add embroidery"). Picking which orders to take is the main active decision.

## Customers and fabrics

Customers decide what pays, and fabrics decide how much: a better fabric multiplies an order's value but costs coins up front. All tiers, numbers and names below are guesses.

**Customer types**

| Customer | Unlocks at | Typical order | Pay | Twist |
| --- | --- | --- | --- | --- |
| Neighbors | Start | Hems, patches, button repairs | Low | Fast, always available |
| Office workers | Shop level 3 | Shirts, trousers, simple suits | Medium | Steady repeat orders |
| Wedding parties | Shop level 8 | Dresses, tuxedos in batches of 4 to 8 | High | One big order, many garments |
| Theater troupe | Shop level 12 | Costumes with odd requests | High | Asks for rare fabric or trims |
| Celebrities | After first prestige | Couture gowns, red carpet suits | Very high | Boosts shop fame when delivered |
| Royalty | Late game | Coronation robes | Huge | Rare event, one at a time |

**Regulars:** about 20 named customers with a portrait and a one-line personality ("Mrs. Okafor only wears green"). Serving a regular raises their loyalty, which gives a small permanent tip bonus and unlocks a short story beat. This is the main source of charm and is cheap to build as text.

**Fabric tiers**

| Fabric | Value multiplier | Source |
| --- | --- | --- |
| Cotton | x1 | Always stocked |
| Linen | x2 | Shop level 3 |
| Wool | x4 | Shop level 6 |
| Silk | x10 | Shop level 10 |
| Velvet | x25 | First prestige |
| Gold thread brocade | x100 | Second prestige |

**Sourcing:** fabric is bought in bolts from a supplier screen and used up by orders. Later, a "fabric merchant" upgrade restocks automatically so idle play never stalls on an empty shelf. Trims (buttons, lace, embroidery) are an optional second resource that add a bonus percentage to any order.

## Upgrades and progression

Progress comes from four upgrade tracks, and each new shop level unlocks the next customer type or fabric so there is always a visible next goal.

| Track | What you buy | Effect | Cost curve (guess) |
| --- | --- | --- | --- |
| Stations | Better cutting tables, sewing machines, irons | Each step takes less time | Cost x1.15 per level |
| Staff | Apprentices, then journeymen, then master tailors | Automates a station; higher ranks work faster | Cost x1.5 per hire |
| Shop | Bigger room, window display, second floor | More order slots, unlocks customers | Fixed milestones |
| Craft skills | Pattern drafting, embroidery, fitting | Multipliers on specific garment types | Bought with Reputation, see Prestige |

**Shop levels:** the shop levels up from total coins earned in the run, not coins in hand, so spending is never punished. Each level is a short celebration (new decor, a new customer at the door).

**Milestones:** every 25 levels of a station doubles its speed, the classic idle hook that gives the player a target. Achievements map onto these milestones.

**Pacing targets (guess):**

1. First worker hired within 3 minutes.
2. Every station automated within 20 minutes.
3. First prestige available around 1.5 to 2 hours.
4. Each later run reaches the previous run's peak in about half the time.

These numbers will come from a balance spreadsheet and playtests; they are targets, not math yet.

## Prestige

Prestige is "opening a new boutique": you sell the current shop, start over in a new city, and keep **Reputation**, a permanent currency that makes every later run faster.

**Layer 1: New Boutique (guess).** Available once a run has earned about 1 million coins. Reputation earned grows with the square root of lifetime coins, the usual formula that rewards longer runs without making them mandatory. Reputation buys Craft skills (see Upgrades) and each point also gives +2% to all earnings.

**Layer 2: Fashion House (guess).** After several boutiques, you can merge them into a fashion house. This resets Reputation too and grants **Prestige Labels**, which unlock celebrities, velvet and seasonal collections. This is the layer that should land around 10 to 15 hours in.

**Layer 3: Fashion Week (stretch).** A late-game seasonal event layer where you design a collection from your best garments and it is judged for a large permanent bonus. Cut this if scope gets tight.

**Cities as flavor:** each new boutique opens in a different city (Milan, London, Tokyo, Paris, New York) with its own palette, music and one rule twist, such as "wool pays double" in London. The twist keeps runs from feeling identical at low cost.

## Goals, daily orders and shop decor

Added Dec 10 at John's request, inspired by the feel of *Bobber & Brine* (a free idle fishing game John enjoys). We borrow the kinds of systems it uses, not its names, art or content: a second currency you only get by playing actively, a long list of goals, recipes and cosmetics you unlock, and trophies you show off. All of this is kept forever, across every boutique.

**Buttons 🔘, the second currency.** Earned from daily orders, goals, and lucky finds while sewing by hand (3% chance per click, guess). Never earned from idle time, so active play has its own reward. Spent on crafting special items.

**Daily orders.** Three small tasks a day, picked from a pool (sew 300 stitches by hand, sell N garments, earn N coins, hire 5 helpers, buy an upgrade, start a craft, find lucky buttons). Targets scale to the shop's current earnings. 5 to 8 🔘 each, plus 10 🔘 for finishing all three. New orders at local midnight. Later idea: a streak bonus, but with no penalty for missing a day (cozy pillar).

**Goals (long-term).** 18 goals in the prototype, such as "Sell 1,000 garments", "Open a second boutique", "Put an item in every shop slot". Each pays 🔘 and many reveal a secret special item recipe. These map straight onto Steam achievements later.

**Special items (shop decor).** The shop has five spots: window, wall, counter, floor and ceiling. You craft special items with 🔘 and a real-time wait (2 minutes to 2 hours, keeps going while the game is closed), then choose which one stands in each spot. Some items are real upgrades while on display (Dressed Mannequin +10% prices, Gramophone +15% helper speed, Grandfather Clock +2h time away, Crystal Chandelier, Golden Shears). Others are purely for looks (Flower Box, Shop Cat, Velvet Curtains, Neon OPEN sign). Because one spot holds one item, players choose between a bonus and a look they love. In the Godot build each item is one AI-drawn object placed in the shop scene, which fits pillar 2.

**Unlockables.** Five simple decor recipes are known from the start; the rest are hidden as "Secret recipe" until a goal reveals them. Later: unlockable shop themes per city and skins for the sewing machine.

## Town events

Added Dec 10 at John's request: timed events in town that make it worth playing actively while they run, because the progress is much bigger than usual. Events run on the real clock, so every player sees the same event at the same time, and they come in three lengths so there is always something soon:

| Event | Length (guess) | While it runs | Reward |
|---|---|---|---|
| 💍 Wedding Rush | 5 minutes, every 30 minutes | Hand-sewn stitches ×3 | Sew 250 stitches by hand: 10 🔘 |
| 🥂 Gala in Town | 1 hour, every 6 hours | Garments +50% price, hand-sewn stitches ×2 | Sell N garments (scales to your shop): 25 🔘 + Gala Poster (looks only) |
| 🎪 Trade Show | All weekend (Sat and Sun) | Helpers +25%; hand-sewing earns 🎀 Ribbons (10% per click, +10 per daily order) | 50 / 150 / 400 Ribbons: 10 / 25 / 50 🔘, Trade Show Rosette (+5% prices), Blue Ribbon Trophy (+10% helpers) |

**Rules:** event bonuses only count while the game is open, never in away earnings, so events reward checking in and playing. Event-only special items can't be crafted, which makes them collectibles like trophies. The Town calendar shows when each event comes next. Missing an event costs nothing (cozy pillar), and the prototype has a "try now" link to test each one.

**Later ideas (guess):** more events with city flavor (Fashion Week in Milan, a rainy-day coat rush in London), seasonal events for holidays, an event that asks for a specific garment, and rotating which weekend event appears.

## Art style and audio

The art is a flat, soft-shaded "cozy storybook" illustration style, chosen because it is the easiest style for AI image tools to produce consistently (decided). The shop is one side-view room, and every upgrade adds a new item to it.

**Why this style over pixel art:** AI image tools draw clean flat illustrations well, but they make messy, inconsistent pixel art that needs hand cleanup. Flat illustration also scales to any screen size.

**How to keep AI art consistent:**

1. Write one fixed style prompt (palette, line weight, lighting, camera angle) and reuse it word for word for every asset.
2. Generate each object on its own (a sewing machine, a customer, a bolt of silk) on a plain or transparent background, then place them in the shop scene in Godot.
3. Keep a small palette of about 12 colors and recolor assets to match if needed.
4. Avoid frame-by-frame animation, which AI does poorly. Motion comes from Godot instead: bobbing, squash and stretch, sliding coins and particles.
5. Customers are portraits on order cards, so they need one image each, not animations.

**Steam rule:** Steam requires developers to disclose AI-generated content that players see, such as art, on the store page ([Valve's January 2026 update](https://www.pcgamer.com/software/ai/steam-updates-ai-disclosure-form-to-specify-that-its-focused-on-ai-generated-content-that-is-consumed-by-players-not-efficiency-tools-used-behind-the-scenes/)). Some players skip AI-art games, so the store page should lead with the gameplay and charm.

**UI:** order cards look like paper tickets pinned to a corkboard; buttons look like sewing notions (buttons, spools, tags); numbers use a tape-measure motif.

**Window mode:** a small "desk companion" mode that shrinks the game into a strip along the bottom of the screen, a feature cozy idle players ask for.

**Audio:** lo-fi acoustic music, one track per city. Satisfying sounds for the sewing machine hum, scissors snip and a shop bell when customers arrive. Every sound gets a volume slider, since idle games run for hours.

## Monetization and Steam fit

Sell it once at $6.99 (decided), plus a small optional in-game shop (decided Dec 10, John). No ads.

**Cash shop (prototype has a fake one that charges nothing):**

| Item | Price (guess) | Type |
|---|---|---|
| Moonlight Pass: shop earns its full rate while away (free players top out at 75%) | $2.99 | One-time unlock |
| Second Craft Bench: craft two special items at once | $1.99 | One-time unlock |
| Supporter Pack: a gilded sewing machine for the shop, looks only | $2.99 | Cosmetic / tip jar |
| Pouch of Buttons (50 🔘) / Jar of Buttons (300 🔘) | $0.99 / $4.99 | Consumable |

The Moonlight Pass is where John's "full-rate idle should be very hard or paywalled" idea lives: free players reach 25% to 75% offline rate through the Night Shift skill, and only the pass gives 100%.

**Steam considerations:**

- In-game purchases must go through Steam's microtransaction API so players pay from their Steam Wallet ([Steamworks docs](https://partner.steamgames.com/doc/features/microtransactions)). One-time unlocks can instead be sold as DLC, which is simpler to build and shows up on the store page as add-ons.
- Paid games with in-game purchases get noticeably harsher reviews when the purchases feel like pay-to-progress. Cosmetic and tip-jar items are accepted well: one Steam researcher reported supporter packs bought by about 2.6% of players, with no backlash ([GamesRadar on supporter packs](https://www.gamesradar.com/games/that-is-an-usd11-000-gold-texture-steam-researcher-says-supporter-packs-make-a-lot-of-free-money-because-pc-gamers-love-to-spend-on-their-favorite-games/)).
- Risk ranking, safest first: supporter pack and soundtrack, then one-time convenience unlocks (craft bench), then the Moonlight Pass (touches the core idle loop, so some reviewers will call it pay-to-win in a paid game), then button bundles (consumable currency in a paid game is the most likely to draw "greedy" reviews).
- **Steam vs mobile (John, Dec 10):** these review risks are mostly a Steam problem, because Steam players already paid for the game. A future free-to-play mobile version could carry the full cash shop (button bundles, passes, remove-ads), since mobile players expect in-app purchases. So the plan is a light shop on Steam and a fuller one on mobile, built from the same item list.
- Recommendation for Steam (guess, John to decide): launch with the supporter pack, soundtrack and the one-time unlocks as DLC; hold off on button bundles, or price them so that playing a few days earns the same. Keep every goal, recipe and item reachable for free.

**Steam costs:** a one-time $100 Steam Direct fee per game, recouped after $1,000 in sales, and Valve takes 30% of revenue ([Steam Direct fee explained](https://www.steampageanalyzer.com/blog/steam-direct-fee-explained)).

**Launch plan (guess):**

1. Steam page up early to collect wishlists, ideally 6 or more months before launch.
2. A free demo that covers the first shop and stops at the first prestige, timed for a Steam Next Fest.
3. Launch at full price with a 10 to 15% launch discount.

**After launch:** more optional cosmetic or content DLC at $1.99 to $3.99, such as a new city with its own customers and fabrics, or a soundtrack. Free updates for balance and quality of life.

**Steam features to support:** achievements (tied to milestones), cloud saves, Steam Deck controls, trading cards later if sales justify it. Godot talks to Steam through the free [GodotSteam](https://github.com/GodotSteam/GodotSteam) plugin.

## Tech plan, MVP and open questions

Build in Godot 4 with GDScript: it is free, light, exports to Windows, Mac and Linux, and idle games need no 3D or physics.

**How this works without coding experience:** John has not coded before, so Claude writes all the code and the balance files. John's jobs are to play each build, say what feels slow, boring or fun, generate or approve art, and click the buttons: save changes in GitHub Desktop, and later press Export in Godot to make the Steam build. Every step that needs John will come with click-by-click instructions. The browser prototype is the testing ground for balance before the Godot version is built.

**Tech notes**

- Game state lives in one save file (JSON), saved every 30 seconds and on quit, synced with Steam Cloud.
- Big numbers: use a simple mantissa and exponent number type so values can pass 10^308 in late game.
- Offline earnings: store the quit time, and on launch simulate the shop's per-second rate over the gap (no tick-by-tick replay).
- Balance data (costs, multipliers, customers, fabrics) lives in spreadsheets exported to data files, so tuning needs no code changes.

**MVP (first playable, guess 4 to 6 weeks part time)**

- [ ] One shop screen with 4 stations and an order board
- [ ] 3 customer types, 3 fabrics, 10 garments
- [ ] Staff automation and station upgrades
- [ ] Offline earnings receipt
- [ ] Prestige layer 1 with 5 Reputation upgrades
- [ ] Save and load
- [ ] Placeholder art

**Open questions for John**

- [ ] Which working title do you like, or do you have your own?
- [ ] Cozy and wholesome tone, or a bit of comedy and drama with the customers?
- [x] Art style: whatever is easiest for AI to generate (flat storybook illustration)
- [x] Active vs idle: near-full idle with check-ins and a max AFK time; active play progresses much faster
- [x] Price: $6.99
- [x] Coding experience: none, so Claude writes the code
- [x] GitHub repository: set up
- [x] Cash shop: yes, wanted (Dec 10). Which items to actually sell at launch is still open; see Monetization
- [ ] Event lengths and how often they come: do 5 min / 1 h / weekend feel right after playing?
- [ ] Should the Moonlight Pass (full idle rate) be paid, or a very late free unlock with a paid shortcut?
