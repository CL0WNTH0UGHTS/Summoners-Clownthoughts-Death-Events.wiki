_written by Key and Summoner_

ClanGen, with the addition of the new pronoun system (which would allow players to assign cats their own sets of pronouns), requires that every text that involves a singular use of _they_ have a pronoun tag on it, as to be automatically replaced by the chosen cats pronouns.

Pronouns are stored as:

        {
            "subject": "they",
            "object": "them",
            "poss": "their",
            "inposs": "theirs",
            "self": "themself",
            "conju": 1
        },

With each line (subject, object, poss, inposs, and self) refer to the different conjugations that pronouns have:

| Subject (“subject”) 	| Object (“object”) 	| Possessive (“poss”) 	| Independent Possessive (“inposs”) 	| Reflexive (“self”)     	|
|---------------------	|-------------------	|---------------------	|-----------------------------------	|------------------------	|
| he                  	| him               	| his                 	| his                               	| himself                	|
| she                 	| her               	| her                 	| hers                              	| herself                	|
| they                	| them              	| their               	| theirs                            	| themselves or themself* 	|

>*technically, “themselves” is the most formally correct. However, for the singular usage, “themself” is sometimes also used.

The "conju" line determines on how to conjugate verbs. There are only two basic verb conjugations that ClanGen uses: singular and plural.  Although they/them can be singular, it still takes plural verbs. The same can be said for some non-standard/neopronouns.

| **Value of “conju”** 	| **Verb conjugations**          	|
|----------------------	|--------------------------------	|
| 1                    	| Plural verbs (are, run, ext)*  	|
| 2                    	| Singular verbs (is, runs, ext) 	|

Each cat stores a list of pronoun dictionaries, to allow for multiple pronouns for a single cat. When processing a snippet of text, a random pronoun from the list will be selected and used consistently throughout the snippet. 

## Pronoun tagging

For the cats pronouns to appear within text, any usage of singular they should be replaced with:
     
        {PRONOUN/cat_name_replacement/conjugation/optional_tags}

* "cat_name_replacement" is a stand-in for the replacement text for the cat’s name (r_c, s_c, m_c, p_l)
* "conjugation" is a stand-in for any of the 5 conjugations stored in the pronoun dictionary (subject, object, poss, inposs, and self)
* "optional_tags" is a stand-in for anything else that would need to happen to the pronoun. Currently (4/24/24), it is only CAP (to capitalize the first letter of the pronoun)

For example,

    “m_c was terrifed. They ran home as fast as they could.
    When m_c got there, they checked themself over for injuries.”

Becomes,

    “m_c was terrifed. {PRONOUN/m_c/subject/CAP} ran home as fast as {PRONOUN/m_c/subject} could. 
    When m_c got there, {PRONOUN/m_c/subject} checked {PRONOUN/m_c/self} over for injuries.”

## Verb tagging

Furthermore, if a verb has both a singular and plural version of itself (is and are), then a verb tag is to be placed. This is so that whenever custom pronouns are used (IE, she/her), it makes sense grammatically.

    {VERB/cat_name_replacement/plural_verb/singular_verb}

* "cat_name_replacement" is a stand-in for the replacement text for the cat’s name (r_c, s_c, m_c, p_l)
* "plural_verb" is a stand-in for the plural version of a verb (IE are/were)
* "singular_verb" is a stand-in for the singular version of a verb (IE is/was)

For example,

    “m_c is being attacked! They haul themselves to their feet, and are shocked! The attacker was r_c!”

Becomes

    “m_c is being attacked! {PRONOUN/m_c/subject/CAP} {VERB/m_c/haul/hauls} {PRONOUN/m_c/self} to {PRONOUN/m_c/poss} feet, 
    and {VERB/m_c/are/is} shocked! The attacker is r_c!”

## Tips, Tricks, and Errors

Whenever you are writing any form of event, it is best to first write the event using they/them pronouns. Once finished, you can go back to decide if any instances are singular (and have to be replaced by a pronoun tag) or plural (and keep it as it is). This not only makes writing easier, but ensures that the text still makes sense when multiple cats in the text use the same pronoun.

