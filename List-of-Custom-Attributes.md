# Attributes

**Attributes** are modifiers that change player or entity properties.

---

## Vanilla Attributes

| Attribute                            | Display Text             | Additional Explanation |
| ------------------------------------ | ------------------------ | ----------- |
| `armor`                              | `%s Armor`               | |
| `armor_toughness`                    | `%s Armor Toughness`     | |
| `max_health`                          | `%s Max Health`          | |
| `increased_max_health`               | `%s%% %s Max Health`     | |
| `more_max_health`                     | `%s%% %s Max Health`     | |
| `attack_damage`                      | `%s Attack Damage`       | |
| `increased_attack_damage`            | `%s%% %s Attack Damage`  | |
| `more_attack_damage`                 | `%s%% %s Attack Damage`  | |
| `increased_attack_speed`             | `%s%% %s Attack Speed`   | |
| `more_attack_speed`                  | `%s%% %s Attack Speed`   | |
| `increased_movement_speed`            | `%s%% %s Movement Speed` | |
| `more_movement_speed`                 | `%s%% %s Movement Speed` | |
| `increased_jump_strength`             | `%s%% %s Jump Strength`  | |
| `luck`                               | `%s Luck`                | |
| `increased_scale`                    | `%s%% %s Size`           | |
| `more_scale`                         | `%s%% %s Size`           | |
| `increased_entity_interaction_range` | `%s%% %s Attack Range`   | |

---

## Defense

| Attribute                             | Display Text                                       | Additional Explanation |
| ------------------------------------- | -------------------------------------------------- | ----------- |
| `spell_resistance`                    | `%s%% Spell Resistance`                            | Reduces spell damage (max 50%) |
| `dodge`                               | `%s%% Dodge`                                       | Dodging damage ignores it entirely |
|                                       |                                                    | Each instance of dodge is rolled individually |
|                                       |                                                    | Some damage cannot be dodged (ie fire) |
| `dodge_per_max_heart_below_ten`       | `%s%% Dodge per Max Heart below Ten`               | |
| `dodge_if_not_dodged_in_last_seconds` | `%s%% Dodge if you haven't Dodged in the last %ss` | |
| `projectile_dodge`                    | `%s%% Projectile Dodge`                            | |
| `dodged_projectile_reflect`           | `Dodged Projectiles are Reflected`                 | |
| `more_damage_taken`                   | `%s%% %s Damage taken`                             | |
| `more_projectile_damage_taken`        | `%s%% %s Projectile Damage taken`                  | |
| `gain_enemy_armor_on_kill`            | `Gain %s%% of Enemy Armor for %ss on Kill`         | |
| `more_damage_taken_while_on_fire`     | `%s%% %s Damage taken while on Fire`               | |
| `flat_damage_taken`                   | `%s Damage taken`                                  | Applied after other damage calculations |

---

## Offense

| Attribute                        | Display Text                          | Additional Explanation |
| -------------------------------- | ------------------------------------- | ----------- |
| `spell_damage`                   | `%s Spell Damage`                     | Used by some attributes and enemies |
| `increased_damage`                | `%s%% %s Damage`                      | |
| `more_damage`                     | `%s%% %s Damage`                      | |
| `more_damage_per_missing_heart`  | `%s%% %s Damage per missing Heart`    | |
| `increased_spell_damage`          | `%s%% %s Spell Damage`                | |
| `more_spell_damage`               | `%s%% %s Spell Damage`               | |
| `increased_projectile_damage`      | `%s%% %s Projectile Damage`           | |
| `more_projectile_damage`           | `%s%% %s Projectile Damage`           | |
| `more_backstab_damage`             | `%s%% %s Backstab Damage`             | |
| `critical_damage_multiplier`       | `%s%% Critical Damage Multiplier`     | Base multiplier is 150% |
| `more_attack_damage_per_armor`     | `%s%% %s Attack Damage per Armor`     | |
| `melee_damage_can_not_be_dodged`   | `Your Melee Damage can not be Dodged` | |

---

## Bow

