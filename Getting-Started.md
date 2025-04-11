# 🚀 Getting Started with ReadCheck AI

Welcome to the setup guide for **ReadCheck AI**, our AI-powered fact-checking Chrome extension.

---

## 🧱 Prerequisites

Before you begin, make sure you have the following installed:

- [Node.js](https://nodejs.org/) (v18 or later)
- [npm](https://www.npmjs.com/)
- [Python](https://www.python.org/) (3.10+)
- [Git](https://git-scm.com/)
- [Google Chrome](https://www.google.com/chrome/)

---

## 📦 Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/readcheck-ai/readcheck-extension.git
cd readcheck-extension
2. Install Frontend Dependencies
bash
Copier
Modifier
cd extension
npm install
3. Set Up Backend
Follow the Backend Setup Guide for full instructions on configuring the Flask API and AI pipeline.

📝 Note: The backend runs on http://localhost:5000 by default.

⚙️ Running Locally
1. Build the Extension
bash
Copier
Modifier
npm run build
This will generate the Chrome extension files in the dist/ directory.

2. Load the Extension in Chrome
Open chrome://extensions/

Enable Developer Mode

Click Load unpacked

Select the extension/dist folder

3. Start the Backend Server
From the backend root directory:

bash
Copier
Modifier
python app.py
🧪 Environment Variables
Create a .env file in the backend root:

env
Copier
Modifier
OPENAI_API_KEY=your_openai_key_here
EXTENSION_ENV=development
SERPAPI_KEY=your_serpapi_key_here
Never commit your .env file to GitHub!

✅ You're Ready!
Once the extension is loaded and the backend is running, open any webpage and try running ReadCheck AI from the popup or context menu.

Need help? Open an issue on GitHub or ask in the team chat.