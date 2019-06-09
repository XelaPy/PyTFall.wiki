Adding new spells and attacks is not as simple as adding traits or characters. Not only you need to get a good animation somewhere, it requires a good deal of knowledge about how battle engine handles those animations.
## Json files
You can find files descriping BE skills in `game\content\db\battle_skillls`, each of them should start with `bes_`to be recognized. Animations themselves can be located everywhere in the game directory, but usually we put them to `game\content\gfx`, more about it below.

### Json files fieds
* class: the logic used for the spell. 
> 1. Most spells use **BE_Action** class, it simply shows spell animation near the single target.
> 2. **MultiAttack** class repeats the same attack multiple times, it's used for basic attacks like Axe Strike 2X. 
> 3. **ArrowsSkill** class requires three different animations: when character fires a projectile, the projectile itself and impact animation. 
> 4. **P2P_Skil** is the same, but needs no firing animation. ArrowsSkill and P2P_Skil show projectile flying to the target and then doing something to it, rather than showing animation instantly like all other classes do.
> 5. **BasicPoisonSpell** acts like BE_Action, but also applies poison effect to the target.
> 6. **BasicHealingSpell** acts like BE_Action, but heals the target.
> 7. **FullScreenCenteredArealSkill** should be used for full screen animations (1280x720).
> 8. **ReviveSpell** is special class that can be used to revive an ally withing battle engine.
> 9. **DefenceBuffSpell** applies a defensive buff to an ally.
> 10. **ArealSkill** is for spells that target a big area rather than one character, but at the same time don't use full screen animation.
> 11. **ATL_ArealSkill** is used for special cases, it uses animation function for the attack, ignoring all usual targeting options. Used when we need to position area spell in unusual way.

* name: name of the attack/spell, must be unique.
* menu_pos: where this attack/spell should be in battle engine menu compared to other attacks/spells. The lower the number, the higher the position.
* attributes: control the logic of the spell. Expects a list of special attributes.
One of them should be attack type: `melee, ranged, magic or status`. It controls stats used to deal the damage and defend from it. Melee is stuff like swords, ranged is stuff like bows, magic is any kind of spell, status is special things like magical shields or poisons.
It also should include one or more elements used by the attack/spell. Possible elements are: `fire, water, air, earth, ice, electricity, light, darkness, physical, poison`. Simple non-magical attacks could have physical element only. While high tier attacks could even use everything at once.
Elements decide how effective this attack/spell will be, as the target may be weak or resistant to certain elements.
Finally, attributes may include attribute `inevitable`. It means this attack cannot be dodged no matter what. Ideally should be used only for high tier attacks.
* kind: should be used for unusual spells that don't just damage enemy.
`buff` applies a buff to an ally, `damage_over_time` is used for poisons, `healing` heals the target, `revival` is for reviving spells.
* effect and multiplier: control spells damage. Effect sums with the caster's stats and multiplier multiplies the final spell damage after all calculations.
Work differently for special spells: for healing "effect": 0.1 means healing 10% of max health, for poisons it means damage the target by 10% of its health. For others like magical shields it's meaningless.
* mp_cost, vitality_cost and health_cost: how much spell costs. If you have none of them, the spell/attack will be free. You also can use all three if you want.
If value is less than 1, it acts as a percentage. For instance `"health_cost": 0.5` means the spell will cost 50% of caster max health. It's can't be 100%, but you can make it close, like 0.95 = 95%.
* range: how far spell/attack can be used.  Can be from 1 to 4. Currently we have four rows in battle engine. Range 1 means it only can attack the closet row, while range 4 means no restrictions.
* type: who can be targeted by this spell/attack. By default it's one enemy, so we use this field only when we need another target(s). 
Can be: 
> 1. all_enemies: all enemies are targeted.
> 2. sa: one ally. Normally used for healing or buffs.
> 3. all_allies: all allies, for example for mass healing.
* piercing: can be true or false. If true, can attack enemies on back row without the need to kill everyone on the front row.
* true_pierce: can be true or false. If true, and piercing is also true, spell can target enemies on back row without damage penalty (usual penalty is -50% of damage, unless you killed everyone on the front row). Ideally should be used for high tier attacks/spells.
* desc: short description, used in interface. Can be any text.
* tier: determines how powerful this spell is. Can be from 0 to 4. It doesn't actually control the damage, it tells the game how rare this spell should be. Tier 0 spells/attacks are common, all characters can use them. While tier 4 is  the most powerful, and only high level characters should have access to them.
