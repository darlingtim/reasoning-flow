# Exercise 2: Step-by-Step Reasoning Prompt  
Objective: Use specific triggers like "Think step by step" to improve mathematical accuracy.  
## Problem:
 Calculate the factorial of 5.  
 
 ## Prompt Without Chain of Thought
 ("What is the factorial of 5?") 
 ## Output without chain of Thought   
 The factorial of 5 is 120. 

 ## Prompt With Chain of Thought 
 use this chain of thought to solve subsequent math question on factorial and do not use any digital or calculator tool. 
 Example question: Calculate 5!.

 **Reason aloud:**   
 Thinking step by step.
 1. A factorial is the product of all positive integers up to n. where n is the number given.
 2. Start with 1 * 2 = 2
 3. Multiply step 2 by 3: 2 * 3 = 6
 4. Multiply step 3 by 4: 6 * 4 = 24  
 5. Multiply step 4 by 5 (The last number which is number given in the question): 24 * 5 = 120.

 **Final Answer:** 120.

 ## Next prompt 
 Calculate 10!

 ## Output of Prompt
 A factorial is the product of all positive integers up to the given number.  
  
So,  
  
10! = 1 × 2 × 3 × 4 × 5 × 6 × 7 × 8 × 9 × 10  
  
Now multiply step by step:  
  
1 × 2 = 2  
2 × 3 = 6  
6 × 4 = 24  
24 × 5 = 120  
120 × 6 = 720  
720 × 7 = 5040  
5040 × 8 = 40320  
40320 × 9 = 362880  
362880 × 10 = 3,628,800  
  
Final Answer: 3,628,800  

## Analysis
 While both reached the correct answer for this simple problem, the "step-by-step" version provides a verification trail. In complex coding or math, this pattern significantly reduces "off-by-one" errors or calculation slips.
