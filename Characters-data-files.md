Every character must have a data file to be used by the game. In this article I will explain how this works.
# Unique Characters Data Fields
## General Fields
- "id": unique identifier, mandatory field. Every character should have a unique identifier without spaces (you can use underscore character "_" instead of spaces if needed) that matches the name of the folder with characters pictures. If they won't match, the character will appear in the game, but without a single picture.
- "name": character first name, mandatory field. It's mandatory because without it the game will use id instead, and usually it's not a good idea.
- "fullname": full character name, optional field. If a character has additional names, like surname, you could use full name field to set it. It's not mandatory because the game simply will use name field everywhere without it.
- "nickname": character nick name, optional field. If a character has a nickname of some kind, you can set it here if you want to.
- "desc": description, optional field. You can write here a short description that will be seen at the character personal screen.
- "gender": character gender, optional field. By default it's female, since the game does not support other genders atm. But it might change in the future.

## Personal Fields
- "race": base character race. Since it's close to impossible to code all existing fictional races, we use the system of base races. You can find existing races in game\content\db\traits_races.json.
When you create a character, you should pick the closest of them, even if actual character race is different. If you don't know what to pick, or won't pick a race at all, there is Unknown race for such cases.
- "full_race": actual name of character race. You can write anything here, and it will be shown in the game.
- "personality": character archetype. You can find existing races in game\content\db\traits_personality.json. Archetype is, generally speaking, mentality and temper. They are based on Japanese terms, since Japanese artists provide us the vast majority of characters with high quality pictures. By default it's Deredere.
- "breasts": nuff said. There could only be values like "Abnormally Large Boobs", "Big Boobs", "Average Boobs", "Small Boobs". By default it's average.
- "body": character constitution. There could only be values like "Lolita", "Slim", "Chubby", "Athletic", "Manly". By default it's slim.
- "color": a highly optional field, it sets the color of character name in dialogues. You can see the names of available colors in game\library\color.rpy.
- "what_color": another highly optional field, it works just like "color", but sets the color for text said by character.
- "arena_willing": can be true or false. It shows whether character will fight at arena on her own or not.
- "status": can be "free" or "slave". It's fairy difficult to change the status in game, so pick wisely.
- "level": initial character level. It's 1 by default.
- "height": character height, ie the size of her sprite in the game. Can be "tall", "short" and "average". It's average by default.
- "gold": initial amount of gold. It's 0 by default.

## Stats and Traits
- "stats": you always can manually change character stats. If you set charisma 50 for example, the character will get additional charisma in an amount of half of the available at her level. At level one max charisma is 60, thus at level 1 she will get +30 charisma. This is a very powerful field that easily can make characters overpowered, so use it with caution.
- "skills": initial bonuses to skills.
- "ab_traits": traits that are forbidden for that character and can never ever be obtained by her.
- "basetraits": character class. You can find available character classes in game\content\db\traits_class.json. A character can only have either one or two classes, and if she has only one, it becomes twice as powerful.
- "elements": elements of magic. They give certain bonuses and penalties to both magic damage and defense, depending on magic element. A character can have as many elements as you want, but many bonuses and penalties will cancel each other, so it's not wise to give too many element traits.
- "traits": a list of character traits. 
- "battle_skills": a list of character battle skills
- "magic_skills": a list of character spells