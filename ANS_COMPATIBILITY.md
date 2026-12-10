# An's Expansion — VCMI 1.8 compatibility notes

The values below describe the QA09A/QA09B configuration checkpoint. Optional components apply only when their dependencies are active. Other mods may impose additional changes; no incompatible ToA + WoG/HPP/TGE profile is supported.

## Warfare

| Effect | Basic | Advanced | Expert |
| --- | ---: | ---: | ---: |
| Creature Health with First Aid Tent (base ANS) | +5% | +10% | +15% |
| First Aid healing power (base ANS) | 100 | 150 | 200 |
| Ballista attacks (base ANS) | 1 | 2 | 2 |
| Ballista double-damage chance (base ANS) | 50% | 75% | 100% |
| Ballista attacks (ToA compatibility) | 1 | 2 | 3 |
| Ballista damage cap (HPP Artillery compatibility) | 40% | 40% | 30% |
| Cannon damage cap (HPP Artillery compatibility) | 40% | 30% | 20% |
| First Aid Tent damage cap (HPP First Aid compatibility) | 40% | 30% | 20% |
| Ammo Cart cap with HPP First Aid at Expert | — | — | 20% |
| Extra arrow-tower attacks with WoG Gold Tower Arrow | 1 | 2 | 3 |
| Courtyard Potion Cart: potions at battle start | 3 | 4 | 5 |

Caps are percentages of maximum Health per damage event, not percentage damage reductions. HPP machine caps require the corresponding active patches. ToA Expert also removes the ballista/cannon distance penalty. WoG upgraded machines use their own effects plus the matching compatibility patches, when available. Without Warfare the Courtyard Potion Cart grants two potions. With Gold Tower Arrow the defender's towers have two attacks before Warfare bonuses; the attacking hero's artifact disables the defender's towers.

## Learning and economy

- Base ANS Learning: 25/50/75% XP. Obsolete Eagle Eye grants 100% post-victory spell learning up to levels 3/4/5. Wisdom restrictions still apply. The original three Eagle Eye artifacts improve post-victory chance, which is already 100% for Learning. HotA Eagle Eye compatibility changes their contribution to pre-battle learning (5/10/15 percentage points), including legacy Eagle Eye heroes with eligible bonuses.
- HotA Eagle Eye compatibility: 30/40/50% pre-battle chance; HotA Learning additionally grants one hero level when learned or improved, if enabled.
- HPP Estates also grants 1/2/3 effective marketplaces for the team. HPP Sorcery combines the ANS spell damage bonus and flat Spell Power with HPP's 10/20/30% in-battle Spell Power. The Sorcery compatibility balance remains a candidate pending final acceptance.
- HPP gold specialists are eligible for the weekly 4000-gold City Hall reward. Gold specialists retain their ANS income. ToA's different Nagash and Gelare specialties are retained; its gold specialists start at 500 gold at level 1 plus 50 per additional level.
- Scouting generates one mithril daily only when the mithril submod is active. The engine's resource definition determines its base value (4000 in the tested WoG configuration); ANS does not override it.

## Known limitations

- Authored maps can explicitly grant obsolete skills. ANS does not rewrite user maps.
- Fallen commanders can still provide some adventure-map effects in the tested engine.
- ToA, TGE and other extensions have independent warnings documented in the QA logs. They are not corrected by this mod.
- This is a configuration QA checkpoint; graphical layout and full strategic Adventure AI require separate tests.
