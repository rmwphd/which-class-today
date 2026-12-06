# Which Class Today?

A one-page web app for Amtgarders who can't decide what to play, or who want the dice to decide for them. Spin a wheel for your class, then spin a second wheel for an archetype if you dare.

**Use it here:** https://rmwphd.github.io/which-class-today/

## What it does

- Spins a wheel of all twelve classes: the eight martial classes and the four casters. Each slice is that class's sash color.
- Spins an optional second wheel for an archetype. It holds the archetypes for whichever class came up, so it unlocks after your first class spin.
- **Spin both** spins the class, then the archetype. **Spin class** and **Spin archetype** each spin one wheel. You can also tap a wheel to spin it.
- Shows the result in large type above the wheels, on a ribbon in your class's sash color, and reminds you which sash to grab.
- Re-spinning the class clears the old archetype, since it belonged to the old class.
- Lets you take classes off the wheel. Left your bow at home? Tap Archer under **Classes on the wheel** and the wheel redraws without it. At least one class always stays on. Your choices are saved in your browser for next time.
- Works on phones, needs no account, and sends no data anywhere.

## Classes and archetypes

| Class | Sash | Archetypes |
|-------|------|------------|
| Anti-Paladin | Metallic silver | Vanilla, Corrupter, Infernal |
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

Classes, sashes and archetypes follow the Amtgard Rules of Play V8.08. Casters may take more than one archetype in play, so each caster's wheel also offers the combos that work: CC is Combat Caster, AoN is Avatar of Nature, and Battlelock is Battlemage plus Warlock.

Every pick on a wheel is equally likely. To add, remove, or rename a class or archetype, edit the `CLASSES` list near the top of the script in `index.html`. The wheels redraw themselves from it.

## Host your own copy

The whole app is one file, `index.html`. It has no build step and no dependencies to install.

**Using GitHub, no terminal needed:**

1. Click **Fork** at the top of this page.
2. In your fork, go to **Settings → Pages**.
3. Under "Build and deployment," choose **Deploy from a branch**, then `main` and `/ (root)`. Click **Save**.
4. After a minute or two, your copy is live at `https://YOUR-USERNAME.github.io/which-class-today/`.

**Without GitHub:** download `index.html` and drag it onto [Netlify Drop](https://app.netlify.com/drop), or open it directly in a browser.
