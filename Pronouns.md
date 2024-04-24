Pronoun and Verb Tagging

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
| they                	| them              	| their               	| theirs                            	| themselves or themself 	|

>NOTE
>technically, “themselves” is the most formally correct. However, for the singular usage, “themself” is sometimes also used.