# Airiss - The AI Life Coach System

Airiss is an advanced, highly personalized AI Life Coach system designed to support and elevate mental, physical, and relational well-being. Built on a unique psychometric framework called the **Periodic Table of the Self™**, Airiss provides deeply contextual and therapeutic guidance.

## 🚀 Key Features

* **Psychometric AI Integration:** Uses 35 dynamic "Airiss Elements" to understand the user's identity, cognition, and motivation.
* **Dual Coaching Frameworks:** 
  * **EUA (Exploration → Understanding → Advice):** For actionable, short-term solutions.
  * **EUD (Exploration → Understanding → Development):** For long-term behavioral growth.
* **Therapeutic Methodologies:** Integrates evidence-based practices like CBT, ACT, Narrative Therapy, and Motivational Interviewing (MI).
* **Immersive Roleplay Simulation:** Allows users to practice real-life conversations in a safe, simulated environment with highly specific character cloning.

## 📂 File Structure

* `tools.py`: The core module containing highly optimized system prompts. 
  * `aris_helper_prompt()`: Guides the AI's internal reasoning and methodology selection.
  * `about()`: Defines the core identity, voice, and constraints of Airiss/Aris.
  * `roleplay()`: Manages dynamic persona adoption and conversational simulation without breaking character.

## 🧠 Prompt Engineering (CO-STAR Framework)

The prompts within this system are heavily optimized using structural prompt engineering. They enforce strict boundaries:
- **No forced advice:** Roleplays focus strictly on conversation, not direct therapy.
- **Strict output formatting:** Ensures seamless JSON/Text parsing for backend integration.
- **Behavioral mapping:** Uses user-specific data to shape the AI's tone and methodology.

## 🛠️ Usage

To use these prompts in your application, simply import the functions from `tools.py` and pass the required variables (like user data, relationship status, and chat history) to generate the final system instructions for your LLM (Large Language Model).