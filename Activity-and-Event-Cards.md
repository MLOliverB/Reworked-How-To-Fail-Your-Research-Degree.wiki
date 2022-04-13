// TODO Add explanation about activity and event cards (what they are, how they are used, any rules in the gameplay)

## Card Metadata

All activity cards and event cards are stored in json files, _activity-cards.json_ and _event-cards.json_. Within these files, the cards are stored as an array of objects following a set scheme.

For the purpose of convencience, card groups can also be created which are stored in _card-groups.json_. These groups collect a set of cards under one name either according to their slug or a logic function. This makes event card effects more readable and avoids repetition.

Neither card slugs nor card groups are used by database in the game. When building, every card is assigned a unique numerical id with which it is addressed. Slugs and groups are only there for readability and convenience in order to make it easier to add cards to the system and reference them clearly and easily.

### Activity Cards Example

    ...

    {

        "title": "Contingency time",

        "slug": "act-PLAN-contingency",

        "stage": 1,

        "frequency": 9,

        "image": "act-PLAN-contingency-9.png",

        "description": "Contingency time is time allocated during planning for unforeseen events or problems that may arise.",

        "connectivity": {

            "left": true,

            "right": true,

            "up": true,

            "down": false

        }

    },

    ...

- title (string): The title of the card.
- slug (string): A unique identifier of this card, usually similar to the image filename. The slug should contain hyphens '-' instead of spaces and should clearly indicate both the type of card (activity/event) and its stage and should roughly indicate the title of the card.
    * type abbreviations
        - 'act' for activity cards
        - 'event' for event cards
    * stage abbreviations
        - 'PLAN' for plan stage (1)
        - 'CONTEXT' for context stage (2)
        - 'IMP' for implementation stage (3)
        - 'WRITEUP' for write-up stage (4)
- stage (number - 1,2,3,4): The stage in which this card is playable.
- frequency (number): The frequency of this card within one deck. It is assumed that one deck consists of passing the json file once and adding all cards according to their frequency.
- image (string): the filename of the image for this card. It is assumed that all image files are in the same directory.
- description (string): Optional description of this card. This will be presented to a game facilitator if they are being shown more explanatory information about this card.
- connectivity: A description of the directions in which this card can connect. True indicates the presence of a connecting arrow, false the absence of one.
    * left (boolean)
    * right (boolean)
    * up (boolean)
    * down (boolean)

### Event Cards Example

    ...

    {

        "title": "Advice from academic",

        "slug": "event-CONTEXT-adviceacademic",

        "stage": 2,

        "image": "event-CONTEXT-adviceacademic.png",

        "isOptional": true,

        "effect": "add {1}[act-PLAN-ethics]",

        "elseCondition": false,

        "elseEffect": "-"

    },

    ...

- title (string): The title of the card.
- slug (string): A unique identifier of this card, usually similar to the image filename. The slug should contain hyphens '-' instead of spaces and should clearly indicate both the type of card (activity/event) and its stage and should roughly indicate the title of the card.
    * type abbreviations
        - 'act' for activity cards
        - 'event' for event cards
    * stage abbreviations
        - 'PLAN' for plan stage (1)
        - 'CONTEXT' for context stage (2)
        - 'IMP' for implementation stage (3)
        - 'WRITEUP' for write-up stage (4)
- stage (number - 1,2,3,4): The stage in which this card is playable.
- image (string): the filename of the image for this card. It is assumed that all image files are in the same directory.
- isOptional (boolean): 
- effect (string): 
- elseCondition (string | boolean): 
- elseEffect (string): 