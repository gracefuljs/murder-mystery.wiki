However many clues are generated relies on the complexity of the mystery. This complexity is based on the difficulty level.

There are three types of clues:
* ones that point towards a suspect being the culprit
* ones that point away from the suspect being the culprit
* red herrings

For each suspect, there are roughly eight clues. Some can have more or less. With the exception of the murderer, those with less clues need those clues to be stronger.

## Point System and Clue Strength
Perhaps a way to keep the clues varied but still sufficient is to utilize a point system and give each clue (or type of clue) a particular strength rating. For example, having a witness to back up a claim is stronger than an analysis of a suspect's character.

During generation, the likelihood of stronger clues appearing drops significantly after each appearance.

Sometimes clues require multiple parts to compose a complete thought. For example, a suspect may state that they saw a person near a certain area, but that wouldn't be enough to prove that the suspect was there, there needs to be more evidence discovered to prove it.

## Types of Clue Narratives and Clue Relationships
To add a bit of complexity, clue narratives are divided into two parts. These parts offer only a partial story on their own. As stated above, these parts either implicate (truthy) or exonerate (falsy) a particular suspect, but the two parts combined give the final word. They follow the rules of boolean algebra. 
>Implicate (1) AND Exonerate (0) = Exonerate  
>Implicate (1) AND Implicate (1) = Implicate  
>Exonerate (0) AND Exonerate (0) = Exonerate  

Of course this isn't how it works in real life, or even a real detective game, as there are a lot more nuances than this, but that's adding more complexity than I'm able to have at the moment. Perhaps in the future this will change.

### Narratives
A narrative is the full story of a suspect's role in the mystery in regards to a particular category (ie their motive). Narratives need to either support or negate each other, so they need a way to know generically what they are. For example, a character 's motive is that he needs money (truthy), but the mystery sets it so that this is negated. The second part of the narrative needs to be related to the fact that it seems like he needs money, but he actually doesn't (falsy). 


So, to recap, clues 
* have a truthiness that determines a suspect's culpability
* have a narrative type that can be expanded using variables
* are paired with another clue to tell a full narrative


`const Clue = function(narrarive, implicationTruth, strength)`