Furthermore, if your event has expierenced an [Error2](https://github.com/ClanGenOfficial/clangen/wiki/%5BWriting%5D-%E2%80%90-Basic#error2) bug, then you can run the event through https://cgen-tools.github.io/pronoun-tester/, which will test the event and show where there is an issue.
> its also a good tool for seeing if an event makes sense with the pronoun/verb tags chosen.


Example of a properly tagged event that makes sense gramatically:

![Example of a properly tagged event that makes sense gramatically](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/d69899a9-f73d-4af7-ae84-05e329e2d38a)
![image](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/6a4a6826-5430-42cd-92c5-a1b81d9a26cb)

Example of an inproperly tagged event:

![image](https://github.com/CL0WNTH0UGHTS/Summoners-Clownthoughts-Death-Events/assets/124001594/b36c6dba-7b20-4833-8845-cc24f0dc8e29)


## Examples

Example of a pronoun/verb tagged patrol (located in the patrol > desert > hunting > greenleaf.json):

    {
        "patrol_id": "dst_hunt_random_greenleaf_siblings3applocked2",
        "biome": ["desert"],
        "season": ["greenleaf"],
        "types": ["hunting"],
        "tags": [],
        "patrol_art": "hunt_general_intro",
        "min_cats": 3,
        "max_cats": 3,
        "min_max_status": {
            "apprentice": [1, 6],
            "all apprentices": [3, 3]
        },
        "weight": 40,
        "intro_text": "It's nice to get the chance to go out hunting together. app1 knows they're all still in the apprentice den together, but their different mentors and focuses and skills - it's not the same as it was back in the nursery with {PRONOUN/app1/poss} littermates. And the greenleaf sun is so warm and bright!",
        "decline_text": "Their mentors hold them back with a gentle word - the warriors have other plans for the apprentices today.",
        "chance_of_success": 40,
        "relationship_constraint": ["siblings"],
        "success_outcomes": [
            {
                "text": "Yeah, it's a relatively okay hunt, with a couple d_tp_p and a dirty d_tp_s. But what app1 is actually going to remember about today is that app2 thinks that {PRONOUN/app2/poss} mentor and app3's would make a cute couple!",
                "exp": 30,
                "weight": 20,
                "prey": ["small"],
                "relationships": [
                    {
                        "cats_to": ["patrol"],
                        "cats_from": ["patrol"],
                        "mutual": false,
                        "values": ["platonic", "respect"],
                        "amount": 5
                    }
                ]
            },
            {
                "text": "It turns out s_c has really been listening to {PRONOUN/s_c/poss} mentor's tips for hunting - and {PRONOUN/s_c/subject}{VERB/s_c/'re/'s} willing to pass it on!",
                "exp": 30,
                "weight": 20,
                "stat_skill": ["HUNTER,0"],
                "prey": ["small"],
                "relationships": [
                    {
                        "cats_to": ["patrol"],
                        "cats_from": ["patrol"],
                        "mutual": false,
                        "values": ["platonic", "respect"],
                        "amount": 5
                    }
                ]
            }
        ],
        "fail_outcomes": [
            {
                "text": "Together they manage a grand haul of one d_tp_s, and not even a very big d_tp_s at that. They have a lot more to learn before they'll all be ready to take on the responsibility of providing for c_n.",
                "exp": 0,
                "weight": 20,
                "prey": ["very_small"]
            }
        ]
    }

Example of a pronoun/verb tagged moon event (found under resources > events > injury > mountain > general.json):

    {
        "injury": "water in their lungs",
        "tags": [
            "Newleaf",
            "Greenleaf",
            "Leaf-fall"
        ],
        "event_text": "m_c fell into a river, and inhaled a lot of water before managing to get out. {PRONOUN/m_c/subject/CAP}{VERB/m_c/'ve/'s} been hacking and sputtering ever since.",
        "history_text": {
            "reg_death": "m_c died from water-inhalation after falling in the river."
        },
        "cat_trait": null,
        "cat_skill": null,
        "other_cat_trait": null,
        "other_cat_skill": null
    },

Example of a pronoun/verb tagged thought (found under resources > thoughts > alive > leader.json):

    {
        "id": "leader_DF",
        "thoughts": [
            "Thinks {PRONOUN/m_c/subject} {VERB/m_c/have/has} been hearing the voices of Dark Forest cats...",
            "Is pondering recent dreams {PRONOUN/m_c/subject} {VERB/m_c/have/has} had... perhaps from the Dark Forest?"
        ],
        "random_living_status": [
            "darkforest"
        ]
    },

Example of a pronoun/verb tagged relationship event (found under relationship_events > normal_interactions > admiration > increase.json:

    {
		"id": "admire_med_inc_medium1",
		"interactions": [
			"m_c watched r_c show kindness and compassion towards {PRONOUN/r_c/poss} patients.",
			"m_c caught a glimpse of r_c caring for a wounded warrior with confidence and grace.",
			"m_c spent some time hanging out with r_c in the medicine den.",
			"m_c hopes r_c knows how grateful {PRONOUN/m_c/subject} {VERB/m_c/are/is} to have {PRONOUN/r_c/object} as a medicine cat.",
			"m_c went to r_c for advice about a dream {PRONOUN/m_c/subject} had."
		],
		"random_status_constraint": [
			"medicine cat",
			"medicine cat apprentice"
		],
		"also_influences": {
			"comfortable": "increase",
			"platonic": "increase",
			"trust": "increase"
		}
	},

       