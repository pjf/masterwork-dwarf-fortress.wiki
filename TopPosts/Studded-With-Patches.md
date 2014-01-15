### What is this?

**Masterwork-DF - Studded With Patches (MWDF-SWP)** is an **unofficial** development branch of Meph's amazing Masterwork Dwarf Fortress, with patches and experimental features applied. It's *not* intended to replace the official Masterwork releases, and due to the developmental nature of the project, it may actually contain *more* bugs than the official releases. However the project goal is to provide the community with faster access to Masterwork bugfixes with minimal friction.

### How does it differ from official Masterwork DF?

MWDF-SWP contains bugfixes, software upgrades, and experimental features that are not yet in the official Masterwork release. The definitive list can be seen in [the commit logs](https://github.com/pjf/masterwork-dwarf-fortress/commits/unified), which show changes are they are made. Note that some changes in that list are to developer tools, and won't be visible to end-users.  MWDF-SWP has been the basis of official Masterwork releases, including 4e and 4f

Changes since Masterwork 4g include:

[spoiler]

**Latest changes (against 4g)**

* Falconne's DFHack plug-ins are all at the most recent version.
* [Update showunitsyndromes.rb (warmist)](https://github.com/pjf/masterwork-dwarf-fortress/commit/85069d2)
* [Removed obsolete utilities. (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/beed811)
* [Fix for being unable to copy weaponry blueprints in the scriptorium (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a96e010)
* [Fix slag being present when turned off in the Settings GUI. (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1913601)
* [Settings GUI: Renamed main button to 'Play', and other fixes (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/f036aa2)
* [Remove 1/2 as zoom in/out. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1bd8528)
* [Fix of Falconne's stocks plugin when melting items. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/673dd63)
* [Combine all NPC orc reactions into GREENSKIN_ORC for easy management. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/7d8b787)
* [Fix swapped two-handed and minimum sizes in NPC orc weapons. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9fa70a1)
* [Enabled fix-armory and diggingInvaders plug-ins (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/229324f)
* [missing @#$% comma (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/49c9da9)
* [blast furnace batch announcements (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ac44d42)
* [Updated unit-info-viewer for DFHack r4 (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/191d872)
* [Dwarf Manual Update Notes (v4g): (There Is No Vic)](https://github.com/pjf/masterwork-dwarf-fortress/commit/76dcad7)
* [Fixed leather references in embark profiles (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/935a3ae)
* [Removed item_a_bonestack! Fake bones are finally dead! (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1251807)
* [Added missing 'S' to MATERIAL(S)_(DEFAULT|WEAK|NORMAL|STRONG) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4c21a64)
* [Update Dfhack Guide.html (There Is No Vic)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9de6268)
* [Updated probability-syndrome.rb (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e0f77d7)
* [Orcfort: Grinding mithril/cobalt/wolfram only requires 4 bars now. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4385fa4)
* [reverted allowing saves to be updated (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/087fa11)
* [minor setting changes, fix save updates (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a1c653b)
* [Orcish tribal embark actually includes wolves, and no longer blows point balance. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/3387874)
* [fixes for itemsyndrome and spawn scripts (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/d3329d0)
* [Orcfort: All orcs now show their castes on embark (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/607f2f9)
* [fix for priest and candelabra interactions (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ae2899b)

[/spoiler]

The unified branch and master branches are currently the same.

Finally, all the changes ever made are:

[spoiler]

* [Update showunitsyndromes.rb (warmist)](https://github.com/pjf/masterwork-dwarf-fortress/commit/85069d2)
* [Removed obsolete utilities. (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/beed811)
* [Fix for being unable to copy weaponry blueprints in the scriptorium (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a96e010)
* [Fix slag being present when turned off in the Settings GUI. (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1913601)
* [Settings GUI: Renamed main button to 'Play', and other fixes (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/f036aa2)
* [Remove 1/2 as zoom in/out. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1bd8528)
* [Fix of Falconne's stocks plugin when melting items. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/673dd63)
* [Combine all NPC orc reactions into GREENSKIN_ORC for easy management. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/7d8b787)
* [Fix swapped two-handed and minimum sizes in NPC orc weapons. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9fa70a1)
* [Enabled fix-armory and diggingInvaders plug-ins (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/229324f)
* [missing @#$% comma (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/49c9da9)
* [blast furnace batch announcements (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ac44d42)
* [Updated unit-info-viewer for DFHack r4 (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/191d872)
* [Dwarf Manual Update Notes (v4g): (There Is No Vic)](https://github.com/pjf/masterwork-dwarf-fortress/commit/76dcad7)
* [Fixed leather references in embark profiles (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/935a3ae)
* [Removed item_a_bonestack! Fake bones are finally dead! (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1251807)
* [Added missing 'S' to MATERIAL(S)_(DEFAULT|WEAK|NORMAL|STRONG) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4c21a64)
* [Update Dfhack Guide.html (There Is No Vic)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9de6268)
* [Updated probability-syndrome.rb (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e0f77d7)
* [Orcfort: Grinding mithril/cobalt/wolfram only requires 4 bars now. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4385fa4)
* [reverted allowing saves to be updated (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/087fa11)
* [minor setting changes, fix save updates (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a1c653b)
* [Orcish tribal embark actually includes wolves, and no longer blows point balance. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/3387874)
* [fixes for itemsyndrome and spawn scripts (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/d3329d0)
* [Orcfort: All orcs now show their castes on embark (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/607f2f9)
* [fix for priest and candelabra interactions (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ae2899b)
* [Import of upstream Masterwork 4g release (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/377e275)
* [updated dwarf therapist to latest version (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/11bb656)
* [new civ options and fixes (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/76cf666)
* [Revert "Fix missing brackets on INVERTED_TILE tags" (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9b0517d)
* [Revert "Add missing braces around INVERTED TILE in masterwork tilesets and Obsidian Soul" (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/2f42577)
* [Restored all tileset grasses to Masterwork 4c settings. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4c87c62)
* [Serious bugfix and clean-up of Obsidian plant_grasses.txt (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/af17c5c)
* [Obsidian: Removed many grasses that *only* existed in Obsidian. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/6e187d1)
* [Updated itemsyndrome.lua courtesy @Putnam3145 and @Thistleknot (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e5b3fd4)
* [Updated all of Falconne's DFHack plugins (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/67112ba)
* [Fixed orc tinkerer to use malachite rather than tetrahedrite (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/62daca8)
* [fix for issue #72 (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a30b0ff)
* [DFHack: Added probability-syndrome.rb - run commands with probabilities! :) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/cf398c0)
* [fix for unchanged values, therapist manual (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/43342c2)
* [Upstream 4g BETA from Meph: (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9ddec31)
* [Dwarves can get influenza, meningitis, and pneumonitis once more. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/d91af8e)
* [Hotkey updates: boneyard - caster (SageEthereal)](https://github.com/pjf/masterwork-dwarf-fortress/commit/7fdefa1)
* [Hotkey update: armok (SageEthereal)](https://github.com/pjf/masterwork-dwarf-fortress/commit/20e6077)
* [Hotkey update: alchemist (SageEthereal)](https://github.com/pjf/masterwork-dwarf-fortress/commit/56c8be3)
* [Removed all (now non-existent) batch clay ractions from kobold entity files. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1cc23be)
* [Orc: Goblin tinkerers can now smelt tetrahedrite. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/3d1c725)
* [Kobolds now unpack mithril singing arrows, not steeloak ones. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/5a42d9e)
* [GH #48 - Completely remove moon arrows and their dastardly crates. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/d2bc0cc)
* [Autoenable dfhack manipulator plugin (SageEthereal)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c22a199)
* [Masterwork 4f release (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/64d903b)
* [fix for input (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c5e6d56)
* [minor cleanup and perf. changes (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/60956a7)
* [additional performance tweaks (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/757aef8)
* [minor cleanup and perf. changes (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ee06c45)
* [additional performance tweaks (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/d6dd147)
* [Orc docs: Removed more mentions of crucibles. Better formatting. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ea9c163)
* [Docs: Updated orcish core industry, incl Blacksmoke and Steamfoundry (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/096f506)
* [Docs: Update orc fortress manual. More correct info, better formatting. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/549ccd3)
* [Updated default setings. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/b63bbfd)
* [Harmonize phoebus grasses fully with masterwork raws (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/38ed1a6)
* [final cleanup for new tab control (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c2a44c6)
* [change to solid backgrounds (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/904e92b)
* [updated main dir files (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/eb144d4)
* [alpha stage commit (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/dbf1a2c)
* [GH #48 - Resolved many missing reactions. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/14046de)
* [Orcs: Add all relevant tanning/studding/upgrade leather reactions. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/250caee)
* [Give all major race itemcorpses appropriate prefixes (corpse -> orc corpse) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/8b604cc)
* [Tar, pitch, and unknown materials are no longer in REACTION_CLASS:CORPSE (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c05cbb1)
* [Fix many malformed headers in raws. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/08f853c)
* [fix for issue #58 (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/15c6bb1)
* [Add missing OBJECT:ENTITY tags to antmen, goblins, gremlins and kobolds. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ea7229b)
* [added more ignore files for performance analysis files (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/08547fe)
* [Goblin civ should be enabled by default. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ef80057)
* [GH #56 : Remove no longer useful research lab from orcs. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/660f375)
* [Add \ALLOW_NONWORKER_TARGETS to all \ALLOW_MULTIPLE_TARGETS syndromes (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/97f6b74)
* [Remove unused and possibly non-operational BLOWGUN_L* inorganics (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/50caa83)
* [Fix many SYN_CLASS tags from forward-slashes to backslashes. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/2361cfc)
* [Orc merchant fixes (Billy Jack)](https://github.com/pjf/masterwork-dwarf-fortress/commit/2a2100d)
* [Merchant shop fixes (Billy Jack)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c47108c)
* [Fix missing 'end' marker in spawn.lua. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4a9d340)
* [more syndrome name fixes (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/702a0c7)
* [fix for biology/speech syndrome names (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e7f7c31)
* [fix for white/black altar missing reactions (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/5887421)
* [Fix 'separate bone' bolt-making reactions. Thanks to GTrax. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e369c7c)
* [Rebalance: Medicine produces five units from two plants. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/0d293e5)
* [Set previously missing YESTREE on BLACK_CAPs in ASCII tileset (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/da2a1a3)
* [Add missing braces around INVERTED TILE in masterwork tilesets and Obsidian Soul (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/96018cd)
* [Normalise tilesets with formatting of harder invaders. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/fc437db)
* [Fix missing brackets on INVERTED_TILE tags (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/635a232)
* [raw changes for new options (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/cc4584c)
* [updated raws and new civ options (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/338f4ce)
* [Add README.md (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/501c63a)
* [Remove all obsolete !NOMORECLOTH! lines. GH #41 (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/be7900b)
* [Add chin-whiskers back onto goats. GH #41 (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/81d9349)
* [Fix typo of _CLAY to CLAY in inorganic_stone_soil.txt (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c946d71)
* [Correct all GOLBINS to GOBLINS. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/f0c5189)
* [Turn bogus [UNTOUCHED] tag into a comment. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/6d667c6)
* [Upgrade to stonesense for DFHack r4 (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ffaa073)
* [removed .suo (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4e1f8cc)
* [GH #36 - Enable simple minerals by default (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4d9a46a)
* [thistleknot: Increase plague immunity (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/24b96a3)
* [Fix typo syntax error in herbalism research reaction. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1d95295)
* [Nerfed diseases v6 by thistleknot. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e09a2e1)
* [Remove plant_fake.txt from tileset directories. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/dc57a7a)
* [Ironhand: Remove pumpkins, sugar-cane, and turnips (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c3240c1)
* [Adjust positioning of black-caps in ASCII/plant_standard.txt (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/12e1527)
* [Remove now redundant WORKER_ONLY tag from reactions. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a9600e2)
* [Update itemsyndrome.lua (Putnam)](https://github.com/pjf/masterwork-dwarf-fortress/commit/42a0439)
* [Manual harmonisation of plant raws across tilesets. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/227fd2e)
* [Manual harmonisation of many tilesets (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c20a464)
* [Even more tileset harmonizations. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/bfc0fab)
* [More tileset harmonizations. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/d21c328)
* [Update settings program from splinterz/settings (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/1565050)
* [Added missing spore-tree saplings to many tilesets. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/41718d8)
* [added deleted preview.png from the merge (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/b7bc8a2)
* [fixes, added 3rd party source (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/f005f3f)
* [Updated Masterwork Dwarf Fortress.exe from Splinterz (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c0ca2e0)
* [fix for backwards 'simple' settings (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9a26638)
* [Add SYN_CLASS:\AUTO_SYNDROME to all SYN_CLASS:\COMMANDs (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4fb2a91)
* [Spacefox: Cave fungus is no longer invisble. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/92c9907)
* [Upstream release - 4e (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/0007f5d)
* [fixed random creature issue (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a798480)
* [tileset color mapping, modified background, about button (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/12fab7c)
* [Incude and enable all of Falconne's plugins for DFHack r4 (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c499e8e)
* [plant_grasses and missing color (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/077c420)
* [final cleanup for release version (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/84311fd)
* [initial commit (Splinterz)](https://github.com/pjf/masterwork-dwarf-fortress/commit/f2ab4b9)
* [DFHack (R4): Eanble mousequery and zone. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/7f342ad)
* [Exported patch files no longer contain branch merge messages. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/32bed48)
* [Remove confusing ITEM_ARMOR_LAMELLAR. Lamellar leather armor remains. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/473aa9f)
* [Remove unproduceable 'mail' armor from raws. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9d27d57)
* [Enable DFHack search plug-in. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/b74e171)
* [Added random command to dfhack (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e23043b)
* [Removed old r3 plug-ins from the DFHack directory. GH #2 (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/dae8306)
* [Automatic harmonization of graphics raws with master files. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/92f48e4)
* [Turrets are now constructed from brass. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/3c29893)
* [Hide root oil can be turned into soap (Billy Jack) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e5c8406)
* [Gun rebalance. All pistols have force/maxvel 25k, muskets 50k (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a1aa9d9)
* [Remove unused items from RAWs. (Oktane, refined warp flasks, down) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/fd90712)
* [Orcish dry-dock: Allow 'collect rusty iron weapons' reaction. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e2d2c42)
* [Update itemsyndrome.lua (Putnam)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9aedec6)
* [gitignore: Ignore save files in git (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a11ea98)
* [Distribute simpler leather patches across all tilesets. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/069910d)
* [Updates to Billy Jack's leather 12 Nov (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/0506f1a)
* [BillyJack's simple leather mods. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/ef801dc)
* [Upstream release - 4d (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a2ae629)
* [Apply dwarf attribute changes to *ALL* attributes. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e050c50)
* [Revert "Typo fix: lengendary mauls give incredible 'strength', not 'stench'." (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/7029f2e)
* [Stonecrafters workshops can make crutches (GH #3) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9a9cbdb)
* [Updated DFHack itself to version 0.34.11-r4 and removed any error-causing plugins (Putnam)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a0d244a)
* [Updated raws for new itemsyndrome (Putnam)](https://github.com/pjf/masterwork-dwarf-fortress/commit/b446e60)
* [Update spawn.lua for DFHack 0.34.11-r4 (Putnam)](https://github.com/pjf/masterwork-dwarf-fortress/commit/96b176b)
* [Updated spawn.lua for DFHack 0.34.11 r4 (Putnam)](https://github.com/pjf/masterwork-dwarf-fortress/commit/97fc92b)
* [Typo fix: lengendary mauls give incredible 'strength', not 'stench'. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e806387)
* [Worldgen: Re-add nicknames and Gaia (thistleknot) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/5cdc3e4)
* [Dwarf attributes are more dwarfy (thistleknot) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e6d71a5)
* [Bloated-tuber glue now reclaims seeds. (Thanks: Thistleknot) (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/886d53b)
* [Updated the description of a spoiler creature. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/7f27872)
* [Correct typos in zombie descriptions. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/551f46c)
* [Upstream Masterwork Dwarf Therapist R4 20.6.6 (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/cfea2c4)
* [creature_birds.txt and creature_subterranean.txt files now use APPLY_CREATURE_VARIATION. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/2a95d8e)
* [Dwarves no longer have ludicrously valuable body parts. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4375296)
* [Added the Blacksmoke Furnace to Orc Fortress manual. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/a0ca456)
* [Updated itemsyndrome to Putnam's 0.34.11 r4 patched release. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/e9d9dda)
* [Upstream release - 4c (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4a3ba62)
* [Enable blueprints for the orcish tech-tree. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/c2b210c)
* [Glaives are now use the spear skill, rather than whip. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/63ea9df)
* [Bone masks can be crafted at the orcish tribal gearcrafter. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/437da3a)
* [Fountains require tears of armok and provide water. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/4be6068)
* [Warlocks have much more flexible ethics now. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/9623fd8)
* [Fix composite bow power levels to 4000. (McTeellox)](https://github.com/pjf/masterwork-dwarf-fortress/commit/0a76e17)

[/spoiler]

### Downloading

The distribution is updated whenever I apply a patch. There are two downloads I recommend you chose from:

* The **[gold release](https://github.com/pjf/masterwork-dwarf-fortress/archive/gold.zip)** contains all bugfixes and improvements which are considered stable. It is always based upon the most recently release of Masterwork Dwarf Fortress.
* The **[beta release](https://github.com/pjf/masterwork-dwarf-fortress/archive/beta.zip) (recommended)** is the same as the gold release, but with additional changes which are not yet considered completely stable. Things don't get placed into beta until we're pretty sure they work, so it's recommended for most users, but occasionally things will still be a bit rough around the edges.

Both downloads are based on **the latest release of Masterwork**, and both include an updated release of Dwarf Therapist.

There's also a release for the very, very brave, but if it's broken, you can't complain. ;)

[spoiler]

* **The [alpha release](https://github.com/pjf/masterwork-dwarf-fortress/archive/alpha.zip) is the same as the beta release, but also includes *experimental features and bugfixes*. Things here may be completely broken, but you're welcome to try it if you like.
* [alpha release (patches only)](https://dl.dropboxusercontent.com/u/9702672/MWDF/MWDF-patch-alpha.zip)

[/spoiler]

If you already have the latest release of Dwarf Fortress, you can download patch files which *should* update your distributions to the Studded With Patches versions of the files. These are automatically generated, and are not guaranteed to work. If in doubt, use the zips above.

* [gold release (patches only)](https://dl.dropboxusercontent.com/u/9702672/MWDF/MWDF-patch-gold.zip)
* [beta release (patches only)](https://dl.dropboxusercontent.com/u/9702672/MWDF/MWDF-patch-beta.zip)

### Contributing

MWDF-SWP is **[hosted on github](https://github.com/pjf/masterwork-dwarf-fortress)**, so you'll want to [get yourself a github account](https://github.com/join), which only takes a few seconds.

The **[SWP Contributor's Guide](https://github.com/pjf/masterwork-dwarf-fortress/wiki/Contributor's-guide)** is a wiki page which contains information on how to report bugs, contribute patches, and other useful information. If you feel it's missing something, then please add it.

Git makes it super-easy to switch between versions. `git checkout MWDF_4b` gives you the offical 4b release, likewise you can `git checkout MWDF_4c` (and 4d, and 4e, and 4f, and 4g).

To see the last commit on your branch, you can `git show` or `git log`. I find that `git log --oneline --no-merges` is great for seeing history. And you can `git show ID` with any of the IDs (in the left column) to see what the changes are. However I personally find the network view on github to be most useful.

The branches in your fork won't automatically update from the branches in my fork until you ask them to. You can use `git remote -v` to see what other repositories your git set-up knows about. If mine isn't there, you can add it with `git remote add pjf git@github.com:pjf/masterwork-dwarf-fortress.git`. You can then `git fetch pjf` to download everything from my repo (which should be pretty swift!) and `git merge pjf/master` or `git merge pjf/unified` to merge a remote branch into your own.  If you want you can get fancy and set up pull targets, but I don't quite have time to get into that here.

One of the best things is that provided you can use `commit` and `push`, I can pretty much do the rest from my end. I can see when you've pushed commits, merge them into my branches, and even send you `pull requests` which will merge my changes back into yours. So don't worry if any of the advanced commands seem hard at first, you can totally start with the basics.  Github also has a bootcamp which goes through the basics, and there are lots of tutorials on-line.  Don't be afraid to try things out, it's super-easy to undo things in git (that's what `git revert` does).

To make a pull request on github, go to the [main repository pull request page](https://github.com/pjf/masterwork-dwarf-fortress/pulls) and create a new request for your changes. Use 'compare across forks' to compare the branch (gold) to your branch, and submit the pull request. 

### Thanks

Super-thanks goes to Meph, and all the Masterwork contributors, for making such an amazing mod.
Special thanks to Meph again, for giving me permission to publicly host a development branch to solicit bugfixes and improvements.
Thanks goes to thistleknot, for being consistently encouraging in my efforts. ;)
Thanks to Putnam, for integrating DFHack r4!
Thanks to Splinterz, for the new settings manager!
Thanks to Falconne, for all the updated DFHack plug-ins!
And a big thank you goes to *you*, for testing and contributing!

---

This top-post is generated automatically!  You can [edit it in markdown format](https://github.com/pjf/masterwork-dwarf-fortress/wiki/Studded-With-Patches) if you think it's missing something.  **Be bold** with your edits, they're easy to undo!
