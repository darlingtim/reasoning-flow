# Reasoning-Flow

This project is part of the **Prompt Piscine** series. It focuses on enhancing the logical accuracy of Large Language Models (LLMs) by implementing **Chain-of-Thought (CoT)** prompting. By encouraging the model to "think out loud," we reduce errors in math, logic, and complex problem-solving.

## 📁 Project Structure

```text
reasoning-flow/  
├── exercise_0/
│   └── hello.py        # Environment verification
├── exercise_1/  
│   └── logic_puzzle.md       # Deductive reasoning with explanations
├── exercise_2/  
│   └── step_by_step.md       # Comparative analysis of CoT triggers
├── exercise_3/  
│   └── multi_step_qa.md      # Breaking down complex calculations
├── .gitignore                # Files to ignore
└── README.md                 # Project documentation
```

## ⚙️ Installation
1. Ensure Python 3.9+ is installed.  

2. Clone the repository and navigate into the directory:  
```bash 
    cd reasoning-flow
```

3. Create and activate a virtual environment:  
```bash  
python -m venv venv  
#macOS/Linux:  
source venv/bin/activate  
#Windows:  
.\venv\Scripts\activate
```

4. Install Dependencies:
```bash
pip install -r requirements.txt
```

5. Verify the environment:
```bash
python exercise_0/hello.py
```

## 🛠️ Exercises Overview
**Exercise 1: Logic Puzzle with Explanation**  
I practiced forcing the model to map out internal logic before arriving at a conclusion. By asking for reasoning   first, the model successfully navigated transitive relationships (e.g., A > B > C) without skipping critical steps.  

**Exercise 2: Step-by-Step Reasoning**  
This exercise compared standard prompts against those using the "Let's think step by step" trigger.  
Even for straightforward tasks like factorials, the structured reasoning provided a verification trail that prevents common computational slips.  

**Exercise 3: Multi-Step Question Answering**  
I implemented a "logic rail" pattern to solve multi-part math problems.  
By requiring the model to restate the problem and solve sub-operations independently, I eliminated errors caused by the model attempting to calculate the entire equation in a single pass.  

## 📝 Key Insights  
**Reasoning is a Buffer:** Intermediate steps serve as a "scratchpad" for the AI, significantly increasing accuracy on non-trivial tasks.  

**Decomposition is Key:** Breaking a complex prompt into small, verifiable chunks (Exercise 3) prevents the model from conflating different parts of a problem.  

**Explicit Triggers:** Simple phrases like "Let's think step by step" act as powerful instructions that pivot the model from pattern-matching to sequential processing.   
