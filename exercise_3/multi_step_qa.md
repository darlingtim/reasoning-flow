# Exercise 3: Multi-Step Question Answering
Objective: Decompose complex queries into manageable sub-tasks.

## Model Prompt
use the following steps to answer the next two questions.

1. restate the problem.
2. Break the problem into smaller steps
3. Solve each step 
4. give the final answer



## Model Output for question 1
### Problem
A store increases the price of a $80 item by 25%, then offers a 20% discount on the new price. What is the final price?

---

### 1. Restate the problem
We need to find the final price of an $80 item after it is first increased by 25% and then given a 20% discount on the increased price.

---

### 2. Break the problem into smaller steps
1. Calculate the price after the 25% increase.  
2. Calculate the price after the 20% discount on the increased price.

---

### 3. Solve each step

**Step 1: Price after 25% increase**  

Increase = 25% of 80 = 0.25 × 80 = 20  

New price = 80 + 20 = 100  

**Step 2: Price after 20% discount**  

Discount = 20% of 100 = 0.20 × 100 = 20  

Final price = 100 − 20 = 80  

---

### 4. Final Answer

**$80**

The final price of the item is **$80**.



## Model Output for question 2
### Problem
Solve for x:  
3(2x − 5) + 4 = 2(3x + 1) − 6

---

### 1. Restate the problem
We need to find the value of x that satisfies the equation.

---

### 2. Break the problem into smaller steps
1. Expand both sides of the equation.  
2. Combine like terms on each side.  
3. Move terms containing x to one side and constants to the other.  
4. Solve for x.

---

### 3. Solve each step

**Step 1: Expand both sides**

Left-hand side:  
3(2x − 5) + 4 = 6x − 15 + 4 = 6x − 11  

Right-hand side:  
2(3x + 1) − 6 = 6x + 2 − 6 = 6x − 4  

Equation becomes:  
6x − 11 = 6x − 4

**Step 2: Move 6x terms to one side**

6x − 6x − 11 = 6x − 6x − 4  

−11 = −4

---

### 4. Final Answer

This is a contradiction.  

**No solution**  

✅ The equation has **no solution** because the variable terms cancel out and we are left with a false statement.





## Analysis: 
- The Prompt helped to clearly structure step-by-step reasoning, leading to improved clarity and logical flow.

- Both problems were broken down effectively into manageable steps.

- Calculations and algebraic manipulations were accurate and correctly executed.

- The final solutions were correct: $80 for the price problem and no solution for the equation.

- The reasoning process of the AI, demostrated clear understanding and proper handling of contradictions.