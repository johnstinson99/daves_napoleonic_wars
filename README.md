# Eagles of Empire — A Napoleonic Campaign, 1805–1815

A single-player strategy game in one file (`index.html`). You play Napoleon in a turn-based campaign across Europe, and you can command any battle yourself in real time.

No install, server or build step is needed. Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari) on a computer, tablet or phone.

---

## Quick start

1. Open `index.html`.
2. Click **Begin Campaign**, choose a difficulty and which campaign rules to use, then click **To Arms!**
3. Click the **Grande Armée** (the flag token with the gold **N**) at Strasbourg, then click a highlighted neighbouring city to march.
4. Click **End Turn ▸** when your armies have moved. The Coalition then takes its turn.

For a single battle without a campaign, use **Quick Battle** on the title screen.

---

## Winning and losing

- A great power **sues for peace** when you take its capital (Vienna, Berlin, Moscow, Madrid or London) or most of its home cities. The peace treaty returns any French cities it held and sends its armies home.
- Once Austria, Prussia, Russia and Spain are all out of the war (with at least three of them beaten), **Britain signs the Peace of Amiens and you win**. You don't need to invade England.
- If **Paris** falls to an enemy army, the Empire falls.
- The campaign ends after **Winter 1815** and gives you a verdict based on how many powers you've beaten.
- If a beaten power's capital is ever taken back from you, that power re-enters the war.

**When the powers enter the war:** Britain, Austria and Russia are at war with you from the start (the Third Coalition). Prussia joins in **1806** and Spain in **1808**. You can attack a power earlier, but doing so declares war on it.

---

## The campaign

| Action | How |
|---|---|
| Select an army or city | Click it. A panel shows its details. |
| March, attack or join forces | With an army selected, click a highlighted neighbouring city. A ⚔ marks an attack. |
| Raise troops | Select one of your cities and buy infantry (50 ⚜), cavalry (80 ⚜) or artillery (100 ⚜). Each city can raise up to 3 regiments per season. |
| Split an army | Select the army, click **✂ Split army**, choose the regiments to detach, then click where to send them. The detachment must march at once. |
| Move the map / zoom | Drag the map to move it. Use the mouse wheel or pinch to zoom. |
| End the season | Click **End Turn ▸**, or press **Enter**. |

- **Sea crossings:** dotted blue routes are sea crossings.
- **Army size:** an army can hold up to 20 regiments. Only one army can stand in a city.
- **One march per season:** each army marches once a season. **Napoleon's Grande Armée can march twice** if its first march isn't an attack.
- **Militia:** cities defend themselves with local militia when no army is present.
- **Recovery:** armies resting in friendly cities recover strength each season.
- **Russian winter:** in winter, armies deep in Russia lose men (Russians excepted).

---

## Campaign rules you can turn on or off

You choose these when you start a new campaign. Supply, food and unrest are on by default; MAGA Mode is off. They apply to the computer-controlled powers as well as to you.

### Supply lines
- An army is **in supply** if a chain of friendly cities links it to its capital (or to its largest city, if the capital is lost). Enemy armies block that chain.
- Only Britain can be supplied across the sea.
- An army that's **cut off** loses strength every season, can't recover, and fights with lower morale. It shows a red **!** on the map.

### Food and foraging
- Each regiment eats **2 food a season** (cavalry eat **3**). The food comes from the city where the army stands.
- Cities refill with the harvest: a little in winter, the most in autumn. A city's capacity depends on its size.
- If the city can't feed the army, an **in-supply** army buys the shortfall at 1.5 ⚜ per unit of food. Otherwise the troops **starve** (🍞) and lose strength.
- An army that strips a city bare angers its people. A city running out of food shows 🥀.

### Unrest and revolts
- Unrest rises from **raising troops** (+10 per regiment), **hunger**, and **foreign occupation**. Newly conquered cities start with some unrest.
- Unrest falls each season by itself. It falls faster with a **garrison** in the city, or if you **hold festivities** (60 ⚜, −25 unrest, once per season per city).
- Unrest **reduces a city's income**, by up to half.
- A city at 55% unrest or more shows 🔥 on the map. At high unrest a city may **revolt**. If it revolts, conquered cities return to their original owner, and your own cities become independent.
- A capital never changes hands through revolt. Instead, **riots** loot part of the treasury.

### MAGA Mode (Make Austerlitz Great Again)
This rule is **off by default**. When it's on, **Tonald Rump**, a trigger-happy president from the future, arrives through a time rift early in the campaign. He sets up a floating golden tower in the Atlantic, armed with **hypersonic missiles, orbital space lasers and nuclear weapons**.

