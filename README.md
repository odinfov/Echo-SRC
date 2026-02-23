# Echo v5.0.0 - Premium Discord Bot

Echo is a feature-rich, premium Discord bot designed to provide a comprehensive suite of tools for server management, engagement, and utility. Built with **Discord.js v13**, it integrates smoothly with MongoDB and SQLite for robust data handling.

## 🚀 Features

- **🎁 Advanced Giveaway System**: Host giveaways with multiple winners, prize descriptions, and automatic ending mechanisms.
- **🎫 Interaction-based Ticket System**: Easy-to-use support ticket system using Discord buttons and modals.
- **🤖 AI Integration**: Integrated with OpenAI/OpenRouter for smart AI-powered responses in designated channels.
- **🎙️ Voice Management**: Control your voice channels with features like VC banning.
- **🎯 Utility & Moderation**:
    - **No-Prefix System**: Grant specific users the ability to use commands without prefixes.
    - **Snipe Command**: Keep track of deleted messages in your server.
    - **Reaction Roles**: Automated role assignment based on message reactions.
- **📊 Robust Logging**: Detailed webhook-based logging for bot activities and AI interactions.
- **🌐 Built-in Web Server**: Includes an Express server for health checks or hosting simple content.

## 📂 Project Structure

```text
Echo/
├── index.js                # Main entry point and event initialization
├── config.json             # Configuration for tokens, DB URIs, and admin IDs
├── commands/               # Command handlers categorized by functionality
│   ├── voice/              # Voice-related commands (VC ban, etc.)
│   └── ...                 # Other command categories
├── events/                 # Discord event listeners (messageCreate, interactionCreate, etc.)
├── models/                 # Mongoose schemas for MongoDB (Giveaways, etc.)
├── structures/             # Custom classes and client extensions (Echo.js)
├── temp/                   # Temporary file storage for AI responses
└── package.json            # Node.js dependencies and scripts
```

## 🛠️ Prerequisites

- **Node.js**: `v20.0.0` or higher recommended.
- **MongoDB**: For storing persistent data like giveaways.
- **Discord Bot Token**: From the [Discord Developer Portal](https://discord.com/developers/applications).
- **OpenAI/OpenRouter API Key**: For AI features.

## ⚙️ Setup & Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/odinfov/Echo-SRC.git
   cd Echo-SRC
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Configure the bot**:
   Open `config.json` and fill in the required fields:
   - `TOKEN`: Your Discord Bot Token.
   - `MONGO_DB`: Your MongoDB connection string.
   - `boss`, `admin`, `prem`, `np`: Add Discord User IDs for different permission levels.

4. **Environment Variables**:
   Create a `.env` file if needed for additional security (some modules use `dotenv`).

5. **Start the bot**:
   ```bash
   npm start
   ```

## 📝 Usage

- **AI Chat**: Set up an AI channel to enable GPT-powered conversations.
- **Giveaways**: Use giveaway commands to start and manage server events.
- **Tickets**: Configure the ticket system to allow users to open support cases via buttons.

## 🛡️ License

This project is licensed under the **ISC License**.

---
Developed with ❤️ by the Echo Team.
