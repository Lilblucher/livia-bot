# livia-bot
whatsapp bot
# Livia

A WhatsApp support bot built to handle customer queries for a VPN service, developed as part of Project Octavian.

## Overview

Livia connects to WhatsApp and responds to customer messages automatically, using intent classification to understand what a user is asking and respond appropriately. It was built to reduce manual support load for VPN customers reaching out over WhatsApp.

## Tech Stack

- **Bot/Messaging:** Node.js, whatsapp-web.js
- **Intent Classification:** Python, TF-IDF based classifier
- **Data:** JSON-based intents dataset

## How It Works

1. `whatsapp_bot.js` connects to WhatsApp using whatsapp-web.js and listens for incoming messages.
2. Incoming messages are passed to a Python-based intent classifier trained with TF-IDF (`train_brain.py`) against a labeled set of intents (`intents.json`).
3. Based on the predicted intent, Livia responds with the appropriate reply, handling common VPN support questions without human intervention.

## Project Structure

- `whatsapp_bot.js` — Main bot entry point, handles WhatsApp connection and messaging
- `train_brain.py` — Trains the TF-IDF intent classification model
- `intents.json` — Dataset of intents and example phrases used for training
- `package.json` — Node.js dependencies

## Status

Livia is part of an ongoing effort to automate customer support for VPN services, built and maintained alongside other developer tooling projects.

## Author

Built and maintained by Clive Moono, a BSc Information Technology student and developer based in Zambia.

- GitHub: [github.com/Lilblucher](https://github.com/Lilblucher)
