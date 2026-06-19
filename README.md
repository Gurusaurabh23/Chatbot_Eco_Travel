# Eco Travel Advisor – Rasa + OpenAI Chatbot
📌 Project Overview

The Eco Travel Advisor is an intelligent conversational AI chatbot built using the Rasa framework and enhanced with OpenAI’s GPT model via custom actions.

It helps users plan eco-friendly and sustainable travel experiences by recommending destinations, estimating carbon footprint, and suggesting green travel options.

This project demonstrates how Rasa (NLU + Dialogue Management) can be integrated with Large Language Models (LLMs) to build production-style conversational AI systems.

🚀 Key Features
🌍 Eco-friendly travel recommendations
🌿 Sustainable destination suggestions
🧠 AI-powered responses using OpenAI GPT
🤖 Intent classification using Rasa NLU
⚙️ Custom actions with Rasa SDK
💬 REST API chatbot integration
🎨 Simple Gradio frontend UI (optional)
🔄 Hybrid architecture (Rasa + LLM fallback)
🏗️ System Architecture
User
  ↓
Gradio UI / REST API
  ↓
Rasa Server (NLU + Dialogue Manager)
  ↓
Action Server (rasa-sdk)
  ↓
OpenAI API (GPT model)
  ↓
Response returned to user
🧠 Tech Stack
Python 3.10+
Rasa 3.6.x
Rasa SDK
OpenAI API
Flask-like REST webhook (Rasa REST channel)
Gradio (Frontend UI)
Google Colab (Development environment)
