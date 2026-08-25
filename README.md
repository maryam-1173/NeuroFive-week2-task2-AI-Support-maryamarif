# NeuroFive-week2-task2-AI-Support-maryamarif
internship tasks 
# Chain-of-Thought (CoT) & Persona Prompting

This project compares AI response quality when using a **Plain Direct Prompt** versus an **Enhanced Prompt** combining **Chain-of-Thought (CoT)** reasoning and a **Professional Persona**.

---

## 🎯 Objective
Evaluate how step-by-step reasoning instructions and persona assignment impact the clarity, depth, and structure of AI-generated answers.

---

## 🛠️ Experiment Details
* **Tool Used:** Google Gemini
* **Concepts Covered:** 
  * Chain-of-Thought (CoT) Prompting
  * Persona / Role Prompting
  * Step-by-Step Reasoning vs. Standard Output

---

##  Test Problem
> A company sells a product for **$100**. The product costs **$60** to produce. The company gives a **10% discount** to the customer. What is the company's profit per product?

---

## 📊 Before vs. After Comparison

| Feature | Run 1: Plain Direct Prompt | Run 2: CoT + Persona Prompt |
| :--- | :--- | :--- |
| **Prompt Used** | *A company sells a product for $100... What is the profit?* | *You are a senior financial analyst. Think step-by-step...* |
| **Response Structure** | Direct calculation + Python code | Explicit numbered steps + Python code |
| **Breakdown** | Discounted Price: $90 <br> Profit: $30 | 1. Discount Amount: $10 <br> 2. Selling Price: $90 <br> 3. Profit per Unit: $30 |
| **Added Value** | Basic explanation | Calculated **33.33% profit margin** |
| **Final Answer** | **$30** | **$30** |

---

## 💡 Key Takeaways
1. **Chain-of-Thought (CoT):** Forces the model to break down calculations explicitly, reducing errors and making logic easy to verify.
2. **Persona Prompting:** Prompts the AI to act like an expert (*Senior Financial Analyst*), automatically providing deeper domain context (e.g., profit margin).
3. **Verdict:** Both methods arrived at the correct answer ($30), but **CoT + Persona** produced a cleaner, professional, and audit-ready analysis.
