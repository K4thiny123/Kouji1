# Kaibigan Chatbot

Public AI chatbot website powered by Claude. Streams replies, renders markdown and code, and limits usage to protect your API budget.

## Files

```
ai-chatbot-site/
├── server.js          Backend: API proxy, rate limit, daily cap, streaming
├── public/index.html  Frontend: the chat page
├── package.json       Start script and Node version
├── render.yaml        Render settings (deploy blueprint)
├── .env.example       List of settings, no real key
└── .gitignore         Keeps .env and node_modules out of GitHub
```

## 1. Test on your computer first

1. Install Node.js 18 or newer from nodejs.org.
2. Open a terminal in this folder.
3. Run:
   - Mac or Linux: `ANTHROPIC_API_KEY=sk-ant-... npm start`
   - Windows PowerShell: `$env:ANTHROPIC_API_KEY="sk-ant-..."; npm start`
4. Open `http://localhost:3000` and send a test message.

## 2. Put the code on GitHub

1. Create a new repository on github.com. Keep it private for now.
2. Upload every file in this folder, or run:
   ```
   git init
   git add .
   git commit -m "Initial chatbot"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/kaibigan-chatbot.git
   git push -u origin main
   ```
3. Check that `.env` is not in the repository. The `.gitignore` already blocks it.

## 3. Deploy on Render

1. Create an account at render.com and connect your GitHub.
2. Click **New +** then **Blueprint**, and choose your repository. Render reads `render.yaml` automatically.
3. When asked for `ANTHROPIC_API_KEY`, paste your key. It is stored only in Render.
4. Click **Apply**. The first build takes a few minutes.
5. When it shows **Live**, open the `.onrender.com` link. That is your website.

Render gives you HTTPS automatically.

## Changing settings later

- **Bot personality:** set `SYSTEM_PROMPT` in the Render dashboard under Environment.
- **Cheaper replies:** set `CLAUDE_MODEL` to `claude-haiku-5-5`.
- **Stricter limits:** lower `DAILY_LIMIT` or `RATE_LIMIT_PER_IP`.

Every change to an environment variable restarts the service.

## Before going public

- Add a privacy notice, since visitor messages go to Anthropic.
- Set a monthly spending limit in your Anthropic console.
- Watch for abuse in the Render logs. If bots start hitting it, add Cloudflare Turnstile (CAPTCHA).
- Free Render services sleep after inactivity, so the first visit may be slow. Upgrade the plan if that matters.
