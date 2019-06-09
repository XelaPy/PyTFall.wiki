Adding new spells and attacks is not as simple as adding traits or characters. Not only you need to get a good animation somewhere, it requires a good deal of knowledge about how battle engine handles those animations.
## Json files
You can find files descriping BE skills in `game\content\db\battle_skillls`, each of them should start with `bes_`to be recognized. Animations themselves can be located everywhere in the game directory, but usually we put them to `game\content\gfx`, more about it below.

### Json files fieds
* class: the logic used for the spell. 
1. Most spells use **BE_Action** class, it simply shows spell animation where you want it to show. 
2. **MultiAttack** class repeats the same attack multiple times, it's used for basic attacks like Axe Strike 2X. 3. **ArrowsSkill** class requires three different animations: when character fires a projectile, the projectile itself and impact animation. 
4. **P2P_Skil** is the same, but needs no firing animation.
5. **BasicPoisonSpell** acts like BE_Action, but also applies poison effect to the target.
6. **BasicHealingSpell** acts like BE_Action, but heals the target.
7. **FullScreenCenteredArealSkill** should be used for full screen animations (1280x720).
8. **ReviveSpell** is special class that can be used to revive an ally withing battle engine.
9. **DefenceBuffSpell** applies a defensive buff to an ally.
10. **ArealSkill** is for spells that target a big area rather than one character, but at the same time don't use full screen animation.
**ATL_ArealSkill** is used for special cases, it uses animation function for the attack, ignoring all usual targeting options. Used when we need to position area spell in unusual way.