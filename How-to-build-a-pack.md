## Step 1: collect pictures you like, and optionally resize/edit them if you want to
See [this](https://www.pinkpetal.org/index.php?topic=3684.0) thread for some tips.

## Step 2: use the tagger to make pictures database
More about the tagger [here](https://github.com/XelaPy/PyTFall/wiki/Tagger), but it may be difficult to understand for a newbie.
I suggest to load some pack into the tagger (plenty of them [here](https://www.pinkpetal.org/index.php?topic=3401.0)) and see how it looks like.

Note that the packs included into release were converted into webps to make them smaller, but tagger doesn't support this format. So you can't load them into the tagger.
However you can download their jpg/png versions using the link above.

## Step 3: Create character data file
Once again I suggest to open some datafile to see how it looks like. Data files use json format, I suggest notepad+ or atom to work with them. Other editors may be unreliable.
More about data files [here](https://github.com/XelaPy/PyTFall/wiki/Characters-data-files).

## Step 4: check the datafile for errors. They are very common and hard to notice
More about it [here](https://github.com/XelaPy/PyTFall/wiki/Json-format-issues).

In order to have a complete pack, you need images with the following tags:
# **TAGS** -                **SHORT** -          **DESCRIPTION**
* _"vnsprite"_                -  qs     -         used in standard hero-char conversations
* _"battle_sprite"_           -  bs     -         battle image
* _"portrait", "angry"_       -  po-e1  -         for characters listing 
* _"portrait", "happy"_       -  po-e5  -         same as above
* _"portrait", "indifferent"_ -  po-e6  -         same as above
* _"portrait", "sad"_         -  po-e9  -         same as above
* _"portrait", "shy"_         -  po-eb  -         same as above
* _"profile"_                 -  pr     -         default fall-back image
* _"profile", "angry"_        -  pr-e1  -         shown on character profile and in some fallback cases
* _"profile", "happy"_        -  pr-e5  -         same as above
* _"profile", "sad"_          -  pr-e9  -         same as above
* _"girlmeets", "no bg"_      -  pa-l2  -         when meeting girls on the street
* _"girlmeets", "beach"_      -  pa-l5  -         meeting girls on the beach
* _"sex", "no bg"_            -  sx-l2  -         event in tavern
* _"nude", "no bg"_           -  nd-l2  -         fallback for sexual encounters
* _"after sex", "no bg"_      -  cu-l2  -         fallback for sexual encounters + brothel job
* _"beach", "rest"_           -  l5-pc  -         resting on the beach with a team
* _"beach", "bc handjob"_     -  l5-sr  -         event during resting on the beach (add "sex"/sx tag to restrict usage of the image)
* _"fighting"_                -  a8     -         guarding job
* _"stripping", "no bg"_      -  a1-l2  -         strip-bar job
* _"maid"_                    -  a3     -         cleaning job

**_If you did everything right, the pack is ready for the game!_**

With the minimal set, you will notice that the same image is selected over and over again. You have two (non-exclusive) options. The first is to add multiple images with the same tags and let the game randomize them for you. The other option is to create more location/event specific images.
Here is a list of currently used configurations ( '|' means either-or):

### girls on the job
* _"sleeping"|"reading"|"shopping"|"masturbation"|"sport"|"exercising"|"eating"|"bathing"|"rest"_ - used when the character is resting
* _"waitress"_ - bartender job
* _"2c vaginal"|"2c anal"|"after sex"_ - brothel job
* _"stripping", "stage"|"simple bg"|"no bg"|"indoors"_ - stripping job
* _"nude", "no clothes"_ slavemarket
### meeting a girl
* _"girlmeets", "armor"_ - meeting a girl in the arena
* _"girlmeets", "magic"_ - meeting a girl at the mage tower
* _"girlmeets", "outdoors", "nature", "urban"_ - meeting a girl at the park
* _"girlmeets", "urban", "outdoors"_ - meeting a girl on the main street
* _"girlmeets", "schoolgirl", "indoors"_ - meeting a girl in the library
* _"girlmeets", "nature", "wildness"_ - meeting a girl in the forest
* _"girlmeets", "pool"|"beach"|["swimsuit", "no bg"]_ - meeting a girl at the pool or on the beach
* _"girlmeets", "swimsuit", "outdoors"_ - meeting a girl at the beach-cafe
* _"beach", "bathing"|"sleeping"_ - resting on the beach
* _"beach", "bc handjob"|"bc blowjob"|"bc footjob"|"bc titsjob"_ - beach event
### school (configured by school_courses.json)
* _"beauty"|"studying"_
* _"bdsm", "bdsm restrained"_
* _"dancing"|"stripping"|"singing"_
* _"battle"|"armor"|"ninja"_
* _"confident"|"defiant"_
* _"ninja"|"battle"|"exercising"_
* _"stripping"_
* _"etiquette"|"studying"_
* _"maid"|"cleaning"|"waitress"|"bunny"_
* _"bc *"|"2c *"_
## sexual acts
###  before
* _"beach", "swimsuit", ["nude"]_
* _"beach", "nude"_
* _"nature", "lingerie", "urban"|"wildness"_
* _"nature", "nude", "urban"|"wildness"_
* _"living", "lingerie", ["nude"]_
* _"living", "nude"_
###  during
* _"sex", "2c *|bc *", "beach"|["nature", "wildness"]|["nature", "urban"]|"living"_
* _"sex", "masturbation", "beach"|["nature", "wildness"]|["nature", "urban"]|"living"_
* _"nude", "stripping", "beach"|["nature", "wildness"]|["nature", "urban"]|"living"_
* _["nude"], "after sex"_
### after
* _"profile", "beach"|["nature", "wildness"]|["nature", "urban"]|"living", "happy"|"angry"|"sad"|"shy"_
