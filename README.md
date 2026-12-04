# EX-03: Advanced Prompt Engineering Techniques – Designing an AI-Powered Customer Support Chatbot

## AIM
To write, test, and understand **Advanced Prompt Engineering Techniques**—specifically **Straightforward Prompts**, **Tabular Format Prompting**, **Missing Word Prompting**, and **Preceding Question Prompting**—by designing an AI-powered customer support chatbot.

---

## Scenario
You are tasked with designing an AI-powered customer support chatbot for an e-commerce electronics brand. The chatbot must assist customers in resolving issues related to:
1. **Product Troubleshooting** (e.g., device not turning on, Bluetooth pairing issues)
2. **Order Tracking** (e.g., checking shipment status, delayed deliveries)
3. **General Inquiries** (e.g., return policies, warranty coverage)

The chatbot must handle these queries efficiently while maintaining a **conversational, empathetic, and user-friendly tone**.

---

## Algorithm

### Step 1: Define Chatbot Responsibilities
Identify the three core support categories:
- Product Troubleshooting
- Order Tracking
- General Inquiries

### Step 2: Design Prompting Techniques
Create four distinct prompt templates using advanced prompt engineering techniques:
- **A. Straightforward Prompts:** Direct, clear, and unambiguous instructions specifying the chatbot's role, tone, and task.
- **B. Tabular Format Prompting:** Instructing the AI to organize responses, troubleshooting steps, or policy comparisons into a structured table for quick scanning.
- **C. Missing Word Prompting (Fill-in-the-Blank):** Providing a structured response template with placeholders (`[___]`) so the AI fills in dynamic customer details consistently.
- **D. Preceding Question Prompting:** Instructing the AI to ask clarifying questions *before* providing a final solution, ensuring accurate diagnosis.

### Step 3: Execute & Test
Run sample customer queries for each prompting technique and record the chatbot's generated responses.

### Step 4: Evaluate & Compare
Compare the techniques based on **Clarity**, **Consistency**, **User-Friendliness**, and **Best Use Case**.

---

## Implementation & Results

### 1. Straightforward Prompting
*Best for: General inquiries and quick, direct answers.*

- **Prompt Used:**
  > You are a friendly customer support chatbot for an electronics store. A customer asks: "What is your return policy for wireless headphones?" Answer clearly in under 60 words using a warm, helpful tone.

- **Chatbot Output:**
  > Hi there! We offer a hassle-free **30-day return policy** on all wireless headphones. As long as they are in their original packaging with all accessories included, you can return them for a full refund or exchange. Would you like me to help you start a return?

---

### 2. Tabular Format Prompting
*Best for: Product troubleshooting, warranty comparisons, and multi-step guides.*

- **Prompt Used:**
  > Act as a helpful tech support chatbot. A customer says: "My Bluetooth speaker won't connect to my phone." Provide a 3-step troubleshooting guide in a Markdown table with columns: `Step`, `Action`, and `Expected Result`. Keep the tone friendly.

- **Chatbot Output:**
  > I’d be happy to help you get your speaker connected! Try these quick steps:
  >
  > | Step | Action | Expected Result |
  > | :--- | :--- | :--- |
  > | **1** | Turn Bluetooth off and back on in your phone's settings. | Refreshes your phone's connection list. |
  > | **2** | Hold the speaker's Power + Bluetooth buttons for 5 seconds. | Enters pairing mode (LED flashes blue). |
  > | **3** | Select "AudioPro-Mini" from your phone's Bluetooth menu. | Speaker chimes and connects automatically. |
  >
  > Let me know if it connects after Step 3!

---

### 3. Missing Word Prompting (Fill-in-the-Blank)
*Best for: Order tracking and standardized, repeatable support messages.*

- **Prompt Used:**
  > You are an order-tracking chatbot. Fill in the blanks using the provided order data to reply to the customer politely.
  > **Order Data:** Order #4821, Status: Out for Delivery, Carrier: BlueDart, ETA: Today by 6:00 PM.
  > **Template:** "Hello! Great news—your order #[___] is currently [___] via [___]. You can expect it to arrive [___]. Thank you for shopping with us!"

- **Chatbot Output:**
  > Hello! Great news—your order **#4821** is currently **Out for Delivery** via **BlueDart**. You can expect it to arrive **Today by 6:00 PM**. Thank you for shopping with us!

---

### 4. Preceding Question Prompting
*Best for: Complex product troubleshooting where the root cause is unclear.*

- **Prompt Used:**
  > You are a customer support chatbot. A customer says: "My smartwatch isn't turning on." Before giving a solution, ask **two short clarifying questions** to diagnose the issue (e.g., battery status, physical damage) in a friendly tone.

- **Chatbot Output:**
  > Oh no, let's get your smartwatch up and running! Before we troubleshoot, could you quickly check two things for me?
  > 1. **When was the last time it was charged**, and do you see any charging icon when you place it on the dock?
  > 2. **Has the watch been dropped or exposed to water** recently?
  >
  > Once you let me know, I’ll guide you through the exact fix!

---

## Comparison Table

| Prompting Technique | Primary Strength | Tone & UX | Best Chatbot Use Case |
| :--- | :--- | :--- | :--- |
| **Straightforward** | Fast, direct, low token usage | Warm and conversational | General inquiries & FAQs |
| **Tabular Format** | High scannability & structure | Clean and organized | Multi-step troubleshooting & comparisons |
| **Missing Word** | 100% format consistency | Predictable and polite | Order tracking & automated status alerts |
| **Preceding Question** | Prevents wrong solutions | Interactive and empathetic | Complex diagnostics & vague user issues |

---

## Final Result
All four advanced prompt engineering techniques were successfully implemented and tested for an AI-powered customer support chatbot:
- **Straightforward Prompting** handled general policy questions cleanly and conversationally.
- **Tabular Format Prompting** improved readability for step-by-step product troubleshooting.
- **Missing Word Prompting** ensured strict consistency when injecting live order-tracking data.
- **Preceding Question Prompting** made the chatbot interactive by gathering necessary context before offering a fix.

Combining these techniques allows a single customer support chatbot to adapt dynamically to different query types while maintaining a helpful, user-friendly experience.
