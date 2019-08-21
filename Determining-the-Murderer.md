-As of right now, the murderer MUST have opportunity, motive and a lack of an alibi.

-**Opportunity** is broken up into two parts: a time where the suspect wouldn't be spotted, and a scenario where the suspect would use the murder weapon. No one can verify the location of a character who was alone at the time of the murder, giving them opportunity. As for the murder weapon, a character would be deemed suspicious if they were seen holding the murder weapon at some point, especially if it's not common for them to do so, or if the weapon is something that a character personally owned.    

-The **motive** can be a wide variety of things, from greed to revenge to self-defense. Typically a suspect won't reveal their own motive, but sometimes they might on accident. Most motives will have a counter, however --something that would dissuade a suspect from acting on their motive. Usually, this counter will be much stronger than the motive itself so the player will not be confused. 

-An **alibi** is also broken up into two parts: a **location** and an **activity**. The murderer can be lying about either one of these. Lying about one negates the whole alibi.  

-For extra assurance that the mystery can be solved, there is something **noteworthy** about the scene that can be used to further narrow down suspects, such as the scene being particularly violent or that the victim was obviously surprised. If a suspect contains a trait that aligns with this fact, then it's considered suspicious.
> * Example 1: The victim is killed by a hammer that resulted in a bloody scene. Suspect 3 has a massive phobia when it comes to blood and hasn't exhibited any erratic behavior to suggest that phobia had been triggered, so there's a good chance that Suspect 3 is innocent.  
> * Example 2: The killing blow was dealt cleanly and from behind, suggesting a sneak attack. Suspect 4 likes to hunt in his spare time, --a hobby that requires stealth. This makes them a good candidate for the murder. 

Before interviewing suspects, the player needs to gather evidence from the crime scene itself. After that, the player must gather clues from statements from all suspects and match them with that evidence.

Here is a general table of what that evidence will be used for. While some suspects can have traits that point them toward being the culprit, only one character is allowed to, and in fact must have, all these traits in order to be considered the culprit.  

(1) denotes implication and (0) denotes exoneration.

|         | alibi | weapon | motive | noteworthy |
|---------|:--------: |:------:|:------:|:------:|
|suspect 1|    (0)    |   (1)  |  (0)   |   (0)  |
|suspect 2|    (0)    |   (0)  |  (0)   |   (1)  |
|suspect 3|    (1)    |   (1)  |  (1)   |   (1)  |  

## Eliminating Suspects
To keep the game from becoming too easy, most clues must be kept vague and cannot directly point to only one or two characters. The last thing we need is to have a single clue that points to only one person in the game, rendering it already solved. When generating clues, the number of applicable characters must be taken into account.

The Zebra puzzle is mentioned in the inspiration page. While it's not entirely applicable for this project, it does introduce some useful ideas, including the use of boolean algebra to make deductions. This will make it much easier for the game to notice when too specific clues occur. 

Each category of the suspect's data consists of two parts, a statement about the suspect and something that either proves or disproves this statement. This will help enhance a weaker clue or dilute a stronger one. As of now, the game will make no distinction between the two parts.
Example: Suspect 1 claims that he was making tea in the kitchen (part 1); Suspect 3 complains that no one had made tea that morning (part 2). This proves that Suspect 1 was lying about his alibi. 