- **His mood:** a meter runs from *Furious* to *Adores you*. It drifts every season on its own, and the Coalition courts him with crowns and flattery. He posts his opinions in the message log as `@RealTonaldRump`.
- **Whose side he's on:**
  - **Friendly:** he blasts Coalition armies, and you get one **📡 Space Laser** strike per battle.
  - **Annoyed or worse:** he targets *your* armies, and may laser one of your regiments in the middle of a battle.
  - **In between:** he's unpredictable and might hit anyone.
- **His weapons:**
  - **Missile barrages** shred an army.
  - **Space lasers** wipe out an army.
  - **Tactical nukes** wipe out the army and leave the city **irradiated** (☢) for 4 seasons, with no income or food.
  - If he becomes truly furious, he may launch his **full nuclear arsenal** at your biggest cities.
- **Keeping him sweet:** click **🇺🇸 Rump** in the top bar, or his tower on the map. You can do each favour once per season. Repeating a favour has less effect each time, and sometimes it backfires.

| Favour | Cost |
|---|---|
| 📣 Praise his crowd sizes | free (may backfire) |
| 🥐 Send a big box of croissants | 30 ⚜ |
| 🛣️ Name a boulevard after him | 60 ⚜ |
| 🏅 Award him a peace medal | 90 ⚜ |
| ⛳ Let him build a golf course in Provence | 150 ⚜ (adds unrest in Marseille) |

---

## Battles

When armies meet, choose **Take Command** to fight in real time, or **Auto-resolve** to let the game decide.

| Control | Mouse / keyboard | Touch |
|---|---|---|
| Select | Click a regiment, drag a box, or click its card | Tap regiments or cards (cards add to the selection) |
| Select all | **Q** (or Ctrl/Cmd+A) | **All** button |
| Move | Right-click the ground | Tap the ground |
| Attack | Right-click an enemy | Tap an enemy |
| Bayonet / cavalry charge | **C** | **Charge** button |
| Halt | **H** | **Halt** button |
| Space laser (MAGA Mode, when Rump is friendly) | **📡 Space Laser** button: fires once at your current target or the largest enemy regiment | Same button |
| Pause / speed | **Space**, **1 2 3** | Buttons |
| Camera | Mouse wheel zooms; WASD, arrow keys or middle-drag pan | Pinch to zoom, drag to pan |

- **Infantry** fire volleys, charge with bayonets, and **form square** automatically when cavalry comes close.
- **Artillery** fires round shot and exploding shells at long range, and canister (a deadly spray of shot) at close range.
- **Cavalry** charges with great shock, which makes it strong against guns and wavering lines. It fares badly against infantry squares.
- **Morale decides battles.** Losses, flank attacks, hunger and being cut off from supply all weaken it, and regiments that break will **rout**. A side loses when it has almost no regiments left fighting.
- Each battle has its own terrain. Hills extend artillery range, while woods and villages give cover.
- Weather (rain, snow, fog) and time of day vary by season.

---

## Saving and loading

- **Save / Load** (💾 on phones) in the top bar has three save slots plus an **autosave**. The game autosaves at the start of every season.
- Saves live in your browser's local storage, on that browser and device only.
- To move a campaign to another device or browser, use **Export to file**. Then use **Import from file** on the other device.
- You can also load a game from the title screen with **Load Game**.

---

## Difficulty

| | Easy | Normal | Hard |
|---|---|---|---|
| Your starting gold | 600 | 450 | 350 |
| Your income | +40% | +15% | normal |
| Enemy income | −40% | −15% | normal |
| Enemy aggression | cautious | moderate | aggressive |
| Extra militia in your cities | +2 | +1 | — |
| Your troops' morale and accuracy | big bonus | small bonus | none |

---

## Phones and tablets

The game detects small touch screens and switches to a compact layout:
- a shortened top bar
- army and city details in a bottom panel (a side panel in landscape)
- on-screen **All / Charge / Halt** buttons
- pinch-to-zoom

Landscape gives a wider battlefield.

---

## Technical notes

- **One file:** everything is in `index.html` (HTML, CSS and JavaScript). There are no dependencies apart from two optional Google Fonts (Cinzel and Cormorant Garamond). Without an internet connection the game falls back to Georgia.
- **Graphics:** drawn live on an HTML5 canvas. The map, terrain, soldiers, smoke and explosions are all generated by code; there are no image files.
- **Sound:** made in the browser with the Web Audio API. Toggle it with **♪**.
- **Save format:** JSON (version 1).
