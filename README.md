# DevTechnoz Business Assistant Chatbot
> **Update:** Groq retired the Llama 3.3 70B model on 16 August 2026, so this notebook no longer runs as is.
> A rebuilt version that works for any business, in English, Roman Urdu and Urdu, is now live on Agensi:
> [Business Chatbot Builder](https://www.agensi.io/skills/business-chatbot-builder)

## About This Project

This is a business chatbot I built for DevTechnoz during my internship there. The task was to pick any business and create a basic chatbot for it — I went with DevTechnoz itself since it made the most sense to work with a company I actually know the details of.

The chatbot answers common questions people might have about DevTechnoz — what services they offer, how to reach them, where they're based — and does a few extra things on top of that, like handling both English and Roman Urdu, picking up leads from the conversation, and keeping basic usage stats.

## Features

**Company Q&A**
The bot only answers based on real DevTechnoz information (services, contact details, location) that I provided through the system prompt. It doesn't make things up.

**English and Roman Urdu**
There's a language dropdown in the interface. Whichever one the user picks, the bot sticks to that language for the whole response instead of mixing the two.

**FAQ Shortcuts**
A few common questions are set up as clickable examples in the chat window, so users don't have to type everything out.

**Lead Collection**
If someone shares their email or phone number while chatting — usually because they're interested in a service — the bot picks that up automatically and saves it to a CSV file for the team to follow up on later.

**Basic Analytics**
The notebook keeps track of how many conversations happened, which questions came up most often, and how long the bot takes to respond on average. You can view all of this by running one function.

**Stays On Topic**
If someone asks something completely unrelated to DevTechnoz, the bot lets them know that's outside what it can help with instead of trying to answer anyway.

## Tech Stack

- **Model:** Llama 3.3 70B, accessed through the Groq API
- **Environment:** Google Colab
- **Interface:** Gradio
- **Other:** Python (regex for detecting contact info, CSV for saving leads)

## How It Works

When a user sends a message, it goes to the model along with a system prompt containing all the DevTechnoz information and behavior rules. The model generates a response based on that. At the same time, the message is checked for contact info (to save as a lead) and logged for analytics before the reply is shown back to the user.

## Running the Notebook

1. Open it in Google Colab
2. Run all the cells in order
3. When it asks for an API key, paste in a Groq API key (free, from console.groq.com)
4. Once the last cell finishes running, a chat window will appear with a link you can open and test

## Example

**English**
User: What services do you offer?
Bot: DevTechnoz offers website development, mobile app development, business automation, UI/UX design, digital marketing, and graphic design.

**Roman Urdu**
User: Aap kya services dete hain?
Bot: DevTechnoz website development, mobile app development aur business automation jaisi services deta hai.

## What Could Be Improved

The lead data is currently just saved to a CSV file inside Colab, which isn't ideal long-term — a proper database would make more sense for actual use. The analytics are also just printed as text right now; a simple dashboard would present that information better.

---
**Tuba Habib**
BS Computer Science — The Islamia University of Bahawalpur
Internship Project, DevTechnoz