| Attribute                | Display Text                | Additional Explanation |
| ------------------------ | --------------------------- | ----------- |
| `bow_pull_ticks`         | `%s Bow Draw Ticks`         | Changes how fast a bow is fully charged |
| `additional_projectiles` | `%s additional Projectiles` | |
| `pierce_all`             | `Arrows Pierce all Targets` | Arrows also pierce shields |

---

## Poison

| Attribute                                 | Display Text                            | Additional Explanation |
| ----------------------------------------- | --------------------------------------- | ----------- |
| `increased_damage_while_poisoned`         | `%s%% %s Damage while Poisoned`         | |
| `increased_attack_damage_while_poisoned`  | `%s%% %s Attack Damage while Poisoned`  | |
| `increased_spell_damage_while_poisoned`   | `%s%% %s Spell Damage while Poisoned`   | |
| `more_damage_taken_while_poisoned`        | `%s%% %s Damage taken while Poisoned`   | |
| `dodge_while_poisoned`                    | `%s%% Dodge while Poisoned`             | |
| `increased_movement_speed_while_poisoned` | `%s%% %s Movement Speed while Poisoned` | |
| `magic_find_while_poisoned`               | `%s Magic Find while Poisoned`          | |
| `poison_damage_immunity`                  | `Immune to Poison Damage`               | Can still be poisoned |

---

## Wither

| Attribute                                | Display Text                           | Additional Explanation |
| ---------------------------------------- | -------------------------------------- | ----------- |
| `increased_damage_while_withered`        | `%s%% %s Damage while Withered`        | |
| `increased_attack_damage_while_withered` | `%s%% %s Attack Damage while Withered` | |
| `armor_while_withered`                   | `%s Armor while Withered`              | |
| `wither_damage_immunity`                 | `Immune to Wither Damage`              | Can still be withered |

---

## Companion

| Attribute                    | Display Text                 | Additional Explanation |
| ---------------------------- | ---------------------------- | ----------- |
| `wolf_companion`             | `%s Wolf Companion`          | 4.0 base damage |
|                              | `Slowing`                    | Applies Slowness I to nearby enemies |
|                              | `Guarding`                   | Grants Resilience III to nearby allies  |
|                              | `Intimidating`               | Applies Weakness II to nearby enemies  |
|                              | `Inciting`                   | Grants Strength I to nearby allies  |
|                              | `Hasting`                    | Grants Speed I to nearby allies  |
|                              | `Rejuvenating`               | Grants Regeneration I to nearby allies  |
|                              | `Scorching`                  | Grants Fire Resistance I to nearby allies  |
|                              |                              | Ignites nearby enemies every 40 ticks  |
| `spiderling_companions`      | `%s Spiderling Companions`   | 3.0 base damage |
| `companion_attack_damage`    | `%s Companion Attack Damage` | |
| `increased_companion_damage` | `%s%% %s Companion Damage`   | |
| `more_companion_damage`      | `%s%% %s Companion Damage`   | |

---

## Miscellaneous

