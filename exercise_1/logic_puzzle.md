# Exercise 1: Logic Puzzle with Explanation
Objective: Force the model to "show its work" for a deductive problem.  

## Prompt:   
"Alice is older than Bob, and Bob is older than Carol. Who is the youngest? Explain your reasoning before giving the final answer."  

## Model Output:
**Reasoning:**  
1. We have three people: Alice, Bob, and Carol.
2. The first statement says Alice > Bob (in age).
3. The second statement says Bob > Carol.
4. By combining these (transitive property), we get Alice > Bob > Carol.
Answer: Carol is the youngest.

## Analysis  
Adding the instruction to "explain reasoning" prevents the model from jumping to a conclusion. This intermediate step ensures the model maps out the relationships correctly before committing to a result.  