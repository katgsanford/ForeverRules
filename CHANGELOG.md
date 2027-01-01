# Forever Rules changelog

Newest first. Every change lists the date, what changed, old and new value, and the source.

## Version 14, 2027-01-01

Scheduled review. Blizzard has published nothing new on Forever combat since 2026-12-29: no hotfix list after December 18, no class post after the December 21 Mage tuning, Known Issues still the November 5 edition. This run corrected the hit table instead, which still rested on one beta-era guide.

### Build
- Unchanged: 1.60.1.71619. Current on https://foreverchanges.pro/patch-notes, https://wowforevertalents.com/patch-notes/ and https://talentsforever.com/hotfixes, read from copies saved January 1. Test realm still 1.60.2.71567. wago.tools/builds was not tried again, it refuses automated reading.

### Changed
- combat.spellHit[0]: 0.97 -> 0.96 (4% miss vs same level), reported, src wct-stats -> ec-hitcap.
- combat.spellHit[3]: 0.84 -> 0.83 (17% miss vs raid boss), reported, src wct-stats -> ec-hitcap.
- combat.physicalHit[3]: 0.91 -> 0.92 (8% miss vs raid boss), reported, src wct-stats -> ec-hitcap.
- combat.physicalHit[0]: value stays 0.95, src wct-stats -> ec-hitcap.
- combat.spellMaxHit: 0.99 unknown -> 1.0 reported, src wct-stats -> cc-hitcap. ConquestCapped: the 1% always-miss rule "is gone". ExpCarry cites a raid log analysis that found no spell misses at or above 17% in its capped sample.
- Why: https://expcarry.com/wow-forever-hit-cap-expertise (December 23) takes the same-level and raid values from client tooltip text and cites a log analysis with no misses at 8% or above in 15,047 melee specials and 2,902 Hunter shots. https://conquestcapped.com/guides/wow-forever/wow-forever-hit-cap/ (December 29) says they are the numbers the character panel shows. https://www.method.gg/wow-forever/how-does-hit-chance-work-in-wow-forever and https://rankedboost.com/world-of-warcraft/forever/stats/hit/ give the same raid values. Not confirmed by Blizzard, so reported.
- Effect: Forever Spellmath reads spellHit and spellMaxHit. Its spell hit estimate drops 1 point vs same-level and raid boss targets, and its cap rises from 99% to 100%.
- New source keys: ec-hitcap, cc-hitcap.
- ForeverRules.toc: Version 13 -> 14, X-Updated 2026-12-29 -> 2027-01-01.

### Bugs
- None changed. No source reports a fix for any open bug.

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Conflicts between sources
- https://www.warcrafttavern.com/forever/guides/stats/ still gives 3% and 16% for spells, 9% for melee vs raid bosses, and calls the 1% floor unknown. It names no source for the numbers, so the four agreeing guides win.
- Method suspected in October that a 1% miss remains, untested. https://rankedboost.com/world-of-warcraft/forever/stats/hit/ notes Blizzard hasn't said.

### Seen but not added (no key in Rules.lua, or not confirmed)
- +1 and +2 levels: ExpCarry lists 5% and 6% for spells and 5.5% and 6% for melee, taken from the WoWSims Forever code and not measured. They match the Classic values here, which stay classic. Another compilation it cites has 5.2% and 5.4% for melee.
- Dual wield white hits: 24% miss vs same level, about 27% vs raid bosses (Method says 29%).
- RankedBoost estimates 10 rating per 1% hit and 14 per 1% crit at level 60. ConquestCapped says gear hit is a flat percentage. Conflict, worth a look at an item in game.
- Glancing numbers differ between Destructoid (40% chance, 35% less damage vs raid bosses) and ConquestCapped. Not added.
- Blizzard's December 18 team letter, as reported by https://www.gamerfuzion.com/world-of-warcraft-forever-team-letter-balance-changes-slow-down-new-year-plans/: recent change frequency "will not be the norm going forward". Hardcore goes live February 4, 2027.
- Could not read: the Icy Veins news list (server error) and the Blizzard letter itself. Wowhead's Forever news list was not retried, it came back empty on December 29.

## Version 13, 2026-12-29

Merge. Kat chose to move the scheduled review from the _classic_beta_ folder to this one, the copy the live game loads.

- Rules.lua replaced with the _classic_beta_ copy (its version 10, 2026-12-29), numbered 13 here so the version keeps rising. Build 1.60.1.70685 -> 1.60.1.71619.
- The four "Beta folder version" entries below come from that copy and carry every change with sources. This copy already had the October PvP crit, Retribution Aura and threat fixes they mention as missed.
- Source keys from this copy that no value uses were dropped (the gh-build keys except 70291 and 70058, and wcl-builds). Their URLs stay in the entries below.
- The _classic_beta_ copy is no longer updated.

## Beta folder version 10, 2026-12-29

Scheduled review of everything published since 2026-12-25, plus corrections for October fixes this copy had missed. Blizzard has posted no hotfix list after December 18 and no class post after the December 21 Mage tuning. The Known Issues thread is still the November 5 edition.

### Build
- Unchanged: 1.60.1.71619. Still current on https://kovarel.com/wow-forever/patches, https://foreverchanges.pro/patch-notes and https://metammo.com/wow-forever/patch-notes. The 1.60.2 test realm is at 71567 (December 17 to 19), Hardcore testing, not used. wago.tools/builds refuses automated reading, so the wow_classic_beta row was not checked.

### Changed
- combat.bearCritRageBonus: value stays 1.0, status reported -> confirmed, src wowgg-oct8 -> bz-devnotes-oct8. Blizzard, October 8: "Additional Rage generated from landing Critical Strikes increased to 100% increased Rage (Was 75%)." https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-8/2360696/5
- combat.warriorCritRageBonus: note only, now points to bearCritRageBonus.
- New source keys: bz-devnotes-oct8, gh-build-70291, ws-pet-creature.
- ForeverRules.toc: Version 9 -> 10, X-Updated 2026-12-25 -> 2026-12-29.