| Attribute                                          | Display Text                                                                        | Additional Explanation |
| -------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------- |
| `increased_damage_against_full_health`             | `%s%% %s Damage against Full Health Enemies`                                        | |
| `increased_damage_while_low_health`                | `%s%% %s Damage while Low Health`                                                   | < 50% health |
| `more_damage_taken_while_high_health`              | `%s%% %s Damage taken while High Health`                                            | > 50% health |
| `more_damage_dual_wield`                           | `%s%% %s Damage while Dual Wielding`                                                | Dual wield requires two of the same item |
| `more_attack_speed_dual_wield`                     | `%s%% %s Attack Speed while Dual Wielding`                                          | Dual wield requires two of the same item |
| `magic_find`                                       | `%s Magic Find`                                                                     | Increases equipment drop probabilities in dungeons |
|                                                    |                                                                                     | 1 Magic Find equals 1% increased drop probability |
| `magic_find_per_max_heart`                         | `%s Magic Find per Max Heart`                                                       | |
| `increased_movement_speed_after_dodging`           | `%s%% %s Movement Speed for %ss after Dodging`                                      | |
| `more_attack_knockback`                            | `%s%% %s Attack Knockback`                                                          | |
| `shoot_wither_skull_when_hit_by_projectile`        | `%s%% chance to shoot a Wither Skull when Hit by a Projectile`                      | Targets attacker if present |
| `explode_when_taking_damage`                       | `Explode when Taking Damage, dealing %s%% Spell Damage`                             | Requires non zero damage |
| `burning_enemies_explode_when_killed`              | `Burning Enemies you kill Explode, dealing %s%% Spell Damage`                       | |
| `increased_health_recovery`                        | `%s%% %s Health Recovery`                                                           | Applies on most sources of gaining health |
| `more_health_recovery`                             | `%s%% %s Health Recovery`                                                           | |
| `fury_on_kill`                                     | `Gain a Stack of Fury on Kill`                                                      | Max 10 Stacks |
|                                                    |                                                                                     | 2% more Attack Damage per stack |
|                                                    |                                                                                     | 2% more Attack Speed per stack |
|                                                    |                                                                                     | 1.5% more Movement Speed per stack |
| `resilience_on_damage_taken`                       | `Gain a Stack of Resilience when taking Damage`                                     | Max 10 Stacks |
|                                                    |                                                                                     | 2% less Damage Taken per stack |
|                                                    |                                                                                     | Every 20 ticks regenerate 0.1 health per stack |
|                                                    |                                                                                     | 1.5% more Size per stack |
| `resilience_on_damage_taken_chance`                | `%s%% chance to gain a Stack of Resilience when taking Damage`                      | |
| `ghostly_appearance`                               | `Ghostly Appearance`                                                                | Cosmetic |
| `entity_phasing`                                   | `Entity Phasing`                                                                    | No collisions with entities |
| `block_phasing`                                    | `Block Phasing`                                                                     | No collisions with most blocks |
|                                                    |                                                                                     | Ground has collisions unless sneaking and facing down |
| `link_nearby_enemies`                              | `Link to Enemies within %s Blocks`                                                  | |
| `damage_linked_enemies`                            | `Deal %s%% Spell Damage to Linked Enemies every second`                             | |
| `heal_on_linked_enemy_killed`                      | `Heal %s Health when a Linked Enemy dies`                                           | |
| `change_gained_status_effect`                      | `Gain %s instead of %s`                                                             | |
| `more_damage_taken_per_max_health_above_twenty`    | `%s%% %s Damage Taken per Max Health above Twenty`                                  | |
| `more_damage_taken_per_nearby_enemy`               | `%s%% %s Damage Taken per Enemy within %s Blocks`                                   | |
| `more_horn_effect_duration`                        | `%s%% %s Horn Effect Duration`                                                      | |
| `more_horn_cooldown`                               | `%s%% %s Horn Cooldown`                                                             | |
| `stronger_horns`                                   | `Horn Effects are stronger`                                                         | Improves horn effects |
|                                                    | `Frigid Cry`                                                                        | Slowness II -> III |
|                                                    | `Molten Roar`                                                                       | Molten Roar I -> II |
|                                                    |                                                                                     | (5% -> 10% more Attack Speed) |
|                                                    |                                                                                     | (10% -> 15% more Damage) |
|                                                    | `Verdant Echo`                                                                      | Verdant Echo I -> II |
|                                                    |                                                                                     | (10% -> 15% less Damage Taken) |
|                                                    |                                                                                     | (1.0 -> 1.5 health regenerated every 20 ticks) |
|                                                    | `Howl of the Wolf`                                                                  | 2 -> 3 Wolfs |
| `resistance_when_low_health`                       | `Gain Resistance for %ss when Low Health`                                           | |
| `regeneration_when_hit_by_enemy`                   | `Gain Regeneration %s for %ss when Hit by an Enemy`                                 | |
| `increased_movement_speed_modifiers_affect_damage` | `Increases to Movement Speed also affect Damage at %s%% Effectiveness`              | |
| `more_movement_speed_modifiers_affect_damage`      | `More Multipliers to Movement Speed also affect Damage at %s%% Effectiveness`       | |
| `shield_disabled_on_blocking_hit`                  | `Blocking a Hit disables your Shield for %ss`                                       | |
| `increased_damage_while_shield_disabled`           | `%s%% %s Damage while your Shield is disabled`                                      | |
| `increased_movement_speed_on_kill`                 | `%s%% %s Movement Speed for %ss on Kill`                                            | |
| `stealth`                                          | `Stealth`                                                                           | Mobs need to face the entity to target it |
| `more_damage_against_isolated`                     | `%s%% %s Damage against Isolated Targets`                                           | Isolated requires no other entity within 5 blocks |
|                                                    |                                                                                     | (the attacker is excluded from this) |
|                                                    |                                                                                     | Adds an indicator to isolated entities |
| `stacking_more_attack_speed_on_melee_hit`          | `Gain Stacking %s%% %s Attack Speed on Melee Hit for %ss`                           | Multiple instances can be active at once |
|                                                    |                                                                                     | Existing instances are not refreshed |
| `burn_enemy_on_walk`                               | `Every %s Blocks walked burn a random Enemy within %s Blocks for %s%% Spell Damage` | Sets on fire for 80 ticks |
| `slowness_on_hit`                                  | `Apply Slowness %s for %ss on Hit`                                                  | |
| `strength_on_kill`                                 | `Gain Strength %s for %ss on Kill`                                                  | |
| `speed_on_kill`                                    | `Gain Speed %s for %ss on Kill`                                                     | |
| `haste_on_kill`                                    | `Gain Haste %s for %ss on Kill`                                                     | |
| `heal_on_kill`                                     | `Heal %s Health on Kill`                                                            | |
| `heal_on_melee_hit`                                | `Heal %s Health on Melee Hit`                                                       | |
| `heal_nearby_allies_on_melee_hit`                  | `Heal Allies within %s Blocks for %s Health on Melee Hit`                           | |
| `increased_healing_per_spell_damage`               | `%s%% %s Healing per Spell Damage`                                                  | |
| `increased_healing`                                | `%s%% %s Healing`                                                                   | Applies to attributes that explicitly heal |
|                                                    |                                                                                     | Applies to Potion of Healing |
|                                                    |                                                                                     | Does not apply to regeneration |
| `more_healing`                                     | `%s%% %s Healing`                                                                   | |
| `chance_to_heal_more`                              | `%s%% Chance to Heal %s%% %s`                                                       | |

