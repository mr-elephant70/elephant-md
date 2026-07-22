<div align="center">
  <img src="utils/bot_image.jpg" alt="Bot Logo" width="200" height="200">
  
  # 🤖 ELEPHANT-MD
  
  ### A Powerful WhatsApp Multi-Device Bot with Session ID Authentication
  
  [![Node.js Version](https://img.shields.io/badge/Node.js-18.x%2B-339933?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
  [![Baileys](https://img.shields.io/badge/Baileys-Multi--Device-25D366?style=flat-square&logo=whatsapp&logoColor=white)](https://github.com/WhiskeySockets/Baileys)
  [![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=flat-square)](LICENSE)
  [![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square)](http://makeapullrequest.com)
  [![GitHub stars](https://img.shields.io/github/stars/yourusername/yourrepo?style=flat-square)](https://github.com/yourusername/yourrepo/stargazers)
  [![GitHub forks](https://img.shields.io/github/forks/yourusername/yourrepo?style=flat-square)](https://github.com/yourusername/yourrepo/network)
  
  [![Deploy on Katabump](https://img.shields.io/badge/Deploy%20on-Katabump-FF6B00?style=for-the-badge&logo=katabump&logoColor=white)](https://dashboard.katabump.com)
  [![Deploy on Heroku](https://img.shields.io/badge/Deploy%20on-Heroku-430098?style=for-the-badge&logo=heroku&logoColor=white)](https://heroku.com)
  [![Deploy on Railway](https://img.shields.io/badge/Deploy%20on-Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)](https://railway.app)
  
  <a href="https://t.me/iconxmd">
    <img src="https://img.shields.io/badge/Join%20Telegram-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  </a>
  <a href="https://whatsapp.com/channel/">
    <img src="https://img.shields.io/badge/Join%20WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp">
  </a>
  <a href="https://youtube.com/yourchannel">
    <img src="https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="YouTube">
  </a>
</div>

---

## 📋 Table of Contents

- [📖 Overview](#-overview)
- [✨ Features](#-features)
- [🚀 Quick Start](#-quick-start)
- [🔐 Session ID Setup](#-session-id-setup)
  - [Method 1: Web Pairing Dashboard (Recommended)](#method-1-web-pairing-dashboard-recommended)
- [⚙️ Installation](#️-installation)
- [🏃 Running the Bot](#-running-the-bot)
- [☁️ Deployment](#️-deployment)
- [📂 Project Structure](#-project-structure)
- [🎮 Commands](#-commands)
- [🔧 Configuration](#-configuration)
- [🤝 Contributing](#-contributing)
- [📄 License](#-license)
- [⚠️ Disclaimer](#-disclaimer)
- [🙏 Credits](#-credits)

---

## 📖 Overview

**ELEPHANT-MD** is a feature-rich WhatsApp bot built on the **Baileys Multi-Device (MD)** library. It provides a seamless way to automate WhatsApp interactions, manage groups, download media, and integrate AI-powered features—all while maintaining a lightweight footprint.

The bot uses **Session ID authentication**, allowing you to pair once and maintain a persistent connection without repeatedly scanning QR codes. This makes it ideal for deployment on cloud platforms, VPS, or panels where terminal access is limited.

---

## ✨ Features

### 🤖 **Core Features**
- **Session ID Authentication** – Pair once, use forever. No more QR scanning on every restart.
- **Multi-Device Support** – Works with WhatsApp's MD protocol.
- **Lightweight & Fast** – Optimized for low memory usage.
- **Modular Architecture** – Easy to add or remove features.

### 🎯 **Utility Commands**
- `.menu` – Interactive command list
- `.ping` – Response time check
- `.alive` – Bot status check
- `.owner` – Show owner information
- `.clear` – Clear group chat

### 🎨 **Media Tools**
- `.sticker` – Convert images/videos to stickers
- `.take` – Customize sticker pack name
- `.emojimix` – Mix emojis into stickers
- `.attp` – Animated text to sticker
- `.removebg` – Remove image background
- `.remini` – Enhance image quality

### 📥 **Media Downloaders**
- `.play` / `.song` – YouTube audio
- `.video` – YouTube video
- `.instagram` / `.ig` – Instagram media
- `.fb` / `.facebook` – Facebook videos
- `.tt` / `.tiktok` – TikTok media
- `.spotify` – Spotify tracks
- `.twitter` – Twitter/X media

### 👥 **Group Management**
- `.tagall` – Mention all group members
- `.hidetag` – Silent tag all members
- `.promote` – Promote member to admin
- `.demote` – Demote admin
- `.kick` – Remove member
- `.mute` – Mute group
- `.unmute` – Unmute group
- `.antilink` – Anti-link protection
- `.antitag` – Anti-tag protection
- `.welcome` – Welcome messages
- `.goodbye` – Goodbye messages

### 🧠 **AI & Automation**
- `.ai` / `.gpt` – AI chatbot (Gemini/OpenAI)
- `.imagine` – AI image generation
- `.chatbot` – Enable/disable chatbot in groups
- `.autoread` – Auto-read messages
- `.autotyping` – Auto-typing indicator
- `.autoreact` – Auto-reactions to messages

### 🎮 **Games**
- `.tictactoe` – Tic Tac Toe
- `.trivia` – Trivia quiz
- `.hangman` – Hangman game
- `.bomb` – Bomb game

### 🎉 **Fun**
- `.joke` – Random joke
- `.quote` – Inspirational quote
- `.fact` – Random fact
- `.compliment` – Compliment someone
- `.insult` – Insult someone
- `.8ball` – Magic 8-ball
- `.truth` – Truth or dare (truth)
- `.dare` – Truth or dare (dare)
- `.meme` – Random meme
- `.ship` – Ship two people

### 🔧 **Owner Utilities**
- `.restart` – Restart the bot
- `.update` – Update from repository
- `.mode` – Switch public/private mode
- `.cleartmp` – Clear temporary files
- `.clearsession` – Reset session
- `.sudo` – Manage sudo users

---

## 🚀 Quick Start

### Prerequisites

| Requirement | Version |
|------------|---------|
| Node.js | 16.x or higher |
| npm | 7.x or higher |
| Git | Latest |
| WhatsApp Account | Active |

### One-Line Setup

```bash
git clone https://github.com/yourusername/yourrepo.git && cd yourrepo && npm install
```

---

🔐 Session ID Setup

⚠️ IMPORTANT: You need a Session ID to run the bot. Choose one of the methods below.

Method 1: Web Pairing Dashboard (Recommended)

This is the simplest and most reliable method. No terminal or QR scanning required.

<div align="center">
  <a href="http://elephant-md.onrender.com">
    <img src="https://img.shields.io/badge/🔐%20Generate%20Session%20ID-Click%20Here-blueviolet?style=for-the-badge&font-size=20" alt="Generate Session ID">
  </a>
</div>

Step-by-Step Guide:

Step 1: Access the Pairing Dashboard

· Click the button above or open this URL in your browser:
  ```
  http://elephant-md.onrender.com
  ```

Step 2: Enter Your WhatsApp Number

· Type your phone number with country code
· Format: Country Code + Number (e.g., 1234567890 for US)
· ⚠️ Do NOT include: the + sign, spaces, or special characters
· ✅ Correct: 1234567890
· ❌ Wrong: +1 234 567 890 or 123-456-7890

Step 3: Click "Generate Session"

· The dashboard will display a QR code or pairing code
· Choose the method you prefer

Step 4: Link Your WhatsApp

· Open WhatsApp on your phone
· Go to Settings → Linked Devices → Link a Device
· Scan the QR code or enter the pairing code shown

Step 5: Copy Your Session ID

· After successful pairing, the dashboard will display your Session ID
· It will look like this:
  ```
  ElephantMD!H4sIAAAAAAAA...
  ```
· Click the "Copy" button to copy the entire string

Step 6: Configure Your Bot

Option A: Using config.js

```javascript
// config.js
module.exports = {
    SESSION_ID: 'ElephantMD!H4sIAAAAAAAA...',  // Paste your session here
    // ... other configurations
};
```

Option B: Using Environment Variable

```bash
# Linux/macOS
export SESSION_ID="BOTNAME!H4sIAAAAAAAA..."

# Windows (PowerShell)
$env:SESSION_ID="BOTNAME!H4sIAAAAAAAA..."

# Windows (CMD)
set SESSION_ID=ElephantMD!H4sIAAAAAAAA...
```

Option C: Using .env File

```env
# .env
SESSION_ID=ElephantMD!H4sIAAAAAAAA...
```

---


🔐 Session ID Troubleshooting

Issue Solution
Dashboard not loading Check internet connection or try a different browser
Invalid phone number Ensure you included the country code (e.g., 1 for US, 44 for UK)
"Link failed" error Make sure WhatsApp is open on your phone
Session ID not generating Wait a few seconds; it may take time to generate
Bot says "Invalid Session" Your Session ID may have expired or been revoked. Generate a new one
Multiple devices issue Only one device can use a session. Disconnect other linked devices

---

⚙️ Installation

Step 1: Fork the Repository

<div align="center">
  <a href="https://github.com/yourusername/yourrepo/fork">
    <img src="https://img.shields.io/badge/Fork%20Repository-181717?style=for-the-badge&logo=github&logoColor=white" alt="Fork">
  </a>
</div>

Step 2: Clone Your Fork

```bash
git clone https://github.com/yourusername/yourrepo.git
cd yourrepo
```

Step 3: Install Dependencies

```bash
npm install --production
```

Use npm install for development (includes dev dependencies)

Step 4: Configure

```bash
cp config.example.js config.js
```

Edit config.js with your settings:

```javascript
module.exports = {
    // Bot Identity
    botName: 'YourBotName',
    ownerName: 'Your Name',
    ownerNumber: ['1234567890'],
    
    // Session - PASTE YOUR SESSION ID HERE
    SESSION_ID: 'BOTNAME!H4sIAAAAAAAA...', // Get from http://elephant-md.onrender.com
    sessionName: 'session',
    
    // Features
    prefix: '.',
    autoRead: true,
    autoTyping: false,
    selfMode: false,
    chatbot: true,
    autoReact: true,
    welcome: true,
    goodbye: true,
    
    // APIs (optional)
    geminiApiKey: '', // Get from https://ai.google.dev/
    openaiApiKey: '', // Get from https://platform.openai.com/
};
```

Step 5: Start the Bot

```bash
npm start
```

---

🏃 Running the Bot

Development Mode

```bash
npm run dev
```

Production Mode

```bash
# Using PM2 (recommended)
npm install -g pm2
pm2 start index.js --name "whatsapp-bot"
pm2 logs whatsapp-bot
pm2 save
pm2 startup

# Using Node.js directly
node index.js

# Using nodemon (auto-restart on changes)
npm install -g nodemon
nodemon index.js
```

With Environment Variables

```bash
# Linux/macOS
SESSION_ID="ElephantMD!H4sI..." npm start

# Windows PowerShell
$env:SESSION_ID="ElephantMD!H4sI..."; npm start

# Windows CMD
set SESSION_ID=ElephantMD!H4sI... && npm start
```

---

☁️ Deployment

Deploy on Katabump (Panel)

<div align="center">
  <a href="https://dashboard.katabump.com">
    <img src="https://img.shields.io/badge/Deploy%20on-Katabump-FF6B00?style=for-the-badge&logo=katabump&logoColor=white" alt="Katabump">
  </a>
</div>

1. Upload your repository to Katabump
2. Set SESSION_ID in environment variables
3. Start the bot from the panel

Deploy on Heroku

https://www.herokucdn.com/deploy/button.svg

1. Click the deploy button
2. Enter your SESSION_ID in the environment variables
3. Click "Deploy"

Deploy on Railway

https://railway.app/button.svg

1. Click the deploy button
2. Add SESSION_ID to environment variables
3. Deploy

Deploy on Render

https://render.com/images/deploy-to-render-button.svg

Deploy on VPS

```bash
# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs git

# Clone and setup
git clone https://github.com/yourusername/yourrepo.git
cd yourrepo
npm install --production

# Install PM2
npm install -g pm2

# Start bot
pm2 start index.js --name "whatsapp-bot"
pm2 save
pm2 startup

# Set session in environment
echo 'export SESSION_ID="BOTNAME!H4sI..."' >> ~/.bashrc
source ~/.bashrc
```

---

📂 Project Structure

```
├── 📁 commands/              # All bot commands
│   ├── 📁 admin/            # Admin-only commands
│   ├── 📁 fun/              # Fun & games
│   ├── 📁 group/            # Group management
│   ├── 📁 media/            # Media downloaders
│   ├── 📁 owner/            # Owner-only commands
│   └── 📁 utility/          # Utility commands
├── 📁 data/                 # Database files (JSON)
│   ├── bans.json            # Banned users
│   ├── warnings.json        # Warning records
│   └── groups.json          # Group settings
├── 📁 lib/                  # Helper libraries
│   ├── myfunc.js            # Utility functions
│   ├── isAdmin.js           # Admin checks
│   └── isBanned.js          # Ban checks
├── 📁 session/              # Session files (auto-generated)
├── 📁 temp/                 # Temporary media files
├── 📁 utils/                # Utilities
│   ├── economy.js           # Economy system
│   ├── groupstats.js        # Group statistics
│   └── tempManager.js       # Temp file manager
├── 📄 config.js             # Configuration
├── 📄 index.js              # Main entry point
├── 📄 handler.js            # Message handler
├── 📄 database.js           # Database operations
├── 📄 package.json          # Dependencies
└── 📄 README.md             # Documentation
```

---

🎮 Commands

<details>
<summary><b>📊 Click to expand full command list</b></summary>

Utility Commands

Command Alias Description
.menu .help Show all commands
.ping - Check bot response time
.alive - Check bot status
.owner - Show owner info
.clear - Clear group chat
.jid - Get chat JID
.settings - View bot settings

Media Commands

Command Alias Description
.sticker .s Create sticker
.take .steal Customize sticker pack
.emojimix .emix Mix emojis
.attp - Animated text sticker
.removebg .rmbg Remove background
.remini .enhance Enhance image
.crop - Crop sticker

Downloader Commands

Command Alias Description
.play .song, .mp3 YouTube audio
.video .ytmp4 YouTube video
.instagram .ig, .insta Instagram media
.facebook .fb Facebook video
.tiktok .tt TikTok media
.spotify - Spotify track
.twitter - Twitter/X media

Group Management

Command Alias Description
.tagall - Mention all
.hidetag - Silent tag all
.promote - Promote to admin
.demote - Demote admin
.kick - Remove member
.mute - Mute group
.unmute - Unmute group
.antilink - Anti-link protection
.antitag - Anti-tag protection
.welcome - Welcome messages
.goodbye - Goodbye messages
.staff .admins List admins

AI & Automation

Command Alias Description
.ai .gpt, .gemini AI chat
.imagine .dalle, .flux AI image generation
.chatbot - Toggle chatbot
.autoread - Auto-read messages
.autotyping - Auto-typing indicator
.autoreact - Auto-reactions

Games

Command Alias Description
.tictactoe .ttt Tic Tac Toe
.trivia - Trivia quiz
.hangman - Hangman game
.bomb - Bomb game

Fun Commands

Command Alias Description
.joke - Random joke
.quote - Inspirational quote
.fact - Random fact
.compliment - Compliment
.insult - Insult
.8ball - Magic 8-ball
.truth - Truth question
.dare - Dare challenge
.meme - Random meme
.ship - Ship people

Owner Commands

Command Alias Description
.restart - Restart bot
.update - Update bot
.mode - Toggle public/private
.cleartmp - Clear temp files
.clearsession - Reset session
.sudo - Manage sudo users
.setpp - Set profile picture

</details>

---

🔧 Configuration

Environment Variables

Variable Description Default
SESSION_ID Your session string ''
Elephant-MD Bot display name 'Bot'
OWNER_NUMBER "263782313021''
PREFIX Command prefix '.'
AUTO_READ Auto-read messages true
AUTO_TYPING Auto-typing indicator false
SELF_MODE Only owner can use false
GEMINI_API_KEY Google Gemini API key ''
OPENAI_API_KEY OpenAI API key ''

config.js Options

```javascript
module.exports = {
    // Bot Identity
    botName: 'MyBot',
    ownerName: 'Your Name',
    ownerNumber: ['1234567890'],
    
    // Session - PASTE YOUR SESSION ID HERE
    SESSION_ID: '', // Get from http://elephant-md.onrender.com
    sessionName: 'session',
    
    // Features
    prefix: '.',
    autoRead: true,
    autoTyping: false,
    selfMode: false,
    chatbot: true,
    autoReact: true,
    welcome: true,
    goodbye: true,
    
    // Security
    maxWarnings: 3,
    banDuration: 86400000, // 24 hours in ms
    
    // APIs
    geminiApiKey: '', // https://ai.google.dev/
    openaiApiKey: '', // https://platform.openai.com/
    
    // Channels
    channelJid: '120363426745883545@newsletter',
    channelName: 'ICON-X MD',
};
```

---

🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch:
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. Commit your changes:
   ```bash
   git commit -m 'Add amazing feature'
   ```
4. Push to your fork:
   ```bash
   git push origin feature/amazing-feature
   ```
5. Open a Pull Request

Code Style

· Use 2-space indentation
· Follow ESLint configuration
· Write meaningful commit messages
· Add comments for complex logic

---

📄 License

This project is licensed under the Apache License 2.0 – see the LICENSE file for details.

Attribution Requirements

You must:

· Give proper credit to the original author
· Include the copyright notice
· State what changes you made
· Include the original license

```html
<!-- Required credit format -->
Bot Name: ELEPHANT-MD
Powered by: MR ELEPHANT
Based on:ELEPHANT-MD
```

---

⚠️ Disclaimer

IMPORTANT: READ CAREFULLY

· This bot is NOT affiliated with, endorsed by, or connected to WhatsApp Inc.
· This is unofficial, third-party software.
· Using this bot may violate WhatsApp's Terms of Service.
· Your WhatsApp account could be banned for using this bot.
· You are solely responsible for how you use this bot.

Acceptable Use

· ✅ Personal automation
· ✅ Group management
· ✅ Educational purposes

Prohibited Use

· ❌ Spamming or bulk messaging
· ❌ Harassment or abuse
· ❌ Illegal activities
· ❌ Violating WhatsApp's ToS
· ❌ Commercial use without permission

---

🙏 Credits

Development Team

Role Name
Lead Developer Mr Elephant
Original Author Mr Elephant
Contributors Full List

Libraries & APIs

· Baileys – WhatsApp Multi-Device library (MIT)
· Google Gemini – AI chat capabilities
· OpenAI – AI chat and image generation
· yt-dlp – Media downloading

Special Thanks

· WhiskeySockets for maintaining Baileys
· The open-source WhatsApp bot community
· All contributors and supporters

---

📊 Project Stats

<div align="center">

https://img.shields.io/github/stars/yourusername/yourrepo?style=social
https://img.shields.io/github/forks/yourusername/yourrepo?style=social
https://img.shields.io/github/issues/yourusername/yourrepo
https://img.shields.io/github/issues-pr/yourusername/yourrepo
https://img.shields.io/github/last-commit/yourusername/yourrepo
https://img.shields.io/github/languages/code-size/yourusername/yourrepo

</div>

---

<div align="center">

💖 If you found this project helpful, please consider:

⭐ Starring the repository
🍴 Forking to create your own version
🔄 Sharing with others
🤝 Contributing to improve the project

---

Made with ❤️ by Mr Elephant

</div>
```
