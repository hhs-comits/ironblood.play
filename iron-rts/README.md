# Iron RTS (v0.50, test build)

[![Play Iron RTS in your browser](media/play.svg)](https://hhs-comits.github.io/ironblood.play/iron-rts/)

[![A siege in Iron RTS: a walled Great Hall under attack](media/battle.gif)](https://hhs-comits.github.io/ironblood.play/iron-rts/)

**Play:** https://hhs-comits.github.io/ironblood.play/iron-rts/
(if that one does not start: https://hhs-comits.github.io/ironblood.play/iron-rts/nothreads/)

A test of Iron RTS. Chrome, Edge or Firefox on a PC with a graphics card. Press **F1** in the game for
the keys.

**New in v0.49 and v0.50: a much stronger computer opponent, ring walls, natural mines.**

[![A Hard Turtler computer's settlement inside its ring wall](media/ring-wall.jpg)](https://hhs-comits.github.io/ironblood.play/iron-rts/)

- **Ring walls:** computer players now close their whole settlement inside one ring wall of one material, with a gate on every side and towers beside the gates. No more single wall lines, and never wood right behind stone. After 20 minutes they turn the palisade into stone a side at a time; v0.50 keeps the ring closed while they do.
- **Smarter armies:** they gather outside a gate and attack only when strong enough, retreat and regroup when a fight goes badly, focus their archers on the weakest enemy, break through walls in the way with siege, and send cavalry to raid your citizens while the main army attacks.
- **Smarter at home:** they bring the army back when the town is in danger, citizens run from raiders, and they avoid gathering where enemies roam. A bug that stopped them training soldiers while they saved stone is fixed.
- **Personalities evened out:** in 560 computer-vs-computer matches every personality now wins 36-63% (before: Raider 1%, Expander 86%). The new computer beats the v0.48 one in 92% of Hard matches.
- **Natural mines:** the flat ground patches under stone and gold mines are gone.
- **Axe-Thrower (Grey Wolf Clan):** health 50, attack 6, to keep the peoples even.
- The waiting times stay: no computer attack before 15 / 11 / 7 minutes (Easy / Normal / Hard).

**v0.48: replays and watching.**
- **Jump anywhere in a replay:** click or drag the time line, or use -30 s / +30 s (keys ` and '). Jumping back is quick.
- **Biggest battle:** every match notes where the most units fell; a red mark on the time line and the "Biggest battle" button take you to just before it, camera on the spot.
- **Every side at a glance:** while watching a replay or a friend's online match, a panel shows each side's goods, people, citizens, army, buildings, kills and losses (key /). Click a side to look at its town.
- **Share replays:** Replays in the menu has Download (Export on the PC) and Import, so you can send a match to a friend. Keep a replay for good with Keep; kept ones are never pushed out by newer matches.
- **A warning** when a replay was made with an older version and no longer plays the same.
- **Up to 4 friends can watch** an online match (was 2).
- **Statistics as a table:** the end screen has "Statistics CSV" for a spreadsheet.

**v0.47: the peoples evened out with computer-vs-computer playtests.**
- 600 matches between hard computer players showed the Golden Horde winning 62% and the Raven Folk 39%. Now every people wins 47-52%:
  - **Yurt Camp** now takes only food. It used to take every resource.
  - **Heavy Horse Archer:** health 75, attack 5, armour 0/1, range 13. Still a little tougher and longer-reaching than the Horse Archer.
  - **Javelin Raider:** health 60, attack 6, +1 against foot soldiers.
  - **Poison Archer:** range 17, attack 4, health 45.

**v0.46: the campaign, The Grey Wolf Saga.**
- **Campaign** on the title screen, beside Tutorial: four linked chapters made with the map editor, each with its story and goal. Win one and the next opens.
  1. **The Burned Ford:** drive the Raven Folk raiders from your ford.
  2. **Winter on the Hill:** hold your hill fort for 20 minutes against two war bands of the Golden Horde.
  3. **Smoke over the Serpent Hall:** bring rams and catapults round the lakes and burn the Serpent Throne's hall within 25 minutes.
  4. **One Valley:** with the Raven Folk as allies, destroy the Serpent Throne and the Golden Horde.
- **Veterans:** up to 12 of your warriors who live to the end of a chapter march with you into the next one.
- Pick Easy, Normal or Hard for the enemies. Your best time and difficulty are kept for each chapter, and any chapter you have won can be played again.

**v0.45: quicker in, praise and a helping hand.**
- **Quick match:** "Play vs computer" starts at once with your last choices (Enter does too); everything else is behind "Match options...", with a plain line under each option saying what it does.
- **Play again** on the end screen after a match alone (same choices, new land) and **Change settings**.
- **Cheers in the match:** a banner and a horn when you beat off a raid, bring down the first enemy building, raise a Stronghold or a wonder, or knock a side out.
- **Goal line** under the top bar: the next building your town wants and what it still costs (Settings -> Game -> Help turns it and the cheers off).
- **End screen praise:** a title from how you played (Shieldwall, Raider, Builder, ...), up to three deeds, and your numbers count up.
- **Your saga** on the main menu: wins and losses by difficulty, land and mode, mission medals, deeds, and names for your chief that your wins earn (looks only).
- **Head start:** a match option giving you (or a friend online) extra goods and citizens. After two losses in a row the end screen offers an easier computer or a head start; a lost mission offers Try again, also one tier easier.

**v0.44: smoother big battles, colour-safe sides, more key choices.**
- **Big battles run smoother:** with many units on screen, the red outline of units behind buildings stays only on the closest ones and units further off cast no shadow. Settings -> Game -> Large battles (Full detail, Lighter when crowded, Always lighter).
- **Colour-safe sides:** Settings -> Game -> Side colours -> Colour-safe gives orange, blue, yellow and pink sides that stay apart with red-green or blue-yellow colour blindness and even in grey. Health bars then get quarter marks and stripes when low.
- **Selection rings show whose unit it is:** solid for yours, dashes for an ally, dots for a foe.
- **Two keys for every action:** Settings -> Controls has a second column; control groups 1-9 can be moved to other keys too.
- **Text size:** Settings -> Game -> Text size makes every screen larger (up to 150%).

**v0.43: computer difficulties and personalities.**
- **Five difficulties:** Gentle, Easy, Normal, Hard and Brutal. Gentle and Brutal only change how fast the computer gathers and trains and how many citizens it keeps; the first attack still comes after 15 minutes (Gentle, Easy), 11 (Normal) or 7 (Hard, Brutal).
- **Personalities:** the **Rusher** attacks the moment it may and keeps coming in small hosts, going for your camps and fields; the **Turtler** walls in behind towers, screens and traps; the new **Expander** builds new Great Halls at far veins and woods and attacks late with big hosts. Balanced, Raider, Boomer, Siege and Fortress stay.
- **Pick each computer:** Play alone has a difficulty and a personality for every computer side, and so does the online lobby. Hover a choice to see what it means.

**v0.42: sound and music.**
- **Music that follows the match:** a calm lyre and flute while you build, a low drum pulse and horns when enemies come near, and war drums with war horns once your people are fighting. It eases back to calm a while after the fighting ends. New "Music" slider in Game settings (0 turns it off).
- **Units answer in their own way:** citizens sent to work answer as workers, riders come with their horse, siege crews heave, archers and runners sound lighter and heavy warriors deeper. Click the same men five times and they get annoyed.
- **Hear the fight:** blows clang on armour and thud on wood or stone walls, the wounded cry out, warriors shout a battle cry as they charge in, and a won match ends with a cheer.
- **Town alarm bell:** when one of your buildings is attacked out of view, a bell rings and the spot is marked on the minimap (people in the field keep the horn).

**v0.41: the Tutorial.**
- **Tutorial** on the title screen: a short guided first match. A panel walks you through 12 steps that tick themselves off as you play: moving the view, picking one unit and a box of them, wood and food, building a Hut, training a Citizen, picking your army, a control group, choosing a formation, marching, and driving out a bandit camp. Then the match goes on against an easy computer.

**v0.40: every unit its own role.**
- **Sharper units:** the Archer has the longest reach on foot; the Poison Archer is a fast, close skirmisher whose venom wears down riders; the Horse Archer is the fastest unit and good against citizens; the Heavy Horse Archer is slower but shoots further and lasts longer; the Swordsman holds the line in heavy armour; the Elite Axeman is fast and hits hardest but takes arrows badly.
- **Risk pays:** long trade routes earn more per metre; Bandit Camps and Bandit Holds give much richer loot.
- **A bolder Hard computer:** it sends small raiding parties at the weak spots of your town.
- **Battle sandbox:** F12 reloads unit numbers from a tuning file to try your own balance.

**v0.39: easier to read.**
- **Units behind buildings** show as a red outline (Game settings: "Units behind buildings").
- **Strong and weak against:** green and red icons on every train button, named in its tooltip and in the info window.
- **Clearer shapes:** the Archer carries a long bow, the Poison Archer a short bow and a tall hood, the Spearman a longer spear, the Swordsman a bigger sword and shield.
- **Distance haze** past the point you look at, and units stand out more from the ground.

**v0.38: how battles feel.**
- **Hits you can feel:** units flash and pause for a moment on heavy blows, hit marks burst where weapons land, and clash sounds come on the blow, not the swing.
- **Falling buildings:** a destroyed building sinks and leans in a cloud of dust, and the screen shakes by its size.
- **Options:** "Screen shake" (off, low, normal) and "Hit effects" in the Game tab of the menu.

**v0.37: controls and battle rules from IRONBLOOD.**
- **Selecting and orders:** click and box selection, formations, attack-move, patrol, right-drag, rows of buildings and base templates.
- **Battle:** locked gates, Fire at ground, citizens' jobs, rally way points, castles.
- **View and options:** attack and ping pins, the town overview, Muster War formations, quick build, people limit and other start options.

- **v0.33: map editor** (main menu): shape the land, place woods, mines, animals, starts, camps, ruins and villages; play your map alone or with friends, or make it a scenario with a story and a goal.
- **v0.32:** chiefs with a Rally, smarter computer players, flowing rivers you can dam, scaffolding.
- **v0.31 and v0.30:** clan villages, bandit and beast camps, ruins, raids.
- **v0.29:** the full economy, the Advanced and Builders versions, borders.
- **v0.28:** saves in matches with friends, coming back to a match, watching.
- **v0.27:** the four peoples, match options, the complete Muster War.

**v0.24 & v0.26: missions, slim web build, terrain minimap.**
- **The Iron Hold** (v0.24): assault a finished castle in the centre of a Huge map (two stone wall rings, gatehouses, towers, moat with causeways, garrison, sorties, war bands and outposts). Scales across Easy, Normal and Hard; destroy the Stronghold keep to win.
- **The Northern Citadel** (v0.26): a massive fortified citadel against the north edge with a moat, automated drawbridge, Catapult & Trebuchet Towers, braziers, boiling oil, thick walls, palisade screen and traps (Hard adds a second outer ring).
- **Hold the Fort** (v0.26): defend the central castle ground (Ready castle or Build first with 8 / 12 / 15 min of peace) against 20 escalating waves of raiders with siege engines, progressive arms and veteran ranks.
- **Smaller, sharper web build**: `index.pck` reduced from 73.3 MB to 26.5 MB (-64%) using Lossy WebP textures with 3D mipmaps and streamlined web LODs.
- **Upgraded minimap**: shows biome ground colours, elevation shading, rocky ridges and dark forests.

**v0.23: starts.**
- Start option beside Weather (play alone and lobby): Settled Lands, Small Farm, Fortified Town or
  Ruined Hold. Every side gets the same base.
- With a start, the mission rules apply: no repairs while an enemy is within 16 m, computer sides
  repair five times slower (Ruined Hold: repairs twice as fast), clear skies.

**v0.22: Halit's fix list.**
- No fog of war or shroud: the whole map is always visible (enemy hidden traps stay hidden).
- Units use the original game's textured models and its work, fight, idle and death animations.
- Dead animals lie where they fell; Catapult Towers carry a catapult, Trebuchet Towers and the
  Stronghold a trebuchet that turns and swings.
- Stones fly smoothly with smoke trails and dust; burning buildings have real flames and smoke.
- "Infinite queue" on training buildings.

**v0.21: playing together online.**
- Pause for everyone (Pause key or Esc menu; the one who paused or the host ends it, at most 5
  minutes) and game speed for everyone (speed keys). A computer that cannot keep up slows the match a
  little instead of stuttering.
- A player who leaves: the computer plays their side on (lobby option).
- Rematch from the end screen (host). Invite link with a Copy button and a QR code in the lobby: it
  opens this page with the join code filled in.

**v0.20: a new look.**
- Every screen shares one look: framed buttons that light up and click, clear check boxes, bronze
  panels. The main menu shows a real match behind it and a big "Play vs computer" button.
- The match screen is quieter: frame times and unit counts are off (Settings â†’ Game â†’ Performance
  numbers brings them back); the top bar shows each good in its own colour.

**v0.19: weather.**
- Clear skies, overcast, rain, thunderstorms (lightning strikes!), blizzards, mist and snow come and
  go every few minutes. They slow units, shorten sight and aim a little, and change harvests (rain
  helps farms, snow hurts them). Rain, snow, wet ground, thunder and rain sounds.
- New match / lobby: "Weather" option (on by default). The top bar names the weather.

**v0.18: bridges, earthworks and cheats.**
- On real maps the build cards have a "Land â€º" page: Timber Bridge (drag a line across a river or
  lake, built from the bank out), Drawbridge (only your side can cross, Raise/Lower like a gate),
  and earthworks: Raise, Lower, Flatten, Fill and Moat. Citizens dig them.
- Esc â†’ Cheats...: Infinite resources and War chest (+500 of everything; Reveal map was retired when fog of war was removed in v0.22). Other players
  are told when a cheat is used.

**v0.17: real maps.**
- Ten lands from the map maker: hills, rivers with fords (shallow water units can wade), lakes,
  rocky ridges and thick forest. Four map sizes (small to huge).
- New match: pick the land, the map size and your start place on the little map; in a match with
  friends the host picks the land and size and everyone clicks a start place.
- The ground has height: buildings need fairly level ground and flatten their spot, steep slopes and
  rock cannot be crossed, thick forest must be felled from its edge before you can walk or build there.
- Press F1, second page, "The land" for the details.

**v0.16: sound.**
- Battle sounds (blows, arrows, catapults and trebuchets, deaths), work sounds, unit voices when you
  select or order, alerts (trained, built, researched, destroyed, war host), birds and wind that
  quiet down while a battle is heard. (Fog-gated hearing was retired in v0.22 when fog of war was removed.)
- Settings â†’ Game: Sound effects and voices, Ambience. The browser plays sound after your first click.

**v0.15: statistics, replays and info.**
- End screen with statistics: summary table and chart, economy, army, buildings, a time line. Esc â†’
  Statistics shows them during a match.
- Replays: the last 20 matches are kept (Replays on the title screen and in the Esc menu); the viewer
  pauses, plays 1x to 8x, restarts, and shows the whole map or one side's view.
- Info window: rest the mouse on a unit, building or resource.
- First-click hints for every unit and building (Settings â†’ Game turns them off or shows them again).
- Top bar: people and housing, citizens, army, game time, Idle and Help buttons.

**v0.14: game menu, saves and settings.**
- Esc (with nothing to cancel) opens the game menu: save, load, settings, leave. It pauses a game alone.
- Named saves for matches, Muster War and the sandbox; the title screen has Load game too. Saves stay
  in the browser between visits.
- Settings: health bars, shadows, full screen, and a Controls page to change any key.
- Control groups: Ctrl+1-9 to set, 1-9 to pick (twice to look at it), Shift+1-9 to add.
- Double-click a unit for all of its kind on screen, Ctrl+click for the whole map, Alt+drag for
  citizens only, comma for all of the selected kinds.
- Health bars in each side's colour with rank pips (Insert: hurt and selected / all / none).

**v0.13: engines, fire and traps.**
- Giant's Sling (Stronghold): a big stone thrower that must set up (4 s) before it throws and pack up
  (3 s) before it moves (Set up / Pack up on its card); its stones hurt everyone where they land.
- Mantlet (Siege Yard): a moving shield; arrows at friends just behind it hit the mantlet.
- Catapult Tower (needs a Siege Yard) and Trebuchet Tower (needs a Stronghold, at most 4) in Defences.
- Fire: build a Brazier, then research Fire Arrows (Forge): towers and the Great Hall near it shoot
  burning arrows. Fire Pots (Siege Yard) set catapult rocks alight. Burning buildings lose health until
  the fire dies; stone does not burn.
- Traps: Spike Pit and Pitch Ditch are hidden from the enemy; Stakes slow enemy riders; Light sets a
  Pitch Ditch near your Brazier on fire.
- Boiling oil on stone walls and gatehouses; Giant Masonry (Stronghold), then Thick Wall per section.
- The computer players use all of this too.

**v0.12: allies, Field Medics, Stronghold, upgrades, Fire At.**
- Teams: the menu's "Teams" setting plays 2 against 2 with a computer ally; online, the lobby has a
  team row. Allies start side by side, share sight, never hurt each other, can build each other's
  sites and win together. The Great Hall card sends 100 of a resource to an ally (Shift: 500).
- Field Medic (War Lodge): heals hurt friends and allies nearby; right-click a hurt friend to heal it.
  Field Surgery (War Lodge) makes medics heal faster and farther.
- Stronghold: a new building that trains the Elite Axeman (Berserker).
- Building upgrades: Upgrade on a building's card, three levels: more health, armor, sight, faster
  training, more housing; towers and the keep get more arrows and reach. The keep throws boulders.
- Fire At: select a tower or the keep and right-click an enemy (or use the Fire At button) to pick its
  target. Hold Fire stops it shooting until you press Free fire.
- The computer players use all of this too. The forge has its real model now (it was a box).

**v0.11: army orders.**
- Warriors' command card: Attack-move, Stop, Patrol (click the ground: they walk back and forth),
  Formation (Line, Block, Wedge, Loose, Ring for group moves), Dismiss, and four stances: Aggressive,
  Defensive (stays within 12 m of its post), Stand ground (never moves by itself), Hold fire.
- Shift + right-click queues a waypoint after the current order. A warrior that chased an enemy by
  itself walks back to its post afterwards.
- Ranks: warriors that hurt and kill enemies become Veteran, Elite and Champion (1/8 more attack and
  health each).
- New units: Reaver (War Lodge) and Iron Rider (Horse Pen); the computer players train them too.
- Demolish: select your building and press Delete twice (an unfinished one pays back what was not
  built). War buildings set the stance of the warriors they train.
- Help (F1) has two pages now: F1 again shows the keys.

**v0.10: Muster War.** Menu "New Muster War vs computer" (1v1 or 2v2), or the lobby mode
"Muster War" online (sides 1 and 3 against 2 and 4). No economy: pick a unit card and paint banners on
your Muster Ground (left drag; right-click drops the card). Every 30 seconds the war horn turns all
banners into a wave that marches down the lane. Gold comes in by itself, from kills, from enemy
Watchtowers and from holding the Waystone in the middle. Buy the next tier, tribute and smithy levels
(Star-Iron, Horn Bows, Ring Mail) on the "Upgrades" page. After 20 minutes the Blood Tide makes every
hit harder. Destroy the enemy High Tower to win.

**v0.09: techs and hunting.**
- Sheep and deer graze near every start: right-click one with citizens to hunt it (warriors attack).
  Every dead animal leaves a carcass that citizens gather fast. Wolf packs attack anyone near their den:
  send warriors.
- Eight techs, researched from a building's card: Sledges (Great Hall), Iron Plough (Granary), Felling
  Axes (Woodcutters' Camp), Deep Picks (Mining Camp), Star-Iron, Horn Bows, Ring Mail (the new Forge),
  Field Carpentry (Siege Yard). Point at a button to read what it does.
- Computer players research techs, hunt, and clear wolves near their base.

**v0.08: defences and siege.** The citizens' command card has two more pages: "War buildings â€º"
(lodges, Horse Pen, Siege Yard) and "Defences â€º" (Lookout, Watchtower, Timber Palisade, Stone Wall,
Timber Gate, Gatehouse); Esc goes back.
- The Great Hall, Lookouts and Watchtowers shoot at enemies in reach (select one to see its range ring).
- Walls: press and drag a line. Gates open only for your own people; R turns a gate while placing it.
- Stone buildings (Watchtower, Stone Wall, Gatehouse) take damage only from siege once finished.
- Siege Yard: Battering Ram (buildings only, very hard hits) and Catapult (rocks hurt everything where
  they land, nothing closer than 5 m).
- Computer players build towers, walls and gates and bring rams and catapults; two new styles, Siege
  and Fortress.

**v0.07: computer players.** "New match vs computer" (2, 3 or 4 sides): you play side 1 and
every other side is a computer player. Pick Easy, Normal or Hard (they differ only in how fast the
computer gathers and trains) and a style (Balanced, Raider, Boomer, Turtle, Siege, Fortress, or any). No computer
war-host marches before minute 15 / 11 / 7, and it knows only what its people have seen. In a network
lobby the host can put a computer player on any free side ("Computer" row).

**v0.06:** fog of war (you see only round your people and buildings; explored land stays
darker; enemy buildings stay shown once seen), a minimap (bottom right: click or drag to look there),
and a victory / defeat screen. F12 shows the whole map in a match alone.

**The economy (v0.05):** "New match vs computer" or a network match with
"Match (economy)" in the lobby. Each side starts with a Great Hall and citizens.
- Citizens gather wood, food (berry bushes and fields), stone and gold: select them and right-click a
  tree, bush, mine or field. Idle citizens also find work on their own.
- The command card (bottom left) builds: Hut (houses 50), Woodcutters' Camp, Mining Camp, Granary,
  Barley Field, Great Hall, plus the war buildings and defences pages. Its keys are R T Y U I F G H J K C V B N M.
  Left-click places the building (Shift keeps placing), right-click or Esc stops.
- Select a building to train units: citizens at the Great Hall, spearmen, hunters and outriders at the
  lodges and the horse pen (Shift: 5 at once). Right-click sets the rally point.
- "." picks the next idle citizen, Home looks at your Great Hall.

**Network match:** one player picks "Host with a join code" and reads out the code (like WOLF-4821);
the others type it next to "Join". Up to four players, PC and browser together. The host picks
"Match (economy)" or "Battle (four armies)".

**Battle sandbox** (alone): four armies; F5 sends them to the middle, F8 / F9 run the benchmark.

F2 saves, F3 loads, F4 replays from the start, F10 goes back to the menu. The first visit may reload
the page once (it needs that to run with threads).

Windows version: `iron-rts-windows-v0.26.zip` (unzip and keep `iron-rts.exe` next to both `.dll` files).
