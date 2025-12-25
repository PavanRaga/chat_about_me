---
title: chat_about_me
app_file: app.py
sdk: gradio
sdk_version: 6.2.0
---
# Chat About Me
An AI-powered personal agent that captures my professional profile and expertise. Lightweight and framework-free—built with OpenAI, Huggingface, and Gradio. It also uses Pushover to notify me when the agent can’t answer a question or when someone requests direct contact.

# Setup:
1. `uv sync`
2. `uv tool install 'huggingface_hub[cli]'`
3. `hf auth login --token YOUR_TOKEN_HERE`
4. `hf auth whoami`

# .env setup
1. `HF_TOKEN=hf_xxx`
2. `OPENAI_API_KEY=sk-xxx`
3. `PUSHOVER_USER`=your_pushover_user_key
4. `PUSHOVER_TOKEN`=your_pushover_token

# huggingface space deployment:
1. `uv run gradio deploy`