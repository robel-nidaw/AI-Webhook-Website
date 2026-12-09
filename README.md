
# My AI Assistant

A chatbot website connected to an n8n AI Agent using a Webhook API.

## Features

- AI-powered chat using n8n
- Conversation memory using session IDs
- Multiple saved conversations
- Chat history stored in browser localStorage
- New Chat functionality
- Mobile responsive design
- Enter key to send messages

## Technologies

- HTML
- CSS
- JavaScript
- n8n
- Google Gemini

## Setup

1. Clone or download this repository.
2. Create a `config.js` file.
3. Add your n8n webhook URL:

```javascript
window.APP_CONFIG = {
    WEBHOOK_URL: "YOUR_WEBHOOK_URL"
};
```

4. Open `index.html` using VS Code Live Server.

## Note

Chat history is stored locally in the browser.
