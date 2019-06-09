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
* tier: determines how powerful this spell/attack is. Can be from 0 to 4. It doesn't actually control the damage, it tells the game how rare this spell should be. Tier 0 spells/attacks are common, all characters can use them. While tier 4 is  the most powerful, and only high level characters should have access to them.
* attacker_effects: animation (and sound) that plays before spell is activated, ie when character casts it.
>         "attacker_effects": {
>             "gfx": "cast_ice_1",
>             "sfx": "default",
>             "zoom": 1.5,
>             "duration": 0.84,
>             "cast": {
>                 "point": "bc",
>                 "yo": -75
>             }
gfx is the name of animation, and sfx is the sound used by it. We have default sounds for them, in which case default is used.
zoom changes animation size, duration is animation duration in seconds (it's always important, the game hides animation immediately and starts next animation after waiting for duration, so if it's incorrect and the animation you use is actually longer or shorter, it will look weird).
Cast part controls the position of animation. Quoting the code,
>                 if type == "sopos":
>                     xpos = char.be.default_pos[0] + char.besprite_size[0] / 2
>                     ypos = char.be.default_pos[1] + yo

>                 if type == "pos":
>                     xpos = char.be.current_pos[0]
>                     ypos = char.be.current_pos[1] + yo
>                 elif type == "center":
>                     xpos = char.be.current_pos[0] + char.besprite_size[0] / 2
>                     ypos = char.be.current_pos[1] + char.besprite_size[1] / 2 + yo
>                 elif type == "tc":
>                     xpos = char.be.current_pos[0] + char.besprite_size[0] / 2
>                     ypos = char.be.current_pos[1] + yo
>                 elif type == "bc":
>                     xpos = char.be.current_pos[0] + char.besprite_size[0] / 2
>                     ypos = char.be.current_pos[1] + char.besprite_size[1] + yo
>                 elif type == "fc":
>                     if char.be.row in [0, 1]:
>                         xpos = char.be.current_pos[0] + char.besprite_size[0]
>                         ypos = char.be.current_pos[1] + char.besprite_size[1] / 2 + yo
>                     else:
>                         xpos = char.be.current_pos[0]
>                         ypos = char.be.current_pos[1] + char.besprite_size[1] / 2 + yo
So in other words, bc targets bottom center of character, tc top center, etc.
yo means yoffset, ie we add 75 pixels to y position, to make spell look better. xo would do the same for x position.
You can't predict how spell will look like before trying it in game, so if it doesn't look perfectly, manupulating yo and xo often helps.
* main effect: actual spell animation
>         "main_effect": {
>             "gfx": "ice_2",
>             "sfx": "content/sfx/sound/be/ice1.mp3",
>             "duration": 1.5,
>             "aim": {
>                 "point": "bc",
>                 "anchor": [0.5, 1.0],
>                 "yo": 80
>             },
>             "start_at": 0,
>             "zoom": 1.3
>         },
gfx is the name of animation, and sfx is the sound used by it. duration is animation duration in seconds. aim works in the same way as cast works for attacker effect. anchor controls how we position spell. anchor[0.0, 0.0] is left top part of spell, anchor[1.0, 1.0] is right bottom, anchor[0.5, 0.5] is the center. You can use any values from 0 to 1 here, like [0,25, 0.75] if it looks good in battle engine.
So in our case, we try to position center bottom of spell (anchor": [0.5, 1.0]) to bottom center of target ("point": "bc").

start_at allows to add pause before animation starts playing. Useful in some cases, for example for P2P class, when you have another animation playing before main animation.

* target_sprite_damage_effect"
how target reacts to be damaged by spell/attack. We have a number of hardcoded effects, adding new ones needs you to know how to code in renpy. initial_pause is pause before we show this effect, and duration is its duration in seconds.
You can find the existing damage effects by searching for target_sprite_damage_effect in skills json files, or based on this code:
>                     if gfx == "shake":
>                         at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx == "true_dark": # not used atm! will need decent high level spells for this one!
>                         what = AlphaBlend(Transform(what, alpha=.8), what, Transform("fire_logo", size=target.besprite_size), alpha=True)
>                     elif gfx == "true_water":
>                         what = AlphaBlend(Transform(what, alpha=.6), what, Transform("water_overlay_test", size=target.besprite_size), alpha=True)
>                     elif gfx == "vertical_shake":
>                         at_list = [vertical_damage_shake(.1, (-5, 5))]
>                     elif gfx == "fly_away":
>                         at_list = [fly_away]
>                     elif gfx == "on_air":
>                         at_list = [blowing_wind()]
>                     elif gfx.startswith("iced"):
>                         child = Transform("content/gfx/be/frozen.webp", size=target.besprite_size)
>                         what = AlphaMask(child, what)
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx.startswith("on_darkness"):
>                         size = int(target.besprite_size[0]*1.5), 60
>                         what = Fixed(what, Transform("be_dark_mask", size=size, anchor=(.5, .3), align=(.5, 1.0), alpha=.8), xysize=(target.besprite_size))
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx.startswith("on_light"):
>                         size = int(target.besprite_size[0]*2.5), int(target.besprite_size[1]*2.5)
>                         what = Fixed(what, Transform("be_light_mask", size=size, align=(.5, 1.0), alpha=.6), xysize=(target.besprite_size))
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx == "on_death":
>                         what = AlphaBlend(Transform(what, alpha=.5), what, dark_death_color(*target.besprite_size), alpha=True)
>                     elif gfx.startswith("on_dark"):
>                         child = Transform("content/gfx/be/darken.webp", size=target.besprite_size)
>                         what = AlphaMask(child, what)
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx.startswith("frozen"): # shows a big block of ice around the target sprite
>                         size = (int(target.besprite_size[0]*1.5), int(target.besprite_size[1]*1.5))
>                         what = Fixed(what, Transform("content/gfx/be/frozen_2.webp", size=size, offset=(-30, -50)))
>                         t = self.target_sprite_damage_effect.get("duration", 1)
>                         at_list=[fade_from_to_with_easeout(start_val=1.0, end_val=.2, t=t)]
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx.startswith("burning"): # looks like more dangerous flame, should be used for high level spells
>                         child = Transform("fire_mask", size=target.besprite_size)
>                         what = AlphaMask(child, what)
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx.startswith("on_fire"):
>                         what = AlphaBlend(Transform(what, alpha=.8), what, fire_effect_color(*target.besprite_size), alpha=True)
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx.startswith("on_water"):
>                         sprite_size = target.besprite_size
>                         child = Transform("be_water_mask", size=sprite_size)
>                         what = Fixed(what, AlphaMask(child, what), xysize=sprite_size)
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx.startswith("on_ele"):
>                         sprite_size = target.besprite_size
>                         child = Transform("be_electro_mask", size=sprite_size)
>                         what = Fixed(what, AlphaMask(child, what), xysize=sprite_size)
>                         if gfx.endswith("shake"):
>                             at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx.startswith("poisoned"): # ideally we could use animated texture of green liquid, but it's hard to find for free...
>                             what = AlphaBlend(Transform(what, alpha=.8), what, poison_effect_color(*target.besprite_size), alpha=True)
>                             if gfx.endswith("shake"):
>                                 at_list = [damage_shake(.05, (-10, 10))]
>                     elif gfx == "being_healed":
>                             what = AlphaBlend(Transform(what, alpha=.9, additive=.4),
>                                               what, healing_effect_color(*target.besprite_size),
>                                               alpha=True)

