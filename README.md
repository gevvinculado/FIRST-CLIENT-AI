# First Client AI — Render-ready Claude build

This version keeps the existing website interface and tools, and replaces the Netlify Function with a Node.js/Express backend.

## What is included

- Existing responsive website interface and tools.
- Claude-powered career assessment, professional summary, portfolio content, interview practice, outreach, and service-offer tools.
- Job-description matcher and opportunity tracker.
- Server-side Claude API integration at `/api/claude`.
- Basic in-memory per-IP request throttling.
- Environment-variable configuration. The browser never receives the Anthropic API key.

## Important security steps

1. The API key previously shared in a chat should be revoked in the Anthropic Console.
2. Create a replacement key and keep it private.
3. Never paste the key into `script.js`, `index.html`, GitHub, screenshots, or this README.
4. Add the key only in Render's Environment settings.
5. API usage is billed separately from Claude chat subscriptions. Check Anthropic Console billing and set a usage limit before testing.

## Deploy on Render

1. Extract this ZIP.
2. Create a **private** GitHub repository.
3. Upload the **contents** of the `first-client-ai-claude-connected` folder to the repository root. `index.html`, `script.js`, `styles.css`, `server.js`, and `package.json` should be at the top level.
4. In Render, choose **New + → Web Service**.
5. Connect GitHub and select this repository.
6. Configure:
   - Runtime: `Node`
   - Build command: `npm install`
   - Start command: `npm start`
   - Instance type: choose an available plan appropriate for testing.
7. In the Render service's **Environment** section, add:
   - Key: `ANTHROPIC_API_KEY`
     Value: your newly generated Anthropic API key
   - Key: `ANTHROPIC_MODEL`
     Value: an exact model ID currently available to your Anthropic API account
8. Save the environment variables and deploy.
9. Open the Render URL. Test the Career Assessment and each Claude-powered tool.

Render documentation: https://render.com/docs/web-services

## Local test (optional)

Requires Node.js 20 or newer.

```bash
npm install
```

Create a local `.env` file using `.env.example` as a guide, then use a local environment-variable loader or set the variables in your terminal. Do not commit `.env`.

```bash
npm start
```

Open http://localhost:3000.

## Notes and limitations

- The opportunity tracker uses browser local storage; entries are stored in that browser, not synced across devices or users.
- The basic in-memory rate limiter resets when the server restarts and is not a substitute for a shared production rate-limit service.
- Before a public launch, add stronger abuse protection (such as CAPTCHA and a shared rate limiter), a privacy notice/consent flow, and monitor API spending.
- Do not enter sensitive personal or medical information.
- Claude can make mistakes. Verify all generated claims and recommendations.
- This is a career-support tool, not a recruitment agency or a job guarantee.
