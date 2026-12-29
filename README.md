# BrightChat AI

A clean, responsive AI chatbot starter built with **Node.js**, **Express**, and the **OpenAI Responses API**.

## Features

- Responsive chat interface
- AI replies through the OpenAI API
- Multi-turn conversation context
- Suggested starter prompts
- New chat / clear chat controls
- API key stays on the server (never put it in frontend code)

## Requirements

- Node.js 18+
- An OpenAI API key with API billing configured

> ChatGPT subscriptions and API usage are separate. API requests may incur charges.

## Run locally

1. Download and unzip this repository.
2. Open the project folder in a terminal.
3. Install dependencies:

   ```bash
   npm install
   ```

4. Copy `.env.example` to a new file named `.env`.
5. Open `.env` and add your API key:

   ```env
   OPENAI_API_KEY=your_real_api_key
   OPENAI_MODEL=gpt-5.5
   PORT=3000
   ```

6. Start the app:

   ```bash
   npm start
   ```

7. Open http://localhost:3000 in your browser.

## Add it to GitHub

1. Create a new **public** or **private** repository on GitHub named `brightchat-ai`.
2. Do not add a README or `.gitignore` from GitHub if you are uploading this folder as-is.
3. In your terminal, from this project folder, run:

   ```bash
   git init
   git add .
   git commit -m "Create BrightChat AI starter"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/brightchat-ai.git
   git push -u origin main
   ```

Replace `YOUR-USERNAME` with your GitHub username.

## Customize

- Change the app name and welcome text in `public/index.html`.
- Change colors and layout in `public/styles.css`.
- Change the assistant's behavior in the `instructions` field in `server.js`.
- Choose a different API model with `OPENAI_MODEL` in `.env`.

## Security notes

- Never commit `.env` or share your API key.
- `.gitignore` excludes `.env` and `node_modules`.
- For a public deployment, add rate limiting, abuse protection, and usage limits before sharing it widely.
- This starter keeps conversation history in the browser memory only; refreshing the page clears it.

## License

MIT