### Bugs
- pvp-crit-half: fixedIn nil -> 1.60.1.70291, src wh-pvpcrit-bug -> bz-devnotes-oct8. Blizzard, October 8: "Critical strikes in PvP no longer have reduced efficacy." Same post. Versions 7 to 9 of this file wrongly kept it open. 70291 is the first build recorded after the post (https://github.com/ElliotWood/Forever/pull/757, as read by the October 13 review in the _forever_ copy, not read again today).
- ret-aura-target-sp: fixedIn 1.60.1.70425 -> 1.60.1.70291, src wowgg-oct8 -> bz-devnotes-oct8. Same post and build reasoning.
- debuffs-no-threat: still open, Demoralizing Shout removed from spells. Blizzard, October 8: Demoralizing Shout and Demoralizing Roar "Now puts some threat on all affected targets." October 15: Faerie Fire "Now generates threat while in Bear Form or Dire Bear Form". https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-15/2360696/6
- New pet-creature-type-bonus (pet, attackpower, spellpower), reported, fixedIn 1.60.1.71619. Since December 23, Hunter pets, Summon Hawk hawks and Warlock demons share the owner's Attack Power against a creature type, and demons also share Spell Damage against one. Data trackers only, no Blizzard note. The amounts are filled in by the server and nobody has measured them. https://github.com/wowsims/forever/issues/1802 and https://foreverchanges.pro/patch-notes
- Unchanged (open): glancing (3 entries), arcane-missiles-pushback, next-attack-queue, bear-armor-mult, eureka-partial, parry-block-behind, revelation-autoattack-crit. The November 5 live Known Issues post lists none of them, but says it "is not a comprehensive list", and no fix note was found, so they stay open.

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Two copies of this file
- This folder (_classic_beta_) and _forever_\Interface\AddOns\ForeverRules drifted apart in October. The _forever_ copy, the one the live game loads, is at its own version 12 from 2026-10-30 and has none of the December entries. This review edited only this folder, as its instructions say.

### Seen but not added (no key in Rules.lua, or not confirmed)
- Arcanum of Rapidity +1% haste including casts (December 22): now seen by wowforevertalents, MaxDPS and vi.ki. Still an enchant with no Blizzard note, so combat.hasteOnGear stays false.
- Reckless Swings global cooldown 1.0 -> 1.5s: RealmList says it was pushed on the Chinese service only; other trackers don't limit it. Unclear. https://realmlist.org/resources/briefings/forever-undocumented-december-23-pet-soul-bag-los-hotfixes/
- Sniper Shot ranks share one 15s cooldown; Volley and Blizzard check line of sight (not tested in game per the same page).
- Scarlet Judge's Mace is now a Rare caster mace (kovarel dates it December 27, MaxDPS lists it under build 71619).
- Could not read: wago.tools/builds, Wowhead's Forever news and blue tracker lists (empty page shells) and the Icy Veins news list (server error). Blizzard's posts were checked through the forum and four other trackers instead.

## Beta folder version 9, 2026-12-25

Scheduled review of everything published since 2026-12-08: Blizzard hotfixes of December 9 through 18, the December 21 Mage tuning post (live December 22 US, December 23 EU), the 1.60.2 PTR opening and the newest client builds. No new Known Issues edition (still November 5). No new Development Notes for live; the 1.60.2 PTR (Hardcore ruleset, Skyborne SD models) opened December 15/16 with no combat notes yet.

### Build
- Build: 1.60.1.71309 -> 1.60.1.71619. Client builds since the last review: 71346 (December 9, raid update), 71427 (December 14), 71542 (December 17/18), 71619 (December 22). 71619 is listed as current by https://kovarel.com/wow-forever/patches (new key kv-patches), https://classicwowforever.com/blue-tracker/ and https://wowforever.vi.ki/development-and-release (which says Blizzard's version server listed it for the Americas and Europe on December 22). Same decision as versions 7 and 8: the field tracks the newest live build, since the beta ended in October. wago.tools/builds still refuses automated reading, so the wow_classic_beta row could not be checked. The 1.60.2 PTR build (71347 per https://warcraft.wiki.gg/wiki/Patch_1.60.2/API_changes) is a test realm build and not used.

### Changed
- New source keys: wt-hotfix-dec15, wt-hotfix-dec16, pb-hotfix-dec17, bz-hotfixes-dec18, bz-mage-dec22, kv-patches.
- Bug lane list in the comment extended with haste, resist, attackpower.
- ForeverRules.toc: Version 8 -> 9, X-Updated 2026-12-08 -> 2026-12-25.
- No combat, talent or item value changed. No source this period touched crit multipliers, the hit tables, the 1% spell hit floor, rating conversions, wand rules or talent point totals.

### Bugs
- New set-bonus-not-activating (proc), confirmed, fixedIn 1.60.1.71427. Blizzard, December 15: fixed a bug that kept the Rock Sentinel Slicer, Matron's Call and Spirit of Eskhandar 4-piece set bonuses from activating. Source: https://www.warcrafttavern.com/forever/news/class-adjustments-raid-nerfs-wow-forever-hotfixes-for-december-15/
- New fury-enrage-crit-taken (crit), confirmed, fixedIn 1.60.1.71427. Blizzard, December 16: "Fixed an issue with the Fury Warrior Enrage talent not granting the correct damage increase from the Warrior being hit with a critical strike." Source: https://www.warcrafttavern.com/forever/news/even-more-raid-nerfs-wow-forever-hotfixes-for-december-16/
- New rain-of-fire-haste (haste), confirmed, fixedIn 1.60.1.71542. Blizzard, December 17: "Fixed an issue where Rain of Fire's channel was benefitting from Haste." Source: https://patchbot.io/games/world-of-warcraft-forever/articles/2788-hotfixes-december-17-2026
- New arcane-subtlety-missing (resist), confirmed, fixedIn 1.60.1.71542. Blizzard, December 17: "Arcane Wrath now correctly benefits from the Gnome racial Eureka! and the Arcane Subtlety talent." and "Counterspell now correctly benefits from the Arcane Subtlety talent." Same source.
- New creature-ap-set-ranged (attackpower), confirmed, fixedIn 1.60.1.71542. Blizzard, December 18: "Fixed a bug preventing some creature-specific Attack Power set bonuses from correctly affecting Ranged Attack Power." Source: https://www.wowhead.com/forever/blue-tracker/news/us/wow-forever-hotfixes-december-18-2026-world-of-warcraft-blizzard-news-24315281
- eureka-partial: still open, checked 2026-10-02 -> 2026-12-25, desc extended. The December 17 Arcane Wrath line is a partial fix. Blizzard does not say the wider issue is solved.
- fixedIn convention: hotfixes are server-side, so fixedIn is the live client build on the hotfix day. December 15 and 16 -> 71427 (live from December 14). December 17 and 18 -> 71542 (trackers date it December 17 evening PT and December 18). If you'd rather use 71427 for the December 17 fixes, change those two entries.
- pvp-crit-half: unchanged (open). No hotfix from December 9 to 22 mentions PvP crit damage. Still worth a duel check.
- revelation-autoattack-crit: unchanged (reported). No new word.
- Glancing (3 entries), arcane-missiles-pushback, next-attack-queue, bear-armor-mult, parry-block-behind, debuffs-no-threat: unchanged (open). Nothing in this period's hotfixes covers them. The Plated Armorfish Bear Form armor line shows again on the December 15 hotfix page, but it's the December 1 entry still listed on the living post, not a new fix.

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Seen but not added (no key in Rules.lua, or not confirmed)
- Haste: Arcanum of Rapidity changed from +1% melee and ranged attack speed to +1% haste including spell casts, December 22. Not in Blizzard's notes, seen in the wago.tools hotfix log by https://kami-labs.fr/en/wow-forever/arcanum-de-rapidite-wow-forever-hate-des-sorts/ and https://maxdps.com/forever/patch-notes/2026-12-22. It's an enchant, not gear, so combat.hasteOnGear stays false. Worth an in-game cast time check.
- Spell power coefficients set to 0% on December 22, per MaxDPS's file diff only: Dragonbreath Chili, Shadow Oil, Frost Oil, Blackblade of Shahram, Venomhide Poison, plus four future-raid procs. MaxDPS's own page says the diff compared 71542 with itself, so treat as unconfirmed. https://maxdps.com/forever/patch-notes/2026-12-22
- Mage tuning, live December 22 (US) and 23 (EU), Blizzard: Pyroblast impact +11%, Fire Blast +9%, Fireball impact +13%, Scorch +12%, Arcane Missiles +13%, Arcane Blast +14%, Arcane Wrath +19%, all base damage. Blizzard expects more class changes in January. https://us.forums.blizzard.com/en/wow/t/2457893/1 (key bz-mage-dec22)
- December 15 class pass (Blizzard): Paladin Holy Shock base healing +100%, larger Oath of Light and Flash of Light bonuses; Priest Soul Warding discount up, Penance healing doubled, Power Infusion now also on the Priest; Shaman Riptide shorter cooldown and more scaling, Chain Heal bonus from Riptide up, Mana Tide Totem +25% mana; Warrior Spearing Strike now generates 15 Rage with a 15s cooldown (was a 15 Rage cost, 20s), Fury Enrage reworked into chance-based damage bonuses, Iron Will 3 points for 5/10/15%. Source: wt-hotfix-dec15.
- December 14: Winter's Chill chance with Frostbolt now scales with that Frostbolt's cast time against max rank cast time. December 11: higher base absorb and healing on lower ranks of some Mage, Priest and Warlock spells (Mana Shield, Drain Life and others). Rank coefficients themselves not mentioned, so rankCoefficientPlateauLevel stays.
- December 22 per MaxDPS: Warrior Reckless Swings GCD 1.0 -> 1.5s; drinks and rations +25% mana.
- Items: raid loot from Barrow Deeps, Hyjal Summit and Onyxia's Lair modestly improved (December 14), no numbers. Darkmoon Card: Heroism had its city bonus activation chance at all times inside cities, fixed December 17 (not added, affects cities only). No news on the hidden item share.
- Raid and dungeon tuning December 10 to 18 (boss and trash health and damage cuts) doesn't touch player math.
- Could not read: wago.tools/builds (robots), the Blizzard news hotfix page (metadata only). Hotfix text came from the Blizzard forum raw post, PatchBot and Warcraft Tavern copies of Kaivax's posts.

## Beta folder version 8, 2026-12-08

Scheduled review of everything published since 2026-12-04: Blizzard hotfixes of December 4, 7 and 8, the December 7 class tuning pass and the newest client build. No new Known Issues edition (still November 5).

### Build
- Build: 1.60.1.71139 -> 1.60.1.71309. Client build dated December 5 by https://metammo.com/wow-forever/patch-notes (new key mm-patch-notes). https://theforeverera.com/en/builds/ says it was detected on the Battle.net CDN on December 5. No source lists anything newer. Same decision as version 7: the field tracks the newest live build. wago.tools/builds still refuses automated reading.

### Changed
- New source keys: bz-hotfixes-dec8, mm-patch-notes.
- Bug lane list in the comment extended with proc.
- ForeverRules.toc: Version 7 -> 8, X-Updated 2026-12-04 -> 2026-12-08.
- No combat, talent or item value changed. No source this period touched crit multipliers, hit tables, the 1% spell hit floor, ratings, haste, coefficients, wands or talent point totals.

### Bugs
- New revelation-holy-shock-consumed (crit), confirmed, fixedIn 1.60.1.71309. Blizzard, December 8: Revelation "is no longer incorrectly consumed by the initial cast of Holy Shock and Light's Vigil", which had stopped both from critting. Source: https://news.blizzard.com/en-us/article/24315281/wow-forever-hotfixes-december-8-2026
- New hunter-pet-hit-excess (hit, pet), confirmed, fixedIn 1.60.1.71309. Blizzard, December 8: "Hunter pets were gaining too much hit chance, and now they gain hit chance from the Hunter's Ranged Hit Chance." Same source.
- New pet-autoattack-damage-bonus (pet), confirmed, fixedIn 1.60.1.71309. Blizzard, December 8, Hunter and Warlock: "Pet auto attack damage reduced by 20%", described as a fix for an unintended pet damage increase. Same source. Ties in with the December 4 Hunter note that Summon Hawk was cut about 25% for "an unintended increase to pet damage that was part of a previous fix".
- New set-bonus-double-proc (proc), confirmed, fixedIn 1.60.1.71309. Blizzard, December 8: the Iceblade Hacker, Warblade of Caer Darrow, Dreadfrost Saber and Defias Enforcer's Garb set bonus "could be incorrectly activated by non-damaging attacks or could be incorrectly activated twice by Execute." Same source.
- Hotfixes are server-side, so 71309 is the live build they landed on, same convention as version 7.
- revelation-autoattack-crit: unchanged (reported). The December 8 Revelation fix covers Holy Shock and Light's Vigil only, not the auto-attack report.
- pvp-crit-half, glancing (3 entries), arcane-missiles-pushback, next-attack-queue, bear-armor-mult, eureka-partial, parry-block-behind, debuffs-no-threat: unchanged (open). No hotfix from December 4 to 8 mentions any of them.

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Seen but not added (no key in Rules.lua)
- Shaman Maelstrom Weapon now adds 1/3/5/7/9% spell hit per stack and 3/6/9/12/15% Lightning Bolt damage per stack. Live December 7 (announced last review). Elemental Call of Thunder also halves Lightning Bolt and Chain Lightning mana cost. Lightning Mastery cooldown 3 -> 2 min.
- December 7 tuning (Blizzard): Druid Natural Reaction dodge 2/4/6/8/10% (was 1-5%), Thick Hide armor per level 1/2/3 (was 0.66/1.33/2), Lacerate 20% weapon damage per stack (was 10%), lower Maul, Lacerate and Primal Bite threat. Paladin Righteous Fury threat 80% (was 33%), Seal of Fury, Judgement of Fury and Holy Shield damage about -18%, Seal of Fury absorb 100% (was 50%), Improved Righteous Fury 4/8/12% (was 3/6/9%), Holy Shock base healing +20%, Oath of Light about +50%. Priest Shadow Weaving 3% per stack (was 2%), Improved Mind Flay 18/25% per tick (was 10/20%). Rogue Eviscerate +11%, Deadly Poison +35%, Instant Poison +20%, Garrote and Rupture +18%, Mutilate 100% weapon damage (was 90%) and +50% vs poisoned (was 20%), Aggression 10/20/30% (was 5/10/15%), Hemorrhage 145% (was 100%), 210% with a dagger (was 145%), Death Mark stored-damage cap +50%. Sources: https://www.wowhead.com/forever/news/off-screen-talents-fixed-class-tuning-now-live-wow-forever-hotfixes-for-december-384134 and https://www.icy-veins.com/wow-forever/news/big-pre-raid-class-tuning-pass-in-wow-forever-december-4th-and-7th/
- Source conflict: wowforevertalents' client diff shows Improved Mind Flay 18/35%, Blizzard's post says 18/25%. It also lists Rogue Dual Wield Specialization 50/100% off-hand damage (was 25/50%), "not in Blizzard's post". https://wowforevertalents.com/patch-notes/
- Death Mark cap per wowforevertalents: 248 (was 165) + 6% (was 4%) of Attack Power, multiplied by (1 + crit chance). Fan datamine only.
- Build 71309 client data per metammo: Druid Balance talent renames and rank changes (Improved Starfire 5 -> 2 ranks, Dreamstate, Starlight Wrath, Moon and Stars), Moonkin Form and Starfire spell data changed. No numbers given.
- December 8: Hunter and Warlock pets base health and health scaling +25%, Mend Pet and Health Funnel +25%. Touch of the Grave 5% -> 4% of max health, heals 25% more.
- December 7: some early-development Priest and Hunter talents were reachable off screen, now removed and refunded. Potions of Demon Slaying and Beast Slaying now grant Ranged Attack Power. Some items didn't display their expertise (display only).
- December 7: Bind-on-Pickup boss loot now limited to players present at the kill.
- Could not read: wago.tools/builds (robots) and the Icy Veins December 7 hotfix article (client error).

## Beta folder version 7, 2026-12-04

Scheduled review of everything published since 2026-10-04 (two months, the first review since then). The beta ended in late October and WoW Forever launched on November 4, so this covers the last beta updates (October 8, October 15, October 26 racials), the November 2 launch notes and the live hotfixes up to December 4.

### Build
- Build: 1.60.1.70205 -> 1.60.1.71139. Decision: the beta is over, so the field now tracks the newest live build. 71139 (November 25, with hotfixes on top through December 4) is listed as current by https://foreverchanges.pro/patch-notes, https://talentsforever.com/builds and https://wowforevertalents.com/patch-notes/. The newest build any source labels beta is 1.60.1.70753 (November 2, talentsforever); 70790 is listed there as the launch build. wago.tools/builds still blocks automated reading, so the wow_classic_beta product row could not be checked. If you'd rather keep this field beta-only, set it back to 1.60.1.70753.

### Changed
- New combat.wandStandStill: 0.5 confirmed. Blizzard, October 15: "Wands now require you to stand still for 0.5 seconds before shooting, matching early versions of World of Warcraft." Auto Shot got the same rule. Source: https://eu.forums.blizzard.com/en/wow/t/631316/6 (new key bz-devnotes-oct15)
- New combat.bearCritRageBonus: 1.0 reported. wow.gg's summary of the October 8 notes: "Bonus rage from the Druid's own critical strikes has been increased from 75% to 100%." Blizzard's own text not seen (October 1 notes had 75%), so reported only. Source: https://wow.gg/guides/wow-forever-beta-tuning-08-10-26 (new key wowgg-oct8). Closes the open question from versions 4 and 5.
- New source keys: bz-devnotes-oct15, wowgg-oct8, bz-hotfixes, iv-hotfix-dec1, fc-patch-notes, bz-known-issues-live.
- Bug lane list in the comment extended with pet.
- ForeverRules.toc: Version 6 -> 7, X-Updated 2026-10-04 -> 2026-12-04.

### Bugs
- ret-aura-target-sp: fixedIn nil -> "1.60.1.70425", src bz-known-issues -> wowgg-oct8. October 8 notes: Retribution Aura "now uses the Paladin's own spell power instead of that of the ally being attacked"; base damage back to Classic (about -33%), SP ratio 13.3% -> 6%. Blizzard gives no build; 70425 (October 15) is the first numbered build after October 8, so the fix is in it at the latest. Source: https://wow.gg/guides/wow-forever-beta-tuning-08-10-26
- New pet-melee-crit-zero (crit, pet), confirmed, fixedIn 1.60.1.71139: Hunter and Warlock pets had 0% crit on melee basic attacks; Summoned Hawks had about 5% too little crit. Blizzard hotfix November 25: "Fixed an issue where pets had 0% critical strike chance on melee basic attacks." Source: https://www.wowhead.com/forever/blue-tracker/news/us/wow-forever-hotfixes-december-4-2026-world-of-warcraft-blizzard-news-24315281
- New demon-pet-spell-crit (crit, pet), confirmed, fixedIn 1.60.1.71139: Succubus and Incubus had the wrong spell crit chance (about 5% too high). Hotfix December 1. Sources: https://www.icy-veins.com/wow-forever/news/big-hp-buffs-for-everyone-enemy-damage-increased-class-fixes-wow-forever-hotfixes-december-1st/ and https://foreverchanges.pro/patch-notes
- New item-bleed-armor (armor), confirmed, fixedIn 1.60.1.71139: bleeds from items such as Barman Shanker were partly reduced by target armor. Hotfix December 1. Source: the Icy Veins December 1 article above.
- Hotfixes are server-side, so 71139 is the live build they landed on, not a new client build.
- pvp-crit-half: unchanged (open). An automated summary of Blizzard's development notes thread mentions "Critical strikes in PvP no longer have reduced efficacy" (October 8), but the line could not be found in Blizzard's text, the October 15 post, the wow.gg October 8 summary or any hotfix post. Kept open. Worth a quick in-game check with a duel.
- debuffs-no-threat: unchanged (open), partly fixed. October 8 (wow.gg): Demoralizing Roar and Demoralizing Shout now generate threat on all affected enemies. October 15 (Blizzard): "Faerie Fire: Now generates threat while in Bear Form or Dire Bear Form". Faerie Fire outside Bear Form and other debuffs not covered.
- bear-armor-mult: unchanged (open). December 1 hotfix fixes one item only: "The Plated Armorfish no longer has its Armor multiplied by Bear Form and Dire Bear Form."
- eureka-partial: unchanged (open). October 15: "Eureka!: Now an 8 second buff with no charges. Same effect on damage and ability costs. Now also benefits Power Word: Shield." No statement that the partial-coverage bug is fixed.
- revelation-autoattack-crit: unchanged (reported). November 25 hotfix changed something else: Revelation now rolls once per AoE wave instead of per target and no longer covers the full duration of channels. The auto-attack crit report is not addressed.
- Glancing (3 entries), arcane-missiles-pushback, next-attack-queue, parry-block-behind: unchanged (open). The newest Known Issues post (November 5, https://us.forums.blizzard.com/en/wow/t/known-issues-wow-forever-updated-nov-5/2402363) lists no combat issues at all, but doesn't say these are fixed, and no patch note or hotfix mentions them.

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Seen but not added (no key in Rules.lua, or not confirmed)
- Stamina: 15 health per point above 20 (was 10), December 1 hotfix, also in PvP. Food, bandage and healing potion healing +25%; drink mana +25%. Outdoor enemies +20% damage, level 50+ dungeons +10%.
- Racials, October 26: Human Ruthless crit 2% -> 1%; Orc Savage (+1% crit) removed; Dwarf Earth Fury (+2% crit damage) removed, new Dwarf Artisan's Precision +1% hit with spells and attacks; Tauren Endurance now only 5% health.
- Hit talents, November 2: Mage Precision (renamed from Elemental Precision, 3 points) 2/4/6% hit with all spells; Paladin Divine Precision 4/8% Holy hit (was 6/12/18%). Paladin Judgement uses ranged hit (November 11); Judgement of Command counts as melee (November 13). From December 7 (announced, not yet live): Shaman Maelstrom Weapon adds 1/3/5/7/9% spell hit.
- Crit talents, November 2: Paladin Conviction 2/4/6% crit to all spells and attacks; Mage Critical Mass 3 points 6% (was 10%), Incineration 5 points 10%; Arcane Mind doubles Arcane crit damage; Shaman Call of Thunder +5% Lightning Bolt and Chain Lightning crit, Lightning Overload 10/20/30%; Rogue Lethality 2 points +10/20% crit damage; Priest Vampiric Embrace healing can't crit. November 25: Balance Eclipse adds 7/13/20% Wrath crit at all times.
- Coefficients: Retribution Aura and Thorns SP ratio 13.3% -> 6% (October 8); Consecration tick 0.095 -> 0.042 and Fire Nova 0.214 -> 0.143 (October 16, from a summary only); Warlock Wrack 0.286 per second (November 2); Wild Growth healing 3.3% -> 6.6% (November 13); Rogue Deadly Poison AP 0.0045 -> 0.009, Instant 0.005 -> 0.01; Hunter Arcane Shot AP 0.1 -> 0.15, Serpent Sting tick 3% -> 5%.
- Low ranks, November 2: talents no longer lose trigger chance on low-rank spells, except Arcane Concentration, Frostbite and Fingers of Frost on ranks learned more than 12 levels below you. This is proc chance, not the spell power penalty, so rankCoefficientPlateauLevel (20, reported) stays as is.
- Haste: Skyborne Wind-Blessed 3% -> 2%. Still no haste rating seen on gear, so hasteOnGear stays.
- Items: Fengus' Ferocity and Darkmoon Faire buffs gave twice the intended spell power, fixed November 23. Blessed Band of Light lost its Hit stat (November 13). No new numbers on the hidden item share.
- Damage tuning: launch notes (November 2) raised damage for every class and creature health to match. December 4 Hunter nerf is live: Arcane Shot about -30%, Hunter's Mark 143 -> 90 ranged AP, Trueshot Aura 100 -> 90, Lone Wolf 20% -> 15%, Summon Hawk about -25%. A Druid, Paladin, Priest, Rogue and Shaman pass is announced for Monday December 7, before raids open December 9. The Icy Veins article on it (https://www.icy-veins.com/wow-forever/news/big-pre-raid-class-tuning-pass-in-wow-forever-december-4th-and-7th/) would not load, so the next review should read it.
- Player report linked from the November 5 Known Issues post: Hunter Auto Shot prevents other abilities from casting. Not on the official list, not added.
- No new source on spell or melee crit multipliers, the hit tables, the 1% spell hit floor, rating conversions, wand crit or talent point totals.
- Could not read: wago.tools/builds (robots), wowf.io patch notes (robots), the Icy Veins news index and its December 3 and December 4/7 articles (site errors).

## Version 12, 2026-10-30

Scheduled review. The beta closed October 23. Client builds kept coming before launch; two trackers agree on 1.60.1.70685 (October 28). Blizzard's only new combat post is the October 26 racial pass, which touches no key or listed bug.

### Changed
- Build: 1.60.1.70532 -> 1.60.1.70685. WCLBox (https://wowforever.wclbox.com/en/buding) lists "1.60.1.70685 (October 28, 2026)" as its current build, after 1.60.1.70658 the same day. ForeverChanges (https://foreverchanges.pro/patch-notes) lists the same two builds on October 28, plus 1.60.1.70634 on October 27. Blizzard posted no notes for any of them.

### Bugs
- None changed. Known Issues thread (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-8/2352687): last post is still Kaivax's October 8 post 7, first post last edited 2026-10-08. Development Notes (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-8/2360696): new posts 7 (October 26) and 8 (October 27) are a racial pass only; the first post's October 26 edit is the title. None of it names a listed bug.
- eureka-partial: stays open. The October 26 notes don't mention Eureka!, and the Known Issues line ("Eureka does not affect every Damaging Spell or Healing Spell for some classes.") is still up.
- revelation-autoattack-crit: thread still has only the September 28 report and no Blizzard reply, so it stays reported.

### Added sources
- wcl-builds: https://wowforever.wclbox.com/en/buding
- fc-patch-notes: https://foreverchanges.pro/patch-notes

### Conflicts with tested values
- None.

### No key in Rules.lua (not added), from the October 26 notes (https://us.forums.blizzard.com/en/wow/t/2360696/7)
- Crit: Human "Ruthless now increases critical chance by 1% (was 2%)." Dwarf "Earth Fury (2% increased critical strike damage and healing) removed." Tauren "Endurance no longer provides any modifiers beyond 5% increased Health (no hit chance or critical damage modifiers)." Orc "Savage removed (1% increased critical strike chance)." combat.spellCritMult and meleeCritMult are base values and are unaffected.
- Hit: Dwarf "Added: Artisan's Precision - Increases hit chance with spells and attacks by 1%." The hit tables are base values and are unaffected.
- Other: Human Spirit 10% (was 5%), Plainsrunning 2% a stack, Orc Command re-added (pet damage 5%), Blood Fury 2 min, Berserking 15 s, Touch of the Grave 15 s internal cooldown, Skyborne Wind-Blessed Haste 2% and Read Leyline and Skysight changes.

### Seen but not confirmed or not added
- ForeverChanges lists a newer build, 1.60.1.70707 (October 30, "current"), carrying the October 27 to 29 hotfixes. No second tracker shows it, so build stays at 70685. Build trackers also disagree on the October 26-27 build (talentsforever.com says 70630, ForeverChanges says 70634).
- Third-party trackers report Mage changes in 70685 and hotfixes on October 28 with no Blizzard post: Critical Mass 6% (was 10%), Incineration up to 10% crit, Precision hit for all schools, Arcane Focus removed, Ice Lance 8 s cooldown, Frost Blast removed; Aspect of the Hawk and Trueshot Aura about halved; one diminishing returns group for several roots; Revenge scales with 22.5% of attack power per rank. No key and not confirmed. Not added.
- Blizzard: "The WoW Forever Beta is now closed" (https://us.forums.blizzard.com/en/wow/t/2390465, October 23). Name-check and Oceanic realm posts since then have no combat data.
- talentsforever.com and wowforevertalents.com still show nothing past 70532 or 70630. theforeverera.com still shows 70532 as current. Pallando-wow/wow-development-data and ElliotWood/Forever could not be read from this session.

## Version 11, 2026-10-23

Scheduled review. One new client build (1.60.1.70532, October 22) with no listed gameplay changes. No new Blizzard notes or Known Issues post since the October 15 notes covered in version 9.

### Changed
- Build: 1.60.1.70450 -> 1.60.1.70532. Pallando-wow/wow-development-data commit ef1aaad ("Update WoW client versions", 2026-10-23) moves WoW Forever "70450 -> 70532", version 1.60.1, observedAt 2026-10-22T19:16:25Z. https://github.com/Pallando-wow/wow-development-data/commit/ef1aaad. foreverchanges.pro/patch-notes: "The beta moved to the build the live stress test used on October 21", "talents, spells and items did not change" against the October 16 build.

### Bugs
- None changed. Known Issues thread (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-8/2352687): last post is still Kaivax's October 8 post 7, first post last edited 2026-10-08. Development Notes (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-8/2360696): last post is still the October 15 build notes (post 6, created 2026-10-16), already handled in version 9.
- revelation-autoattack-crit: thread still has only the September 28 report and no Blizzard reply, so it stays reported.

### Added sources
- gh-build-70532: https://github.com/Pallando-wow/wow-development-data/commit/ef1aaad

### Conflicts with tested values
- None.

### Seen but not confirmed or not added
- foreverchanges.pro lists hotfixes Blizzard's notes don't mention: October 18, Holy Fire rank 1 "deals a little less damage"; October 20, Mage "loses Piercing Ice, Elemental Precision gives 2% hit a rank", Ice Barrier, Frost Ward and Frost Warding changed; October 21, Hunter's Mark rank 4 "gives twice the ranged attack power", Lava Burst rank 3 changed; October 22, 127 beta-only items (Molten Core loot copies, Tier 1 sets, elixirs incl. one that triples experience); October 23, Paladins learn Righteous Fury at 10 instead of 16. Third-party, no Blizzard post, and no key for talent or rank values. Not added.
- A patch-notes tracker (patchbot.io, search snippet) lists an October 22 Blizzard note that the Forever Beta "will return shortly" after a snag bringing it back online. No combat data.

## Version 10, 2026-10-20

Scheduled review. One new client build (1.60.1.70450, October 16) with no gameplay changes. No new Blizzard notes or Known Issues post since the October 15 notes covered in version 9.

### Changed
- Build: 1.60.1.70425 -> 1.60.1.70450. Pallando-wow/wow-development-data commit d2f1566 ("Update WoW client versions", 2026-10-17) moves WoW Forever "70425 -> 70450", observedAt 2026-10-16T22:31:27Z; catalog.json still shows 70450 on 2026-10-20 (commit 926f2d7 changed only Mists Classic). https://github.com/Pallando-wow/wow-development-data/commit/d2f1566. Build trackers (search snippets, pages not readable here) list "Build 1.60.1.70450 16 October 2026 No gameplay changes", with talents, abilities, items and quests the same as 70425.

### Bugs
- None changed. Known Issues thread (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-8/2352687): newest Blizzard post is still Kaivax's October 8 post 7 (textures, Ferocity pet crit display, profession icons). Development Notes (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-8/2360696): newest post is still the October 15 build notes (posted October 16), already handled in version 9.
- revelation-autoattack-crit: thread still has only the September 28 report and no Blizzard reply, so it stays reported.

### Added sources
- gh-build-70450: https://github.com/Pallando-wow/wow-development-data/commit/d2f1566

### Conflicts with tested values
- None.

### Seen but not confirmed or not added
- Fan news pages (search snippets) report an October 16 hotfix for druids unable to loot the Cat Form quest relics, and list Champion of the Light Intellect-to-spell-damage at 20/40/60% under 70450, which reverses the October 15 note (10/20/30%). No Blizzard post found for the second, and no key exists. Not added.
- A WoW Forever Stress Test ran October 19 and the beta ends October 21-22 (Warcraft Tavern, MassivelyOP). No combat data.
- Could not read talentsforever.com, wowforevertalents.com, theforeverera.com, zockify.com, bluetracker.gg or ElliotWood/Forever (DNS failures or 404 from this session). The build number comes from Pallando-wow's data repo; Blizzard posts were read directly from the forums.

## Version 9, 2026-10-16

Scheduled review. Blizzard's October 15 development notes (new build 1.60.1.70425) partly fix one listed bug (Faerie Fire threat) and redesign Eureka. No listed bug is fully fixed.

### Bugs
- debuffs-no-threat: stays open. checked 2026-10-13 -> 2026-10-16, desc adds the partial fix. Blizzard, October 15 notes, Druid: "Faerie Fire: Now generates threat while in Bear Form or Dire Bear Form (instead of just initiating combat at 0 threat)." Caster-form Faerie Fire is not named, and the Known Issues line ("Multiple debuffs like Faerie Fire and Demoralizing Shout don't cause threat.") is still up. Source key bz-devnotes-oct15. Why 70425: the notes were posted 2026-10-16 00:15 UTC ("Today, we're updating the WoW Forever Beta with a new build"), no build number given. ElliotWood/Forever's bot recorded 70374 on October 14 with "no changes in the sim's tables" (https://github.com/ElliotWood/Forever/pull/778) and 70425 on October 16 with "2780 changed rows in the sim's tables" (https://github.com/ElliotWood/Forever/pull/814). Same reasoning as versions 4 and 8.
- eureka-partial: stays open, checked 2026-10-02 -> 2026-10-16. October 15 notes, Gnome: "Eureka!: Now an 8 second buff with no charges. Same effect on damage and ability costs. Now also benefits Power Word: Shield." This doesn't say the missing spells are fixed, and the Known Issues line ("This is fixed in a later build.") is unchanged.
- Unchanged and still listed on the Known Issues post (first post last edited 2026-10-08, https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-8/2352687): caster-glancing, melee-glancing-higher, sheet-glancing ("work in progress"), bear-armor-mult, next-attack-queue, arcane-missiles-pushback, parry-block-behind. The October 15 notes don't mention any of them.
- revelation-autoattack-crit: stays reported. The bug thread still has only the September 28 report and no Blizzard reply.

### Changed
- Build: 1.60.1.70338 -> 1.60.1.70425. ElliotWood/Forever bot PRs "Forever client build 1.60.1.70374" (2026-10-14, #778) and "Forever client build 1.60.1.70425" (2026-10-16, #814).

### Added sources
- bz-devnotes-oct15: https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-15/2360696/6
- gh-build-70425: https://github.com/ElliotWood/Forever/pull/814

### Conflicts with tested values
- None.

### No key in Rules.lua (not added), from the October 15 notes
- Wands: "Wands now require you to stand still for 0.5 seconds before shooting, matching early versions of World of Warcraft."
- GCD: "Scrolls now incur a global cooldown when used." combat.gcd (1.5) is unaffected.
- Spell power coefficients: Judgement of Righteousness and Judgement of Fury corrected for instant casts; "Fixed an issue causing Seal of Righteousness to gain almost twice as much benefit from Spell Damage than intended"; Consecration per tick 0.095 -> 0.042; Fire Nova 0.214 -> 0.143. rankCoefficientPlateauLevel is unaffected.
- Pushback: "Slam is no longer subject to spell pushback." Not a bug, no lane change.
- Crit talents: Critical Mass up to 5 points (10%); Winter's Chill redesigned, no longer adds crit chance; Weaponmaster Endurance, Mace, Sword and Axe Specialization changed to crit damage or crit chance; Moonkin Aura spell crit only and Leader of the Pack melee and ranged crit only, both raid wide; Shadow Word: Death now gets Shadowform's crit damage; pets no longer only inherit the player's melee crit chance.
- Threat: Righteous Fury Holy threat 60% -> 90%; Frost Channeling now reduces threat; Silence Resolve applies to all spells; Sanctified Judgement mana restore no longer makes threat.
- Other fixes: Missile Barrage could reduce the cost of a second Arcane Missiles (not the pushback bug); multiple Faerie Fire debuffs on one target; Omen of Clarity from Faerie Fire in feral forms; Insect Swarm hit reduction stacking; Holy Fire rank 5 periodic above rank 6; Overpower against much lower level enemies.

### Seen but not confirmed or not added
- New known issues in the Development Notes first post are UI tracking items (Healthstone, Arcane Blast, pet and item enhancement cooldowns, bane and curse tracking). No combat math, not added.
- Could not read wowforevertalents.com (DNS failure here). No web search result names build 70425; the build number comes from ElliotWood/Forever's git history. Blizzard posts were read directly from the forums.

## Version 8, 2026-10-13

Scheduled review. Blizzard's October 8 beta build fixes two listed bugs (PvP crit, Retribution Aura) and part of a third (debuff threat). Two more client builds followed on October 10.

### Bugs
- pvp-crit-half: fixedIn nil -> "1.60.1.70291", src wh-pvpcrit-bug -> bz-devnotes-oct8. Blizzard, October 8 notes, Player versus Player: "Critical strikes in PvP no longer have reduced efficacy." https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-8/2360696/5
- ret-aura-target-sp: fixedIn nil -> "1.60.1.70291", src bz-known-issues -> bz-devnotes-oct8. Blizzard: "Fixed an issue with Retribution Aura that caused it to use the target being struck's spell power instead of the casting Paladin's spell power." Same post.
- Why 70291: Blizzard gives no build number, only "a new build". The notes were posted 2026-10-08 21:32 UTC. ElliotWood/Forever's build bot recorded 70245 on October 7 (before the notes) and 70291 at 2026-10-09 01:10 UTC, the first build after them (https://github.com/ElliotWood/Forever/pull/757). wowforevertalents.com (search snippet, page blocked here) also dates 70291 to October 8. Same reasoning as version 4.
- debuffs-no-threat: stays open. spells { "Faerie Fire", "Demoralizing Shout" } -> { "Faerie Fire" }, desc notes the partial fix. Blizzard, October 8 notes: Warrior "Demoralizing Shout: Fixed an issue where it generated no threat. Now puts some threat on all affected targets." and the same for Druid Demoralizing Roar. Faerie Fire is not named, and the Known Issues line ("Multiple debuffs like Faerie Fire and Demoralizing Shout don't cause threat.", post 6) is still up.
- Unchanged and still listed on the Known Issues post (first post edited 2026-10-08, https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-8/2352687): caster-glancing, melee-glancing-higher, sheet-glancing ("work in progress"), bear-armor-mult, next-attack-queue, arcane-missiles-pushback, parry-block-behind, eureka-partial ("This is fixed in a later build", not in the October 8 notes).
- revelation-autoattack-crit: stays reported. The October 8 notes only say "The Revelation Enchant's buff will no longer be removed when the caster Shapeshifts into Ghost Wolf or Druid Forms", which is a different issue. The bug thread still has only the September 28 report.

### Changed
- Build: 1.60.1.70235 -> 1.60.1.70338. ElliotWood/Forever bot PRs: "Forever client build 1.60.1.70291" (2026-10-09, #757), "1.60.1.70334" (2026-10-10, #760), "1.60.1.70338" (2026-10-10, #761, https://github.com/ElliotWood/Forever/pull/761), and daily "[DB] Update to 1.60.1.70338 with hotfixes" through 2026-10-13 (#771). wowforevertalents.com (search snippet) says 70338 was published October 10 with talents and spells the same as 70291.
- combat.warriorCritRageBonus: value unchanged (1.0). Note updated: Druids now get the same 100%. Blizzard, October 8, Druid: "Additional Rage generated from landing Critical Strikes increased to 100% increased Rage (Was 75%)."
- sources["bz-known-issues"]: URL moved to the October 8 slug of the same topic (2352687).

### Added sources
- bz-devnotes-oct8: https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-8/2360696/5
- gh-build-70291: https://github.com/ElliotWood/Forever/pull/757
- gh-build-70338: https://github.com/ElliotWood/Forever/pull/761

### Conflicts with tested values
- None.

### No key in Rules.lua (not added), from the October 8 notes
- GCD: "Players will once again be able to swap multiple weapons within the same GCD." combat.gcd (1.5) is unaffected.
- Rage from damage taken: now based on an expected creature's health rather than the player's, counts crits and crushing blows, ignores absorbs, and is balanced around 20-40% armor by level (was 50%). combat.warriorRageScalesWithDamage is about a different design point and stays as is.
- Rank base points changed so each new rank is an upgrade: Wrath and Frostbolt, Fireball, Lightning Bolt (ranks 1-5), Arcane Missiles (1-3), Smite (1-4), Shadow Bolt (1-4), Lesser Heal 1-3 and Heal 1-2. rankCoefficientPlateauLevel is unaffected.
- Thorns and Retribution Aura: base damage back to Vanilla, spell power ratio 13.3% -> 6%.
- Impact no longer procs off Flamestrike's periodic damage; Bear and Dire Bear Form threat bonus 30% -> 50%; Penance damage and healing reduced (was treated as a 3 s channel), rank 1 mana +50%; Deep Wounds no longer scales with off-hand attack power; Disengage threat reduction doubled; Improved Wing Clip and Improved Concussive Shot proc chances fixed; Expose Prey 5 -> 10 s; Elemental Focus no longer consumed by Fire Nova; Natural Instinct (was Predatory Instincts) adds 12/25% of Intellect as spell healing; Armor Kits no longer give double ranged attack power.
- New known issue: Ferocity pet crit not shown on the character sheet ("a visual bug only"). Display only, not added.

### Seen but not confirmed or not added
- Players report server hotfixes and restarts on October 9-10 with no Blizzard notes found. No blue post on combat math after October 8 (forum search for Kaivax posts since October 7: the October 8 notes, Known Issues, maintenance and a podcast post only).
- Player threads on Ice Lance crit damage against frozen targets (https://us.forums.blizzard.com/en/wow/t/2378355, https://us.forums.blizzard.com/en/wow/t/2378765): balance feedback, no bug confirmed, nothing added.
- Could not read wowforevertalents.com, talentsforever.com, foreverchanges.pro or warcraft.wiki.gg (blocked by this session's network policy). Build numbers come from ElliotWood/Forever's git history and search snippets; Blizzard posts were read directly from the forums.

## Version 7, 2026-10-06

Scheduled review, with the Blizzard forums re-read on 2026-10-07. One new client build with no data changes. No new Blizzard notes or Known Issues edition.

### Changed
- Build: 1.60.1.70205 -> 1.60.1.70235. ElliotWood/Forever's bot PR "Forever client build 1.60.1.70235" (merged 2026-10-06) moves the client "from build 1.60.1.70205 to 1.60.1.70235" with "no changes in the sim's tables": https://github.com/ElliotWood/Forever/pull/696 (data regenerated with hotfixes as of 2026-10-06 in https://github.com/ElliotWood/Forever/pull/706). wowforevertalents.com (search snippet, page not readable from here) says 70235 was detected on the CDN on October 6 and "every table is byte for byte the same as build 1.60.1.70170's". ForeverChanges (search snippet) dates it October 5: realms restarted "to apply some fixes", client "only updates crash reporting and the game loader, with talents, spells and items not changing".
- New source key: gh-build-70235.

### Bugs
- None changed. No source says any listed bug was fixed or opened since 2026-10-04.
- Known Issues post (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-1/2352687), read 2026-10-07: newest post is still Kaivax's October 1 post 6. Glancing is still "work in progress"; the Bear Form armor, on-next-attack spell queue and Arcane Missiles lines are unchanged; Eureka is still "fixed in a later build" with no build named.
- Development Notes (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-1/2360696): posts dated September 24 and October 1 only, nothing newer.
- pvp-crit-half: bug thread (https://us.forums.blizzard.com/en/wow/t/bugcrit-damage-is-reduced-by-half-against-players/2362977) has no post after September 29 and no fix.
- revelation-autoattack-crit: thread still has only the September 28 report, no Blizzard reply, so it stays reported.

### Added sources
- gh-build-70235: https://github.com/ElliotWood/Forever/pull/696

### Conflicts with tested values
- None.

### Seen but not confirmed or not added
- Blizzard hotfix posts on October 3-4 (a dialog bug for Australian testers, a Gnomeregan fix) have no combat data.
- Kaivax, "Brief Beta Realm Maintenance - October 6" (https://us.forums.blizzard.com/en/wow/t/brief-beta-realm-maintenance-october-6/2374348): realm restarts "to pick up some priority fixes" (missing quest chest items, disconnects on elevators and transports, a guild join or leave error). No build number and no combat changes.
- ForeverChanges' "October 5" patch notes page title repeats the October 1 class changes (Bloodthirst 45% AP, Combustion 3 charges, bears 75% crit Rage); nothing new.
- ElliotWood/Forever sim PRs on October 5-6 (Searing Totem attack interval 2.43 s, Flametongue Totem stacking) are sim research, not Blizzard sources, and have no key here.
- Could not read wowforevertalents.com, talentsforever.com, foreverchanges.pro, theforeverera.com, Warcraft Tavern, arctium.io or bluetracker.gg (blocked by this session's network policy); Icy Veins returned 403 and Wowhead's news and blue tracker pages loaded without content. Those findings come from web search snippets and GitHub. The Blizzard forums were blocked on the first pass and read directly on 2026-10-07.

## Version 6, 2026-10-04

Follow-up to version 5 after Kat pointed to the first post of Blizzard's Development Notes thread (Kaivax, written September 24, last edited October 1). Earlier reviews only read the October 1 post (post 4) and missed the fixes in post 1. Archived September 24 copy: https://arctium.io/blue-posts/939

### Bugs
- vengeance-periodic: fixedIn nil -> "1.60.1.70009", src bz-known-issues -> bz-devnotes-sep24. Blizzard: "Vengeance now activates off of non-periodic critical strikes. Vengeance's maximum stacks lowered to 3 (was 5)."
- starshards-twilight: fixedIn nil -> "1.60.1.70009", src bz-known-issues -> bz-devnotes-sep24. Blizzard: "Starshards now correctly gains resistance to spell pushback from the Twilight Focus talent."
- holy-strike-ranks: fixedIn nil -> "1.60.1.70009", src bz-known-issues -> bz-devnotes-sep24. Blizzard: "Holy Strike's % of weapon damage per rank changed to 25%/29%/32%/36%/39%/43%/46%/50%" (was 25/25/30/30/35/35/40/40%).
- Why 70009: the Known Issues post lists these three under its September 18 entries as "fixed in the next Beta build". The September 24 notes then list the fixes, and build trackers date 70009 to September 24 with talent and spell changes (https://talentsforever.com/builds). Blizzard never took the lines off the Known Issues post, so versions 1-5 wrongly kept the bugs open.
- Source: https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-1/2360696/1 (new key bz-devnotes-sep24)
- Effect: BugsFor("crit") no longer returns vengeance-periodic, and BugsFor("rank") is now empty.

### Changed
- ForeverRules.toc: Version 5 -> 6.

### Conflicts with tested values
- None.

### Talent and class math in the September 24 notes, no key in Rules.lua (not added)
- Can now crit: Rejuvenation, Tranquility, Wild Growth, Renew, Riptide, Lacerating Strikes, Contingency Plan.
- Paladin: Holy Strike cooldown 12 -> 10s; Improved Holy Strike removed (now baseline); Holy Power gives Holy Strike 15% crit chance; Two-Handed Weapon Specialization 3/6/9% -> 2/4/6%; Sacred Arbiter Holy Strike damage 10% -> 20%; Righteous Fury holy threat 90% -> 60%; Twist of Light -20% Seal mana cost.
- Warrior: Bloodthrill chance 2/4/6/8/10% -> 4/8/12/16/20%, main hand only; Slam cooldown 15 -> 18s; Improved Slam -1.5/3s Slam cooldown; Bastion and Focused Rage swap rows; Sunder Armor threat raised.
- Mage: Ignite no longer double dips on % damage increases; Wake of Fire 20 -> 30s; Hot Streak 15 -> 20s.
- Druid: Wrath base damage about +50%; Thorns scales with spell power.
- Shaman: Rage of the Far Seer no longer increases spell casting speed (haste); Lightning Bolt ranks 3-4 damage raised; Lava Burst ranks 1-2 about 10% above comparable Lightning Bolt; Elemental Fury and Elemental Alacrity swap rows; totem stacking limits.
- Hunter: Lone Wolf no longer gives -4% damage with a pet out; Furious Howl AP -40%.
- Wizard Oil back to Classic spell power (8/16/24). Wand spell-damage removal also listed here; combat.wandUsesSpellPower already says false.

## Version 5, 2026-10-04

Scheduled review of everything published since 2026-10-03. Quiet day: one new client build with no combat data changes, no new Blizzard notes or Known Issues edition.

### Changed
- Build: 1.60.1.70170 -> 1.60.1.70205. Three sources list 70205 as the newest beta build: https://wowforevertalents.com/beta/ ("read 3 October", all 90 data tables byte for byte the same as 70170), https://talentsforever.com/builds (dates it October 2, "519 client files changed", no talent or spell data changes) and https://github.com/ElliotWood/Forever/pull/664 (data update to 70205 with hotfixes as of 2026-10-04). ForeverChanges calls it a minor October 3 update (talent tooltip display, whispers to accented names): https://foreverchanges.pro/patch-notes. The trackers disagree on the day (October 2 or 3), not the number.
- New source keys: wft-beta, bz-revelation-bug.
- ForeverRules.toc: Version 4 -> 5, X-Updated 2026-10-03 -> 2026-10-04.

### Bugs
- New revelation-autoattack-crit (crit), status reported: when Enchant Weapon - Revelation procs, all auto attacks (melee, ranged, wand) crit until the player casts a spell, instead of one spell or ability critting. Player bug report from 2026-09-28 that earlier reviews missed; no Blizzard reply and not on the Known Issues list. Source: https://us.forums.blizzard.com/en/wow/t/forever-revelation-enchant-infinite-crits/2364904
- vengeance-periodic, starshards-twilight, holy-strike-ranks: unchanged (fixAnnounced, fixedIn nil). The Known Issues post is still the October 1 edition with "This is fixed in the next Beta build", and 70205 has no spell data changes, so no build is confirmed to carry the fix. https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-1/2352687
- pvp-crit-half: unchanged. No new Blizzard reply in the bug thread (https://us.forums.blizzard.com/en/wow/t/bugcrit-damage-is-reduced-by-half-against-players/2362977).
- All other bugs unchanged.

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Seen but not confirmed or not added
- Bear and Dire Bear Form crit Rage: ForeverChanges' summary of the October 1 build says "100% more Rage from a warrior's critical strikes (75% for bears)". Fan site, not Blizzard, and no bear key exists, so nothing added. Still worth an in-game check.
- Build 70205 removed 11 items (3 fruit pulp trade goods, 5 fruits, 3 rings), no stat data given: https://ahledger.com/wow-forever/changes/WOW-70205patch1.60.1_ForeverBeta
- The Development Notes post is still the October 1 update; no blue posts on October 2-4 about combat math (only translated Hunter/Druid deep dives).
- No new source on spell or melee crit multipliers, hit tables, the 1% spell hit floor, haste, rating conversions, spell coefficients, wand crit, talent point totals or hidden item stats.
- Could not read wago.tools/builds (robots.txt blocks automated fetching) or the Wowhead and Icy Veins Forever news indexes (load dynamically). Icy Veins' changelog for October 2-3 shows only guide updates.

## Version 4, 2026-10-03

Scheduled review of everything published since 2026-10-02. Main input: Blizzard's "Warrior Updates in Today's Beta Build" post (Kaivax, October 2) and the build trackers.

### Changed
- Build: 1.60.1.70124 -> 1.60.1.70170. Two trackers now list 70170 (October 1) as the level 30 build and date 70124 to September 29 with "No data changes", so the 70124 used in version 3 was the build before the level 30 update, not the level 30 build itself. Sources: https://talentsforever.com/builds, https://wowforevertalents.com/beta/, https://foreverchanges.pro/level-30
- combat.warriorCritRageBonus: 0.75 -> 1.0 (confirmed, unchanged status). Blizzard: "Additional Rage generated from landing Critical Strikes increased to 100% increased Rage (was 75%)." Source: https://us.forums.blizzard.com/en/wow/t/warrior-updates-in-todays-beta-build/2369360 (also added to the Development Notes: https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-1/2360696). Note: the October 1 notes gave Bear and Dire Bear Form the same 75%; the October 2 post lists the raise under Warrior only, so the bear value is unclear (see below).
- New source keys: bz-warrior-oct2, tf-builds.
- ForeverRules.toc: Version 3 -> 4, X-Updated 2026-10-02 -> 2026-10-03.

### Bugs
- warrior-dw-spec-both-hands: fixedIn nil -> "1.60.1.70170", src bz-known-issues -> bz-warrior-oct2. Blizzard: "Fixed a bug that was causing Dual Wield Specialization to grant its increase to Hit Chance to both weapons", and says the changes "made it into today's new Beta build". Blizzard gives no build number; 70170 is the build both trackers list as current, so that's the reading used. Source: https://us.forums.blizzard.com/en/wow/t/warrior-updates-in-todays-beta-build/2369360
- vengeance-periodic, starshards-twilight, holy-strike-ranks: unchanged (fixAnnounced, fixedIn nil). The Known Issues post is still the October 1 edition and still says "This is fixed in the next Beta build"; tracker diffs for 70170 show no change to these spells.
- pvp-crit-half: unchanged. No new Blizzard statement found.
- All other bugs unchanged. No new Known Issues edition after October 1 (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-1/2352687).

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Seen but not confirmed or not added
- Bear and Dire Bear Form crit Rage: 75% per the October 1 notes; the October 2 raise to 100% names only Warriors. warriorCritRageBonus is a Warrior key, so no bear key added. Worth an in-game check.
- Dual Wield Specialization reworked: Blizzard's notes now say it "no longer grants hit to your off-hand attacks" and lost its off-hand Rage bonus. Off-hand hit moves to the new Fury talent Furious Precision (+4/7/10% off-hand hit). No talent key in Rules.lua, not added.
- Other Warrior math with no key: Bloodthirst AP ratio 35% -> 45%; Booming Voice 10-50% shout area, 5-25% shout Rage cost reduction; Unbridled Wrath no longer doubles Rage for two-handers; Raging Blows -3 Rage on Cleave and Whirlwind; Gore Drinker 0.5/1% max health per melee hit; Lingering Rage +2-10s Rage decay delay; Berserker Rage at 30 (was 32). Source: the Warrior post above.
- Icy Veins (October 2): Scarlet Monastery loot reworked with procs and new stats (attack power, spell power, a Necrotic Wand), no numbers or ratings given. https://www.icy-veins.com/wow-forever/news/wow-forever-is-turning-scarlet-monastery-junk-loot-into-real-gear/
- Blizzard posted a login outage on October 2 (Beta Service Issue), no build or fixes in it.
- No new source on spell or melee crit multipliers, hit tables, the 1% spell hit floor, haste, rating conversions, spell coefficients, wand crit, talent point totals or hidden item stats.
- Could not read wago.tools/builds (blocked to automated fetching) or Wowhead's Forever news index (page loaded without headlines), so the build number comes from the trackers above.

## Version 3, 2026-10-02

Scheduled review of everything published since 2026-10-01. Main input: the October 1 beta update (level cap 30) and the October 1 edition of the Known Issues post.

### Changed
- Build: 1.60.1.70058 -> 1.60.1.70124 (the level 30 build, live since the October 1 maintenance). Blizzard's notes give no build number; two trackers cite 70124: https://foreverchanges.pro/level-30 and https://wowforevertalents.com/beta/
- New combat.warriorCritRageBonus: 0.75 confirmed. Blizzard: "Players now generate 75% increased Rage when landing a critical strike with a basic attack" (Bear and Dire Bear Form get the same). Source: https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-development-notes-%E2%80%93-updated-october-1/2360696
- New combat.heroicStrikeQueueRaisesOffhandHit: false confirmed. Blizzard: queueing Heroic Strike no longer increases off-hand hit chance (the Classic trick that dropped the dual-wield miss penalty). Same source.
- sources["bz-known-issues"]: URL updated to the October 1 edition of the same post (topic 2352687): https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-october-1/2352687
- New source keys: bz-devnotes-oct1, fc-build-70124.
- Bug lane list in the comment extended with hit, spellpower, racial, avoidance, threat.
- ForeverRules.toc: Version 2 -> 3, X-Updated 2026-10-01 -> 2026-10-02.

### Bugs
- New warrior-dw-spec-both-hands (hit): Dual Wield Specialization grants 2/4/6/8/10% hit to both hands, should be off-hand only. Source: Known Issues, October 1.
- New ret-aura-target-sp (spellpower): Retribution Aura uses the target's spell power instead of the Paladin's. Source: Known Issues, October 1.
- New eureka-partial (racial): Eureka does not affect every damaging or healing spell for some classes. Blizzard says "fixed in a later build" (not the next one), so fixAnnounced is not set. Source: Known Issues, October 1.
- New parry-block-behind (avoidance): enemies can parry and block from behind at close range. Source: Known Issues, October 1.
- New debuffs-no-threat (threat): Faerie Fire, Demoralizing Shout and other debuffs cause no threat. Source: Known Issues, October 1.
- vengeance-periodic, starshards-twilight, holy-strike-ranks: unchanged (fixAnnounced, fixedIn nil). The October 1 Known Issues post still says "This is fixed in the next Beta build" for all three, even after build 70124 shipped, so no build is confirmed to carry the fix.
- pvp-crit-half: unchanged. No new Blizzard statement or build since Zirene's 2026-09-29 post; the October 1 notes don't mention it.
- Glancing, Arcane Missiles, on-next-attack, Bear Form armor bugs: still listed, unchanged.

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Seen but not confirmed or not added
- rankCoefficientPlateauLevel (20, reported): Blizzard now confirms the low-rank penalty exists ("spells cast using spell ranks vastly below your current level receive less benefit", also lower proc chances, e.g. rank 1 Frostbolt at 60 has 0% Frostbite chance) but gives no level, so the value stays reported.
- Spell crit changes with no matching key: Devouring Plague and Hellfire can now crit; Inner Focus no longer adds crit to periodic effects; Eureka no longer procs from periodics (channels don't count as periodic); Swipe now gains 3% of attack power. Source: October 1 dev notes.
- Talent tuning in the October 1 notes (Redoubt 4-20% block, Holy Shield 30% block, Champion of the Light 20/40/60% Int, Deflection 1-5% parry, Combustion 3 charges, Fury Dual Wield Specialization off-hand rage bonus removed) has no key in Rules.lua.
- Known issue "multiple pet display issues with Mana, Health scaling, Hit chance and Expertise" is display only; not added.
- wowforevertalents.com reports no client table changes between 70009 and 70124, which disagrees with Blizzard's October 1 notes; probably the site hadn't re-read the data. Blizzard's notes used as the source.
- No new source on haste, rating conversions, spell coefficients, wand crit, the 1% spell hit floor, talent point totals or hidden item stats.
- Could not read wago.tools/builds (blocked to automated fetching); Wowhead's Forever news index didn't load either, the patch-notes article (https://www.wowhead.com/forever/news/level-30-now-available-forever-beta-patch-notes-383217) did.

## Version 2, 2026-10-01

Scheduled review of everything published since 2026-09-29.

### Changed
- Build: 1.60.1.70009 -> 1.60.1.70058 (live on beta since 2026-09-29; Blizzard posted no patch notes for it). Sources: https://github.com/Pallando-wow/wow-development-data/pull/3 and the player thread https://us.forums.blizzard.com/en/wow/t/70058-patch-notes/2366103
- talents.firstPointLevel: 10 reported -> 10 confirmed. Blizzard: "Talents become available starting at level 10". Source: https://news.blizzard.com/en-us/article/24301514/world-of-warcraft-forever-class-deep-dives-priest-and-warrior
- talents.goldTalentsAt: {11, 16, 21, 31} reported -> confirmed. Blizzard: "one-point milestone talents at 11, 21, and 31 points, now joined by a new 16-point milestone". Sources: https://news.blizzard.com/en-us/article/24301514/world-of-warcraft-forever-class-deep-dives-priest-and-warrior and https://news.blizzard.com/en-us/article/24301515/world-of-warcraft-forever-class-deep-dives-hunter-and-druid
- New source keys: bz-dd-priest-warrior, bz-dd-hunter-druid, gh-build-70058.
- ForeverRules.toc: Version 1 -> 2, X-Updated 2026-09-29 -> 2026-10-01.

### Bugs
- No bug entries changed. Blizzard's Known Issues post is still the September 24 edition with no new items (https://us.forums.blizzard.com/en/wow/t/wow-forever-beta-known-issues-september-24/2352687).
- vengeance-periodic, starshards-twilight, holy-strike-ranks: still fixAnnounced, fixedIn left nil. All three were added on September 24 as "fixed in the next Beta build", but build 70058 shipped without notes, so nothing confirms the fix is in it.
- pvp-crit-half: unchanged. Zirene (Senior Game Designer) said on 2026-09-29 the PvP crit reduction "won't be staying", but gave no build, so fixAnnounced stays unset (https://www.icy-veins.com/wow-forever/news/players-found-a-hidden-pvp-rule-in-wow-forever-that-halves-crit-bonuses/).

### Conflicts with tested values
- None. No value in Rules.lua has status tested yet.

### Seen but not confirmed or not added
- Beta maintenance on October 1 (morning PDT) brings a new build with "changes and fixes" and the level cap raised to 30. Notes are not out yet, so the build number is unknown. Next review should check it for the three fixAnnounced bugs and the glancing work. https://us.forums.blizzard.com/en/wow/t/beta-update-maintenance-october-1/2367661
- Class deep dives, damage math with no matching key in Rules.lua (not added): Shadowform raises the crit damage bonus of Shadow spells by 100%; Holy Precision gives up to 18% Holy spell hit; Shadow Focus now adds Shadow spell hit instead of reducing resists; Inspiration triggers from all non-periodic crit heals; Warrior crits grant 75% more Rage and rage ignores armor; Rend, Thunder Clap, Rake and Swipe gain AP scaling; Wrath is cheaper with much lower damage; Scorpid Sting now reduces target hit by 2%; Careful Aim gives 20-100% of Intellect as AP; Lone Wolf +20% damage without a pet. Sources: the two Blizzard deep dive links above.
- talents.pointsAtCap60 (51) and pointsPerRow (5): no Blizzard statement found; still reported.
- No new source on haste, rating conversions, spell coefficients, wand crit, the 1% spell hit floor, or hidden item stats.
- Could not read wago.tools/builds (blocked to automated fetching), so the build number comes from the sources above.

## Version 1, 2026-09-29

First version. Built from research on 2026-09-29.

- Combat: spell and melee crit multipliers, merged hit and crit, ratings on gear, Forever spell and physical hit at same level and vs raid boss, wand spell power removed, caster weapon spell power, no haste on gear, rank coefficient plateau at 20, Warrior rage change.
- Talents: 51 points at 60, first point at 10, 5 points per row, gold talents at 11, 16, 21, 31.
- Items: about 40% of items shipped without stats.
- Bugs: PvP crit half bonus (confirmed bug), caster and melee glancing, sheet glancing, Arcane Missiles pushback, on-next-attack spell queue, Bear Form armor, Vengeance periodic crits, Starshards, Holy Strike ranks.
