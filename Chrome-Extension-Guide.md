# 🧩 Chrome Extension Guide

### Structure
- `popup.html`: UI for manual input
- `content.js`: Injects logic into the webpage
- `background.js`: Handles events and messaging

### Tips
- Use `chrome.runtime.sendMessage` to communicate
- Use `MutationObserver` to detect dynamic content
