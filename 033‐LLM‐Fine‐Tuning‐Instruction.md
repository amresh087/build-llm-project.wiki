# Instruction Fine-Tuning

Used to make the model follow instructions like ChatGPT.

Example Instructions
* Correct grammar
* Translate text
* Summarize content
* Convert active voice to passive voice
* Answer questions

# Why Instruction Fine-Tuning is Needed

Pre-trained LLMs are very good at:

* Text generation
* Next-word prediction
* Sentence completion

But they struggle with:

* Understanding instructions
* Performing task-oriented operations

# Problem with Only Pre-Training

A pre-trained model can generate text but cannot reliably perform tasks like:

* "Fix grammar in this sentence"
* "Translate this to French"
* "Summarize this paragraph"

Without instruction fine-tuning:

* The model behaves like a text generator
* Not like an intelligent assistant

# Goal of Instruction Fine-Tuning

Transform the model into:

* Personal Assistant
* Customer Support Bot
* AI Chatbot
* Domain-Specific Assistant


# 1. E-Commerce Customer Support Chatbot
Scenario

Companies like:

* Amazon
* Walmart

want AI chatbots for:

* Refund policy
* Order tracking
* Product recommendations

## Problem

A general pre-trained model:

* Does not know company policies
* Does not understand company-specific workflows

## Solution

Instruction fine-tune the model using:

* Company policies
* Refund workflows
* Return instructions


Example

User Query

          What is the refund policy?

Fine-Tuned Response

          Refunds can be initiated within 30 days of delivery.


## 2. Healthcare Assistant

Use Cases

* Appointment scheduling
* Medicine reminders
* Diabetes management

### Problem

General LLM:

* Has generic healthcare knowledge
* Lacks provider-specific rules

### Solution

Fine-tune using:

* Hospital guidelines
* Patient workflows
* Medical terminology

Example 

Instruction Dataset

Instruction fine-tuning uses:

         Instruction → Input → Output

### Example 1

Instruction

       Convert 45 km to meters

Output

         45 km = 45,000 meters

### Example 2

Instruction

           Provide synonym for bright

Output

        Radiant

### Example 3

Instruction

Remove passive voice

Input

      The song was composed by the artist.

Output

      The artist composed the song.


### Supervised Instruction Fine-Tuning

This process is also called:

       Supervised Instruction Fine-Tuning

Because:

* Input-output pairs are explicitly provided
* Model learns desired behavior using supervision

### Instruction Dataset Structure

The dataset contains:

* Instruction
* Input
* Output

Example JSON Format

        {
          "instruction": "Translate sentence into French",
          "input": "Where is the restaurant?",
          "output": "Où est le restaurant?"
        }


<img width="458" height="313" alt="Screenshot 2026-05-11 at 10 32 34 AM" src="https://github.com/user-attachments/assets/0bbbc4f6-adea-4816-9361-cb9cff626b4c" />


## Dataset Structure

Dataset contains:

1100 instruction-response pairs

### Each entry contains:

          {
            "instruction": "...",
            "input": "...",
            "output": "..."
          }

### Dataset Examples

Example with Input

          {
            "instruction": "Fix grammar",
            "input": "He go to school",
            "output": "He goes to school"
          }

Example without Input

          {
            "instruction": "What are first 10 square numbers?",
            "output": "1,4,9,16..."
          }