---

## Beastweaver Blessings

| Attribute                 | Display Text              | Additional Explanation |
| ------------------------- | ------------------------- | ----------- |
| `blessing_of_the_bear`    | `Blessing of the Bear`    | 2.5 Attack Damage per amplifier |
| `blessing_of_the_eagle`   | `Blessing of the Eagle`   | 20% Critical Damage Multiplier per amplifier |
| `blessing_of_the_mammoth` | `Blessing of the Mammoth` | 3.0 Max Health per amplifier |
|                           |                           | 8% increased Size per amplifier |
| `blessing_of_the_rhino`   | `Blessing of the Rhino`   | 8% less Damage Taken per amplifier |
| `blessing_of_the_serpent` | `Blessing of the Serpent` | 12% Dodge per amplifier |
| `blessing_of_the_stag`    | `Blessing of the Stag`    | 15% increased Movement Speed per amplifier |
|                           |                           | 10% increased Jump Strength per amplifier |
| `blessing_of_the_wolf`    | `Blessing of the Wolf`    | 10% increased Attack Speed per amplifier |
|                           |                           | 12% increased Companion Damage per amplifier |

---

## Enemy Attributes

| Attribute             | Display Text           | Additional Explanation |
| --------------------- | ---------------------- | ----------- |
| `drop_increased_loot` | `%s%% %s Loot`         | Affects enemy equipment and boss crystals |
| `drop_more_loot`      | `%s%% %s Loot`         | Affects enemy equipment and boss crystals |
| `no_attack_damage`     | `Deal no Attack Damage` | |

---

## Special

| Attribute                        | Display Text                     | Additional Explanation |
| -------------------------------- | -------------------------------- | ----------- |
| `attributes_apply_in_both_hands` | `Attributes apply in both Hands` | Indicator that the items custom attributes are applied in both hands |
|                                  |                                  | Does not affect default attributes |
|                                  |                                  | (ie a diamond sword does not grant 7.0 attack damage in off hand)  |