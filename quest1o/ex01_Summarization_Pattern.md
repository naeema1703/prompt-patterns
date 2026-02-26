# # Exercise 1: Summarization Pattern

## Objective

## 1.  Write a weak prompt: "Summarize this text."

**Prompt:**  

Summarize this text.

**input text:**  
Fuel prices have increased globally due to supply chain disruptions and higher production costs. This rise has affected transportation fares and food prices. Governments are considering policies such as subsidies to reduce the impact on citizens.

**Model Output:**  
Fuel prices have risen worldwide due to supply chain issues and higher production costs, affecting transportation and food prices. Governments are considering subsidies to reduce the impact on citizens.

## 2. Refined Reusable Prompt

**Prompt:**  
Summarize the following text in **3 bullet points**, focusing on the **main arguments** and **ignoring examples**.

**Input Text:**  
Fuel prices have increased globally due to supply chain disruptions and higher production costs. This rise has affected transportation fares and food prices. Governments are considering policies such as subsidies to reduce the impact on citizens.

**Model Output:**
- Global fuel prices have increased due to supply chain disruptions and higher production costs.
- Rising fuel prices have led to higher transportation and food costs.
- Governments are considering subsidy policies to ease the impact on citizens.

---

## 3. Testing the Reusable Prompt with Different Inputs

### Test Input 1: News Article

**Input Text:**  
Low voter turnout was recorded during a council election due to public distrust and allegations of vote buying. Violence and logistical failures further discouraged participation.

**Model Output:**
- The election recorded low voter turnout due to public distrust.
- Allegations of vote buying reduced confidence in the process.
- Violence and logistical issues discouraged voter participation.

---

### Test Input 2: Technical Blog

**Input Text:**  
A smartphone is a portable electronic device that combines communication, computing, and internet access. It processes data using built-in hardware and software and supports various applications for daily tasks.

**Model Output:**
- A smartphone combines communication, computing, and internet access in one device.
- It processes and stores data using built-in hardware and software.
- Smartphones support applications for everyday personal and professional tasks.

---

## 4. Analysis

The refined prompt improves clarity by specifying the format and focus of the summary. Testing it with both news and technical texts shows that the prompt consistently produces clear, structured, and relevant summaries, demonstrating its reusability across different content types.