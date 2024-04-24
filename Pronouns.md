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

## Pronoun Tagging Text

For the cats pronouns to appear within text, any usage of singular they should be replaced with:
     
        {PRONOUN/cat_name_replacement/conjugation/optional_tags}

* "cat_name_replacement" is a stand-in for the replacement text for the cat’s name (r_c, s_c, m_c, p_l)
* "conjugation" is a stand-in for any of the 5 conjugations stored in the pronoun dictionary (subject, object, poss, inposs, and self)
* "optional_tags" is a stand-in for anything else that would need to happen to the pronoun. Currently (4/24/24), it is only CAP (to capitalize the first letter of the pronoun)

### Examples

    “m_c was terrifed. They ran home as fast as they could.
    When m_c got there, they checked themself over for injuries.”

Becomes:

    “m_c was terrifed. {PRONOUN/m_c/subject/CAP} ran home as fast as {PRONOUN/m_c/subject} could. 
    When m_c got there, {PRONOUN/m_c/subject} checked {PRONOUN/m_c/self} over for injuries.”

       