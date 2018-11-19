## General Info
Traits data are located in json files in game/content/db/traits folder. You can add new traits to these files, or create a new json file for new traits, it doesn't matter. However, considering the game updates may rewrite existing json files, it's probably better to create your own files.

## Special Traits
Not all traits can be created easily. For instance, main personality traits control how character speaks. So if you create a new one it means you need to add lots of new dialogues to the game, which is way too much for a simple modding. Main personality traits are located in traits_personality.json.

Race traits can be created freely, but they require icons. Races are located in traits_races.json, if you open it you will see that every trait has "icon" field. This way you specify the icon for your trait.

## Traits Fields
Now let's talk about traits fields meaning.
- "id" is both name and unique identifier for the trait. It will be used in interface as trait name, and it must be unique.
- "desc" is description shown in the game. Can be any text.
- "blocks" is the list of traits that characters cannot have no matter what as long as they have your trait.
- "min" and "max": how trait changes min and max values of skills, such as charisma.
- "mod_stats": controls how trait changes current stats. 
It has two meanings: for most stats `"charisma": [1, 2]` means that trait gives +1 to charisma every 2 levels. But for upkeep and disposition the second number is ignored, and the value applies only once. So you can write `"upkeep": [10, 0]` to increase upkeep by 10 as long as characters have this trait. Note that even though the second number is ignored, it still should be there for the sake of readable json file.

You can combine different stats in one line, for example `"mod_stats": {"constitution": [1, 2], "upkeep": [5, 1], "charisma": [-1, 2]} `
"mod_skills": how trait affects skills. It requires 3 numbers: multiplier to action counter, multiplier to training counter and multiplier to skill (when getting a total skill value). 

To keep things simple, skills have theoretical and practical parts. Theoretical can be improved from book, while practical needs actual practice. 

So the first two numbers speed up or slow down learning process for that skill, while the last number can decrease or increase general skill level.

If you want to change only one value, others should be 0. For example
`"mod_skills": {"strip": [0, 0, 0.25]}`
will increase strip level by 25%.

- "effects": effects added by the trait. Effects are hardcoded and have unique logic, so using them in modding won't be simple unless you use already existing ones. You can check our json files to see what kinds of effects we use, or read more about them in ingame encyclopedia.

- "character_trait": should be true for all traits that girls can use.
- "MC_only_trait": should be true for all traits that **only** the main character can use.