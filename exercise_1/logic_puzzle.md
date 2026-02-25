# Exercise 1: Logic Puzzle with Explanation
Objective: Force the model to "show its work" for a deductive problem.  

## Prompt 1:   
"Alice is older than Bob, and Bob is older than Carol. Who is the youngest? Explain your reasoning before giving the final answer."  

## Model Output for prompt 1:
**Reasoning:**  
1. We have three people: `Alice`, `Bob`, and `Carol`.
2. The first statement says `Alice` > `Bob` (in age).
3. The second statement says `Bob` > `Carol`.
4. By combining these (transitive property), we get `Alice` > `Bob` > `Carol`.  
**Answer:** `Carol` is the youngest.

## Prompt 2
I speak without a mouth and hear without ears. I have nobody, but I come alive with the wind. What am I?  
Explain your reasoning before giving the final answer.  

## Model Output for prompt 2:
**Reasoning:**  
- It “speaks without a mouth,” so it must produce sound without being alive.

- It “hears without ears,” meaning it reacts to sound but has no senses.

- “Has nobody” confirms it’s not a living creature.

- “Comes alive with the wind” hints that it exists or travels through air.  
**Answer:** An echo

## Analysis  
Adding the instruction to "explain reasoning" prevents the model from jumping to a conclusion.  
This intermediate step ensures the model maps out the relationships correctly before deciding the result.  