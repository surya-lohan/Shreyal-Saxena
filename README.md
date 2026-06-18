# Project MHTAI — Developer Handoff Document
## Sangath Intramural Grant Initiative

---

## What This Is

Project MHTAI is a three-page web application for training mental health counselors. Trainees:
1. Read about the platform (Page 1 — About)
2. Watch structured training modules (Page 2 — Modules)
3. Practice counseling with an AI-simulated client and receive real-time feedback (Page 3 — Practice)

---

## File Structure

```
mhtai_developer_package/
│
├── server.js          ← Node.js backend (handles OpenAI API calls securely)
├── package.json       ← Node dependencies
├── .env.example       ← Template for environment variables (copy to .env)
│
└── public/
    └── index.html     ← Entire frontend (HTML + CSS + JavaScript in one file)
```

---

## Quick Start (Local Development)

```bash
# 1. Install Node.js from https://nodejs.org (v18 or higher)

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env
# Then open .env and add your OpenAI API key

# 4. Start the server
node server.js

# 5. Open browser
# http://localhost:3000
```

---

## Connecting the ChatGPT API

The frontend always sends chat turns to the backend model. When you open the page from the file system, it points at `http://localhost:3000/api/chat`; when the app is served over HTTP, it uses the same-origin API path.

```javascript
const USE_API = true;
const API_URL = window.location.protocol === 'file:'
  ? 'http://localhost:3000/api/chat'
  : '/api/chat';
```

**How it works:**
- Each counselor message is sent to `server.js`
- `server.js` forwards the full conversation to OpenAI using the model in `OPENAI_MODEL`
- If you are using a fine-tuned model, set `OPENAI_MODEL` to that model ID in `.env`

The server adds the full system prompt (persona instructions) automatically.
The frontend sends the full conversation history each time so the AI has memory, plus the active scenario context.

The server requires `OPENAI_API_KEY` in your `.env` file. If it is missing, `/api/chat` returns a clear error instead of using a placeholder key.

---

## How to Edit Module Names and Content

All module data lives in the `MODULES` array near the top of the `<script>` section in `public/index.html`.

```javascript
const MODULES = [
  {
    num: '1',
    title: 'Module 1',        // ← EDIT THIS
    desc:  'Description...',  // ← EDIT THIS
    duration: '—',            // ← EDIT THIS, e.g. '24 min'
    level: 'Foundation',      // 'Foundation' | 'Intermediate' | 'Advanced'
    status: 'available',      // 'available' | 'progress' | 'locked'
    thumbClass: 'mod-thumb-1',
    thumbUrl: 'https://...'   // ← Replace with your own image URL
  },
  // ... repeat for modules 2-5
];
```

The HTML cards are generated automatically from this array — no need to touch the HTML.

**To add a 6th module:**
1. Add a new object to the MODULES array
2. Add a `.mod-thumb-6` CSS class with your image URL
3. Change `.p2-grid { grid-template-columns: repeat(5, 1fr); }` to `repeat(6, 1fr)`

---

## How to Edit Client Scenarios

All scenario data lives in the `SCENARIOS` array in `public/index.html`:

```javascript
const SCENARIOS = [
  {
    name: 'Ayesha',
    initial: 'A',
    age: 31,
    topic: 'Interpersonal Conflict',
    diff: 'med',             // 'easy' | 'med' | 'hard'
    diffLabel: 'Intermediate',
    opener: "I just...",     // ← The client's very first message
    context: "Ayesha is..." // ← Brief context (sent to API as persona trigger)
  },
  // ...
];
```

**To add a new scenario:** add a new object to the array. The list on Page 3 updates automatically.

---

## How to Edit the AI Persona Prompt

The full system prompt is in `server.js`, stored in the `SYSTEM_PROMPT` constant.
It contains:
- Core behavioral rules for all personas
- Six detailed persona descriptions
- Instructions on how to respond to good vs. poor counseling

Edit this string to change how the AI behaves.

---

## Changing the OpenAI Model

In `.env`:
```
OPENAI_MODEL=gpt-4o         # best quality
OPENAI_MODEL=gpt-4o-mini    # faster, cheaper
OPENAI_MODEL=ft:gpt-4o-mini:sangath:mhtai:abc123  # fine-tuned model
```

---

## Deploying to Production (Render.com — Free Tier)

1. Push the `mhtai_developer_package` folder to a GitHub repository
2. Create a free account at https://render.com
3. Click "New Web Service" → connect your GitHub repo
4. Set:
   - **Build command:** `npm install`
   - **Start command:** `node server.js`
5. Add environment variables in Render dashboard:
   - `OPENAI_API_KEY` = your key
   - `OPENAI_MODEL` = `gpt-4o`
6. Update `API_URL` in `index.html` to your Render URL:
   ```javascript
   const API_URL = 'https://your-app-name.onrender.com/api/chat';
   ```

---

## Color System (CSS Variables)

Edit these in `:root` at the top of the `<style>` block to retheme the entire site:

| Variable         | Default Value            | Usage                        |
|------------------|--------------------------|------------------------------|
| `--bg`           | `#06080f`                | Page background              |
| `--s1`           | `#0d1120`                | First surface layer          |
| `--s2`           | `#131928`                | Second surface layer         |
| `--accent`       | `#4f8eff`                | Primary blue accent          |
| `--accent2`      | `#7eb8ff`                | Lighter blue accent          |
| `--w`            | `#eef2ff`                | Primary text color           |
| `--gold`         | `#c9a84c`                | Sangath badge color          |

---

## Fonts

Three fonts loaded from Google Fonts:
- **DM Serif Display** — all headings and large text
- **DM Sans** — body text, buttons, labels
- **JetBrains Mono** — monospace labels, badges, metadata

To change fonts, update the Google Fonts `<link>` in `<head>` and the font-family references in CSS.

---

## Replacing Placeholder Images

Images currently use Unsplash URLs. Replace them with hosted images:

**Hero photo strip (Page 1):**
```css
.vs-img:nth-child(1) { background-image: url('YOUR-IMAGE-URL'); }
.vs-img:nth-child(2) { background-image: url('YOUR-IMAGE-URL'); }
.vs-img:nth-child(3) { background-image: url('YOUR-IMAGE-URL'); }
```

**Module thumbnails:**
```css
.mod-thumb-1 { background-image: url('YOUR-IMAGE-URL'); }
/* ... through mod-thumb-5 */
```

**Featured module panel:**
Updated automatically from `thumbUrl` in the MODULES array.

---

## API Cost Estimate

| Model      | Cost per ~10 message session |
|------------|------------------------------|
| GPT-4o     | ~$0.005 (₹0.40)             |
| GPT-4o-mini| ~$0.0005 (₹0.04)            |

For 100 students doing 5 sessions each: roughly ₹200–2000/month depending on model.

---

## Support

For questions about the OpenAI integration, refer to:
- https://platform.openai.com/docs/api-reference
- https://platform.openai.com/docs/guides/text-generation
