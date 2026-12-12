# Which Class Today?

A one-page web app for Amtgarders who can't decide what to play, or who want the dice to decide for them. Spin a wheel for your class, then spin a second wheel for a playstyle if you dare.

**Use it here:** https://rmwphd.github.io/which-class-today/

## What it does

- Spins a wheel of all twelve classes: the eight martial classes and the four casters. Each slice is that class's sash color.
- Spins an optional second wheel for a playstyle. It holds the playstyles for whichever class came up: Vanilla, the class's archetypes, the caster archetype combos, and a few just for fun (No Bow 🙁, Dodgeball Champion, Ultimate Frisbee). It unlocks after your first class spin.
- **Spin both** spins the class, then the playstyle. **Spin class** and **Spin playstyle** each spin one wheel. You can also tap a wheel to spin it.
- Shows the result in large type above the wheels, on a ribbon in your class's sash color, and reminds you which sash to grab.
- Re-spinning the class clears the old playstyle, since it belonged to the old class.
- Lets you take classes off the wheel. Left your bow at home? Tap Archer under **Classes on the wheel** and the wheel redraws without it. At least one class always stays on. Your choices are saved in your browser for next time.
- For a caster, finds a spell list with that archetype. Pick it by spinning the playstyle wheel or from the menu, then:
  - **Find a player's list** picks a list another player shared on [Listmancer](https://listmancer.com/) with exactly that archetype or combo, with links to it there and in [Sappy Spellbook](https://mythronn.github.io/sappyspellbook/).
  - **Roll a random list** builds a random level 6 list with Look the Part (31 points) around the archetype and opens it in Sappy Spellbook. It follows roll-down points and each archetype's cost changes and limits, such as Dervish doubling Equipment, Necromancer barring the Protection school and Warlock keeping Verbals and Magic Balls to Death and Flame. Spells the archetype improves are more likely (Warlock leans on Death and Flame, Evoker on Elemental Barrage), and ones it can't use are skipped (Battlemage never buys Persistent or Elemental Barrage). Dervish lists keep spending off Verbals light, since Verbals give a Dervish double the uses: a few points on Equipment, Experienced or songs, then each extra point makes more of it less likely. Summoner lists do the same with Equipment: one short weapon is common, more is rare. Each pick buys a few copies, two most often, then one or four, then three, and rarely five or more. Lists spend lightly at the high levels and roll points down, as shared lists do, so most spend 8 or more points at level 1, but the roller only rolls points down when the lower levels can spend them on something worthwhile, so every list uses all 31. Most Healer lists take Innate; other casters only sometimes. Some lists buy Experienced, which makes a per-life or per-refresh Verbal chargeable; like Sappy Spellbook, it skips Verbals that already have a Charge. Every list is checked by Listmancer's validator, the same check Listmancer runs before publishing. Under a rolled list, **Copy it and open Listmancer** copies the list's Sappy link and opens Listmancer's Share a list page, where a player logs in, pastes it and saves a good roll for everyone. The link also carries the list as `?sappy=` and `?name=`, ready for when that page fills itself in. Player lists that break their archetype's limits, which lists published before Listmancer enforced them can, are skipped.
- Works on phones and needs no account. It only contacts Listmancer and Sappy Spellbook when you press a spell list button.

## Classes and playstyles

| Class | Sash | Playstyles |
|-------|------|------------|
| Anti-Paladin | Metallic silver | Vanilla, Corruptor, Infernal |
| Archer | Orange | Vanilla, Sniper, Artificer, No Bow 🙁 |
| Assassin | Black | Vanilla, Rogue, Spy |
| Barbarian | White | Vanilla, Raider, Berserker, Dodgeball Champion |
| Bard | Light blue | Vanilla, Combat Caster, Dervish, Legend, CC Dervish, CC Legend, Dervish Legend |
| Druid | Brown | Vanilla, Avatar of Nature, Ranger, Summoner, AoN Ranger, AoN Summoner |
| Healer | Red | Vanilla, Necromancer, Priest, Warder, Necro-Priest |
| Monk | Gray | Vanilla, Medium, Mystic, Ultimate Frisbee |
| Paladin | Metallic gold | Vanilla, Guardian, Inquisitor |
| Scout | Green | Vanilla, Hunter, Apex |
| Warrior | Purple | Vanilla, Marauder, Juggernaut |
| Wizard | Yellow | Vanilla, Battlemage, Evoker, Warlock, Battlelock |

Classes, sashes and archetypes follow the Amtgard Rules of Play V8.08. Vanilla means no archetype, and No Bow 🙁, Dodgeball Champion and Ultimate Frisbee are playstyles, not archetypes. Casters may take more than one archetype in play, so each caster's wheel also offers the combos that work: CC is Combat Caster, AoN is Avatar of Nature, and Battlelock is Battlemage plus Warlock.

To steer random spell lists toward what people actually play, add weights to `PICKS` in `index.html`, next to `FAVORS`, which holds the tilts that come from the rules. A weight of 5 makes a spell five times as likely, .5 half as likely and 0 never. Key a block by class (`Wizard`), archetype (`Warlock`) or combo (`Battlelock`). A misspelled name shows a warning in the browser console. Weights never make a list illegal: banned spells stay out of reach whatever their weight.

Every pick on a wheel is equally likely. To add, remove, or rename a class or playstyle, edit the `CLASSES` list near the top of the script in `index.html`. The wheels redraw themselves from it.

## Suggestions and bugs

Want a playstyle the wheel is missing, have an idea for a feature, or found a bug? [Open an issue](https://github.com/rmwphd/which-class-today/issues/new/choose) and pick the form that fits. The site's footer links there too.

## Host your own copy

The whole app is one file, `index.html`. It has no build step and no dependencies to install.

**Using GitHub, no terminal needed:**

1. Click **Fork** at the top of this page.
2. In your fork, go to **Settings → Pages**.
3. Under "Build and deployment," choose **Deploy from a branch**, then `main` and `/ (root)`. Click **Save**.
4. After a minute or two, your copy is live at `https://YOUR-USERNAME.github.io/which-class-today/`.

**Without GitHub:** download `index.html` and drag it onto [Netlify Drop](https://app.netlify.com/drop), or open it directly in a browser.
