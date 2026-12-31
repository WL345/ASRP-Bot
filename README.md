# ASRP Bot

A custom Discord bot built for an ER:LC (Emergency Response: Liberty County) private server. It provides server-specific functionality, feedback handling, session information, and tools for managing the bot's extensions.

## Features

- **Feedback system:** Allows users to submit feedback through Discord, with formatted embeds and notifications for staff.
- **Server session information:** Provides interactive views containing information about the associated Roblox server session.
- **Extension management:** Supports loading, unloading, and reloading bot extensions without manually restarting the entire application.
- **Server-specific configuration:** Uses centralized configuration files to manage Discord server settings, channels, roles, and other integration details.
- **Interactive Discord components:** Uses embeds and interactive views to make bot functionality accessible directly through Discord.

## How it works

The bot is built around a central initialization script that handles startup and loads its extensions. Individual features are separated into their own modules, allowing functionality to be maintained and updated independently.

Configuration is handled separately from most of the bot's functionality, making it easier to adapt the application to the server it was designed for.

The project also integrates with Roblox to provide ER:LC-related server information through Discord.

## Setup

You'll need Python installed, along with the dependencies listed in `requirements.txt`.

1. Clone the repository.
2. Install the required dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Configure the bot token and server-specific settings.
4. Run `Main.py` to start the bot.

**Note:** This project was developed for a specific private Discord server. Its configuration and integrations are tailored to that environment, so additional changes may be necessary before using it elsewhere.

## Status

This is a personal project developed for an ER:LC private server. It contains custom functionality and server-specific integrations rather than being intended as a general-purpose Discord bot.
