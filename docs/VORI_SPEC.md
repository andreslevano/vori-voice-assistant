# Vori — Personal MVP Spec
**Version:** 1.0  
**Scope:** Single user, personal use, no billing, no multi-tenant  
**Goal:** Say something to Alexa → Claude answers with your personal context  
**Target:** Works for you alone, deployed on GCP + Firebase, zero monthly cost

---

## What you need to set up BEFORE writing code

### Accounts to create (free)

| Service | URL | What for | Cost |
|---|---|---|---|
| Google Cloud (GCP) | console.cloud.google.com | All backend infrastructure | Free tier |
| Firebase | console.firebase.google.com | Auth, Firestore, Hosting, Storage | Free spark plan |
| Amazon Developer | developer.amazon.com | Alexa Skill publishing | Free |
| Anthropic | console.anthropic.com | Claude API key | Pay per use ~€3–5/mo |
| GitHub | github.com | Source code repository | Free |
| Expo (EAS) | expo.dev | Mobile app builds | Free tier |

### GCP project setup (one-time, ~15 min)

```bash
# 1. Install gcloud CLI → https://cloud.google.com/sdk/docs/install

# 2. Login and create project
gcloud auth login
gcloud projects create vori-personal --name="Vori Personal"
gcloud config set project vori-personal

# 3. Link billing (required even for free tier)
# Go to console.cloud.google.com/billing → link a card (won't be charged)

# 4. Enable all required APIs in one command
gcloud services enable \
  run.googleapis.com \
  cloudfunctions.googleapis.com \
  cloudbuild.googleapis.com \
  artifactregistry.googleapis.com \
  secretmanager.googleapis.com \
  speech.googleapis.com \
  texttospeech.googleapis.com \
  aiplatform.googleapis.com \
  firestore.googleapis.com \
  storage.googleapis.com \
  calendar-json.googleapis.com \
  logging.googleapis.com

# 5. Set default region (Ireland — closest to Spain)
gcloud config set run/region europe-west1
gcloud config set functions/region europe-west1

# 6. Application Default Credentials (so your local machine authenticates as GCP)
gcloud auth application-default login
```

### Firebase project setup (one-time, ~10 min)

```bash
# Firebase project IS the same GCP project — link them
# 1. Go to console.firebase.google.com → Add project → "Use existing GCP project" → vori-personal
# 2. Enable Firestore: Firebase console → Firestore → Create database → production mode → europe-west2
# 3. Enable Storage: Firebase console → Storage → Get started → europe-west2
# 4. Enable Authentication: Firebase console → Authentication → Get started → enable Google provider

# 5. Install Firebase CLI
npm install -g firebase-tools
firebase login
firebase init  # in your repo root — select Hosting, Firestore, Functions (if needed)
```

### Alexa Developer account setup (one-time, ~20 min)

```
1. Go to developer.amazon.com → sign in with your Amazon account
2. Alexa → Alexa Skills Kit → Create Skill
   - Skill name: Vori
   - Primary locale: Spanish (ES) or English (US) — your preference
   - Model: Custom
   - Hosting: Provision your own (we use GCP Cloud Functions)
3. Note down your Skill ID: amzn1.ask.skill.xxxxxxxx
4. In Build tab → Invocation name: "vori" (so you say "Alexa, open vori")
5. Account Linking section:
   - Authorization URI: https://YOUR_CLOUD_RUN_URL/auth/alexa
   - Access Token URI: https://YOUR_CLOUD_RUN_URL/auth/alexa/token
   - Client ID: generate a random string (e.g. vori-alexa-client)
   - Client Secret: generate a secure random string (32 chars)
   - Scope: profile
   - Domain list: add your Cloud Run domain
   (Fill this AFTER deploying the backend — come back to it)
```

### GitHub repository setup

```bash
# Create repo at github.com/YOUR_USERNAME/vori (private)
git clone https://github.com/YOUR_USERNAME/vori.git
cd vori
```

### Anthropic API key

```
1. Go to console.anthropic.com → API Keys → Create Key
2. Name it "vori-personal"
3. Copy the key → will be stored in GCP Secret Manager (never in code)
```

### Google Calendar OAuth (for your personal account)

```
1. Go to console.cloud.google.com → APIs & Services → Credentials
2. Create OAuth 2.0 Client ID → Web application
   - Name: Vori Calendar
   - Authorized redirect URIs: http://localhost:3000/auth/google/callback (dev)
                                https://YOUR_CLOUD_RUN_URL/auth/google/callback (prod)
3. Download client_secret.json → extract client_id and client_secret
4. Run the one-time OAuth flow (see /api/scripts/auth-calendar.js) to get your refresh token
5. Store refresh token in Secret Manager — never needs to be re-done
```

---

## Repository structure

```
vori/
├── skill/                        # Alexa Skill — Cloud Functions (Node.js)
│   ├── src/
│   │   ├── index.js              # Main Lambda handler (entry point)
│   │   ├── handlers/
│   │   │   ├── launchHandler.js  # LaunchRequest
│   │   │   ├── askVoriHandler.js # AskVoriIntent — main query
│   │   │   ├── rememberHandler.js# RememberIntent — store a fact
│   │   │   ├── calendarHandler.js# CalendarIntent — today's events
│   │   │   └── errorHandler.js   # Error fallback
│   │   └── utils/
│   │       └── alexaClient.js    # HTTP client to call /api
│   ├── interactionModel/
│   │   └── es-ES.json            # Alexa interaction model (intents + slots)
│   ├── package.json
│   └── .env.example
│
├── api/                          # Backend — Cloud Run (Node.js Express)
│   ├── src/
│   │   ├── server.js             # Express app entry point
│   │   ├── config.js             # Centralised env var access (never process.env direct)
│   │   ├── routes/
│   │   │   ├── query.js          # POST /query — main orchestration endpoint
│   │   │   ├── memory.js         # GET/POST/DELETE /memory — facts management
│   │   │   ├── auth.js           # GET /auth/alexa, /auth/google — OAuth flows
│   │   │   └── health.js         # GET /health — Cloud Run health check
│   │   ├── services/
│   │   │   ├── llmGateway.js     # Claude API wrapper (Anthropic SDK)
│   │   │   ├── promptBuilder.js  # Builds system prompt from context parts
│   │   │   ├── memoryService.js  # Read/write Firestore memory collections
│   │   │   ├── calendarService.js# Google Calendar API client
│   │   │   └── alexaAuth.js      # Alexa Account Linking token validation
│   │   └── middleware/
│   │       ├── firebaseAuth.js   # Validates Firebase ID tokens
│   │       └── errorHandler.js   # Global error handler
│   ├── Dockerfile                # Cloud Run container definition
│   ├── .dockerignore
│   ├── package.json
│   └── .env.example
│
├── web/                          # Web dashboard — Firebase Hosting (Next.js)
│   ├── app/
│   │   ├── page.js               # Dashboard home — memory overview
│   │   ├── memory/page.js        # Stored facts list + CRUD
│   │   ├── history/page.js       # Conversation history viewer
│   │   └── settings/page.js     # Integrations, preferences
│   ├── components/
│   │   ├── MemoryCard.jsx        # Single fact card (edit/delete)
│   │   ├── ConversationTurn.jsx  # Single Q&A turn display
│   │   └── StatusBar.jsx         # Alexa connection status
│   ├── lib/
│   │   ├── firebase.js           # Firebase client SDK init
│   │   └── api.js                # Calls to Cloud Run API
│   ├── next.config.js
│   ├── firebase.json             # Firebase Hosting config
│   └── package.json
│
├── mobile/                       # Companion app — React Native Expo (Phase 2)
│   └── README.md                 # Placeholder — build after web dashboard works
│
├── docs/
│   ├── VORI_BRIEF.md             # Paste this at start of every Claude Code session
│   ├── SPEC.md                   # This file
│   └── PROMPTS.md                # Your personal Claude system prompt iterations
│
├── scripts/
│   ├── setup-secrets.sh          # Pushes all secrets to GCP Secret Manager
│   ├── auth-calendar.js          # One-time Google Calendar OAuth flow
│   └── deploy.sh                 # Full deploy: skill + api + web
│
├── .github/
│   └── workflows/
│       └── deploy.yml            # Cloud Build trigger on push to main
│
├── .cursorrules                  # Cursor AI context (auto-loaded by Cursor)
├── .env.example                  # Template — never commit .env
├── .gitignore
└── README.md
```

---

## Environment variables

### `.env.example` (root — for local development only)

```bash
# ── GCP ──────────────────────────────────────────────────
GCP_PROJECT_ID=vori-personal
GCP_REGION=europe-west1

# ── Firebase ─────────────────────────────────────────────
# Get from: Firebase console → Project settings → Service accounts → Generate new private key
FIREBASE_PROJECT_ID=vori-personal
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-xxxxx@vori-personal.iam.gserviceaccount.com
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\nXXXXXX\n-----END PRIVATE KEY-----\n"

# Firebase client SDK (get from: Firebase console → Project settings → Your apps → Web app)
NEXT_PUBLIC_FIREBASE_API_KEY=AIzaSyXXXXXX
NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=vori-personal.firebaseapp.com
NEXT_PUBLIC_FIREBASE_PROJECT_ID=vori-personal
NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=vori-personal.appspot.com
NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=123456789
NEXT_PUBLIC_FIREBASE_APP_ID=1:123456789:web:xxxxxxxx

# ── Anthropic ─────────────────────────────────────────────
# Get from: console.anthropic.com → API Keys
ANTHROPIC_API_KEY=sk-ant-api03-XXXXXXXXX
ANTHROPIC_MODEL=claude-haiku-4-5        # fast + cheap for voice; switch to claude-sonnet-4-6 for quality

# ── Alexa ────────────────────────────────────────────────
# Get from: developer.amazon.com → your skill → Build tab
ALEXA_SKILL_ID=amzn1.ask.skill.XXXXXXXX
# These are values YOU define when setting up Account Linking in Alexa console
ALEXA_CLIENT_ID=vori-alexa-client
ALEXA_CLIENT_SECRET=your-32-char-random-secret-here

# ── Google Calendar ───────────────────────────────────────
# Get from: console.cloud.google.com → APIs & Services → Credentials → OAuth 2.0 Client
GOOGLE_CLIENT_ID=XXXXXXXXX.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=GOCSPX-XXXXXXXXX
GOOGLE_REDIRECT_URI=http://localhost:3000/auth/google/callback
# Generated by running: node scripts/auth-calendar.js (one time only)
GOOGLE_REFRESH_TOKEN=1//XXXXXXXXX

# ── App config ────────────────────────────────────────────
NODE_ENV=development
API_PORT=3000
API_BASE_URL=http://localhost:3000         # change to Cloud Run URL in production
SKILL_BASE_URL=http://localhost:3001       # Cloud Function local emulator

# Your Firebase UID (get from: Firebase console → Authentication → Users → your account)
MY_USER_ID=XXXXXXXXXXXXXXXXXX

# ── Memory config ────────────────────────────────────────
MAX_MEMORY_TURNS=20          # conversation turns injected into prompt
MAX_FACTS_IN_PROMPT=10       # personal facts injected into prompt
MEMORY_RETENTION_DAYS=90     # how long to keep conversation turns
```

### Storing secrets in GCP Secret Manager (run once)

```bash
# Run scripts/setup-secrets.sh — or manually:
echo -n "sk-ant-api03-XXXX" | gcloud secrets create anthropic-api-key --data-file=-
echo -n "your-google-refresh-token" | gcloud secrets create google-refresh-token --data-file=-
echo -n "your-firebase-private-key" | gcloud secrets create firebase-private-key --data-file=-
echo -n "your-alexa-client-secret" | gcloud secrets create alexa-client-secret --data-file=-
echo -n "your-google-client-secret" | gcloud secrets create google-client-secret --data-file=-

# Cloud Run and Cloud Functions will mount these automatically — no .env file in production
```

---

## Component specs

### COMPONENT 01 — Alexa Skill handler (`/skill/src/index.js`)

**What it does:** Receives voice input from Alexa, routes to the correct handler, calls the backend API, returns spoken response as SSML.

**Intents to implement:**

| Intent | Example utterance | Handler |
|---|---|---|
| `LaunchRequest` | "Alexa, open Vori" | launchHandler.js |
| `AskVoriIntent` | "Alexa, ask Vori {query}" | askVoriHandler.js |
| `RememberIntent` | "Alexa, tell Vori to remember {fact}" | rememberHandler.js |
| `ForgetIntent` | "Alexa, tell Vori to forget {topic}" | rememberHandler.js |
| `CalendarIntent` | "Alexa, ask Vori what's on my calendar" | calendarHandler.js |
| `AMAZON.HelpIntent` | "Help" | built-in |
| `AMAZON.StopIntent` | "Stop" / "Cancel" | built-in |

**Slots:**
- `query` — AMAZON.SearchQuery (free-form text)
- `fact` — AMAZON.SearchQuery (free-form text)
- `topic` — AMAZON.SearchQuery (free-form text)

**Key behaviours:**
- All handlers call `POST https://API_BASE_URL/query` with `{ text, userId, intent }`
- Response must be returned in < 8 seconds (Alexa timeout)
- On error: speak "Lo siento, algo salió mal. Inténtalo de nuevo." (or English equivalent)
- Session ends after each response (no persistent session needed for MVP)

**Deploy target:** GCP Cloud Functions 2nd gen, Node.js 20, HTTPS trigger, europe-west1, min-instances=1

---

### COMPONENT 02 — Backend API (`/api/src/`)

**What it does:** Orchestrates the query — loads user context, calls Claude, saves the turn, returns the response.

**Endpoints:**

```
POST   /query              Main query endpoint (called by Skill)
GET    /memory/facts       List all stored personal facts
POST   /memory/facts       Store a new fact { key, value }
DELETE /memory/facts/:key  Delete a fact by key
GET    /memory/turns       Get recent conversation turns (last 50)
DELETE /memory/turns       Clear all conversation history
GET    /auth/alexa         Start Alexa Account Linking OAuth flow
POST   /auth/alexa/token   Token exchange for Alexa Account Linking
GET    /auth/google        Start Google Calendar OAuth flow
GET    /auth/google/callback  Google OAuth callback — stores refresh token
GET    /health             { status: "ok", timestamp }
```

**POST /query — request/response:**

```json
// Request
{
  "text": "what do I have on my calendar tomorrow?",
  "userId": "FIREBASE_UID",
  "intent": "CalendarIntent"
}

// Response
{
  "speech": "Tomorrow you have a team meeting at 10am and lunch with Carlos at 1pm.",
  "text": "Tomorrow you have a team meeting at 10am and lunch with Carlos at 1pm.",
  "memoryUpdated": false
}
```

**Deploy target:** Cloud Run, Docker container, Node.js 20 Alpine, port 8080, europe-west1, min-instances=0 (scales to zero), max-instances=3

---

### COMPONENT 03 — LLM Gateway (`/api/src/services/llmGateway.js`)

**What it does:** Wraps the Anthropic Claude API. Accepts a fully-built prompt, returns the response text.

```javascript
// Interface
async function query({ systemPrompt, userMessage, model, maxTokens })
// Returns: { text: string, inputTokens: number, outputTokens: number }

// Default model: claude-haiku-4-5 (fast, cheap, good for voice)
// Switch to claude-sonnet-4-6 in config for complex queries
```

**Error handling:**
- Retry once on 529 (overloaded) with 1s delay
- Throw typed error `LLMError` on all other failures
- Log token usage to Cloud Logging on every call

---

### COMPONENT 04 — Prompt Builder (`/api/src/services/promptBuilder.js`)

**What it does:** Assembles the Claude system prompt from multiple context sources.

**System prompt structure (assemble in this order):**

```
[1] IDENTITY BLOCK
You are Vori, {userName}'s personal AI assistant.
Today is {date}. The time is {time} in {timezone}.
You speak in {language}. Be conversational, warm and concise.
Voice responses should be under 3 sentences unless detail is asked for.

[2] PERSONAL FACTS BLOCK (from Firestore facts collection)
What you know about {userName}:
- {fact.key}: {fact.value}
- {fact.key}: {fact.value}
... (max 10 facts)

[3] CALENDAR BLOCK (only if calendar intent or "today"/"tomorrow" in query)
{userName}'s calendar for today ({date}):
- {time}: {eventTitle} {location?}
... (max 5 events)

[4] RECENT MEMORY BLOCK (last 5 turns from Firestore)
Recent conversation:
User: {turn.text}
Vori: {turn.response}
...

[5] TASK INSTRUCTION (appended per intent type)
CalendarIntent → "Answer about the calendar. Be specific with times."
RememberIntent → "Confirm you'll remember: '{fact}'. Respond warmly."
AskVoriIntent  → "Answer the question directly and conversationally."
```

**Key rule:** Total prompt must stay under 2000 tokens for Haiku. Truncate memory turns first, then facts, never the identity block.

---

### COMPONENT 05 — Memory Service (`/api/src/services/memoryService.js`)

**What it does:** Reads and writes to Firestore. All operations scoped to a single userId.

**Firestore collections:**

```
users/{userId}
  - name: "Andrés"
  - timezone: "Europe/Madrid"
  - language: "es"
  - model: "claude-haiku-4-5"
  - calendarConnected: true
  - createdAt: timestamp

memory/{userId}/turns/{turnId}
  - userText: string
  - assistantText: string
  - intent: string
  - timestamp: Firestore timestamp
  - tokens: number

memory/{userId}/facts/{factId}
  - key: string          ("dog", "work", "wife")
  - value: string        ("Luna", "MAD Cloud Technology", "María")
  - source: "voice"|"manual"
  - createdAt: timestamp
```

**Functions to implement:**
```javascript
async getRecentTurns(userId, limit = 20)
async saveTurn(userId, { userText, assistantText, intent, tokens })
async getFacts(userId)
async saveFact(userId, { key, value, source })
async deleteFact(userId, key)
async clearTurns(userId)
async getUserProfile(userId)
async updateUserProfile(userId, fields)
```

---

### COMPONENT 06 — Calendar Service (`/api/src/services/calendarService.js`)

**What it does:** Fetches events from your Google Calendar using a pre-authorised refresh token.

**Functions:**
```javascript
async getTodayEvents(userId)      // returns events for today
async getTomorrowEvents(userId)   // returns events for tomorrow
async getThisWeekEvents(userId)   // returns events for next 7 days
// Returns: [{ title, start, end, location, description }]
```

**Auth approach:** The refresh token is stored once in GCP Secret Manager after the one-time OAuth flow. The service loads it on startup and exchanges it for access tokens automatically. The user (you) never re-authenticates.

---

### COMPONENT 07 — Web Dashboard (`/web/`)

**What it does:** Browser UI to see and manage Vori's memory. Deployed on Firebase Hosting.

**Pages:**

```
/ (Dashboard)
  - Status card: Alexa connected? Last query? Total facts stored?
  - Recent conversations (last 5 turns, read-only)
  - Quick "add fact" input

/memory
  - List of all stored facts (key → value)
  - Edit inline, delete with confirmation
  - Add new fact form (key + value fields)

/history
  - Paginated list of all conversation turns
  - Each turn: timestamp, what you said, what Vori answered
  - "Clear all history" button with confirmation

/settings
  - Your name, timezone, language preference
  - AI model selector (Haiku vs Sonnet)
  - Google Calendar connection status + reconnect button
  - Alexa connection status
```

**Auth:** Google Sign-In via Firebase Auth. On first load, redirect to Google sign-in. After sign-in, use the Firebase UID as userId for all API calls.

**Real-time:** Memory list uses Firestore `onSnapshot()` listener — updates instantly when Vori adds a fact via voice without page refresh.

---

### COMPONENT 08 — Alexa Account Linking OAuth (`/api/src/routes/auth.js`)

**What it does:** Implements the OAuth 2.0 server that Alexa uses to link your Amazon account to Vori. Required for the Skill to know your userId.

**Flow:**
```
1. You enable the Skill in the Alexa app
2. Alexa redirects to GET /auth/alexa?state=XXX&redirect_uri=YYY
3. Your server shows a "Sign in with Google" button (or auto-redirects)
4. After Google sign-in, Firebase creates a user → you get a Firebase UID
5. Server redirects back to Alexa with a short-lived auth code
6. Alexa calls POST /auth/alexa/token with the auth code
7. Server returns { access_token: FIREBASE_UID, token_type: "Bearer" }
8. From now on, every Skill request includes this token — that's your userId
```

**Implementation note:** The "access_token" returned is literally your Firebase UID. Simple and sufficient for single-user personal use. For multi-user, this becomes a proper JWT.

---

## Firestore security rules

```javascript
// firestore.rules — paste into Firebase console or firebase.json
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    // Users can only read/write their own profile
    match /users/{userId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    // Users can only read/write their own memory
    match /memory/{userId}/{collection}/{docId} {
      allow read, write: if request.auth != null && request.auth.uid == userId;
    }

    // Block everything else
    match /{document=**} {
      allow read, write: if false;
    }
  }
}
```

---

## Cloud Build CI/CD pipeline (`.github/workflows/deploy.yml`)

```yaml
# Triggers on push to main branch
# Deploys: api → Cloud Run, skill → Cloud Functions, web → Firebase Hosting

steps:
  # 1. Deploy API to Cloud Run
  - name: 'gcr.io/cloud-builders/docker'
    args: ['build', '-t', 'europe-west1-docker.pkg.dev/vori-personal/vori/api:$COMMIT_SHA', './api']
  - name: 'gcr.io/cloud-builders/docker'
    args: ['push', 'europe-west1-docker.pkg.dev/vori-personal/vori/api:$COMMIT_SHA']
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    args:
      - 'run'
      - 'deploy'
      - 'vori-api'
      - '--image=europe-west1-docker.pkg.dev/vori-personal/vori/api:$COMMIT_SHA'
      - '--region=europe-west1'
      - '--no-allow-unauthenticated'

  # 2. Deploy Skill to Cloud Functions
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    args:
      - 'functions'
      - 'deploy'
      - 'vori-skill'
      - '--gen2'
      - '--runtime=nodejs20'
      - '--region=europe-west1'
      - '--source=./skill'
      - '--entry-point=handler'
      - '--trigger-http'
      - '--allow-unauthenticated'
      - '--min-instances=1'

  # 3. Deploy web to Firebase Hosting
  - name: 'node:20'
    dir: 'web'
    args: ['npm', 'ci']
  - name: 'node:20'
    dir: 'web'
    args: ['npm', 'run', 'build']
  - name: 'gcr.io/firebase-tools/firebase'
    args: ['deploy', '--only', 'hosting', '--project', 'vori-personal']
```

---

## `.cursorrules` (put in repo root — Cursor reads this automatically)

```
You are helping build Vori — a personal AI voice assistant connecting Amazon Alexa to Claude API.

PROJECT: Single user personal use only. No multi-tenancy. No billing. No SaaS complexity.

TECH STACK:
- Alexa Skill: Node.js 20, ASK SDK v2, deployed to GCP Cloud Functions 2nd gen
- Backend API: Node.js 20, Express 4, deployed to GCP Cloud Run
- Database: Firestore (NoSQL) for all data — no SQL for personal MVP
- Auth: Firebase Authentication (Google Sign-In)
- LLM: Anthropic Claude API (claude-haiku-4-5 default, claude-sonnet-4-6 for complex)
- Calendar: Google Calendar API v3 with OAuth2 refresh token
- Frontend: Next.js 14 App Router, deployed to Firebase Hosting
- Secrets: GCP Secret Manager — never process.env directly, always via config.js

CODING CONVENTIONS:
- async/await always — never raw callbacks or .then() chains
- JSDoc on every exported function (params, return type, throws)
- Error handling: throw typed errors (LLMError, MemoryError, CalendarError), never swallow
- Config: access ALL env vars through /api/src/config.js — never call process.env directly
- Logging: use the logger.js wrapper (wraps console with structured JSON for Cloud Logging)
- Functions: max 40 lines — extract to named functions if longer
- Files: max 200 lines — extract to separate module if longer
- Tests: Jest, test file per module at __tests__/unit/ — mock all external services

FIRESTORE PATTERNS:
- All Firestore operations go through memoryService.js — no direct Firestore calls in routes
- Always scope queries by userId — never query without a userId filter
- Use batch writes for multiple document operations

IMPORTANT CONSTRAINTS:
- Do NOT use Cloud IoT Core (deprecated) — use GCP Pub/Sub if IoT needed
- Do NOT use Firebase Realtime Database — use Firestore only
- Do NOT use process.env directly — use config.js
- Do NOT store secrets in code or .env committed to git
- Alexa responses MUST be under 8000 characters (Alexa limit)
- Voice responses should be 1-3 sentences for good UX unless detail is explicitly requested
```

---

## Local development setup

```bash
# After cloning the repo:
cd vori

# 1. Install dependencies
cd api && npm install && cd ..
cd skill && npm install && cd ..
cd web && npm install && cd ..

# 2. Copy env example and fill in your values
cp .env.example .env
# Edit .env with your actual keys

# 3. Run API locally
cd api && npm run dev    # starts on localhost:3000

# 4. Run Skill locally (Cloud Functions emulator)
cd skill && npm run dev  # starts on localhost:3001

# 5. Run web dashboard locally
cd web && npm run dev    # starts on localhost:3002 (or next available)

# 6. Test the skill locally with ngrok (Alexa needs a public HTTPS URL)
npx ngrok http 3001
# Copy the https URL → paste into Alexa Developer Console → Endpoint → HTTPS

# 7. One-time: authorise Google Calendar
node scripts/auth-calendar.js
# Opens browser → sign in → authorise Calendar access → stores refresh token in .env

# 8. Deploy everything
bash scripts/deploy.sh
```

---

## Build order for Claude Code sessions

Build in this exact order — each session depends on the previous.

```
SESSION 1 (2-3h): Repo scaffold
  Prompt: "Bootstrap the vori repo structure from SPEC.md.
           Create all package.json files, .env.example, .gitignore,
           .cursorrules, Dockerfile for /api, and the config.js file.
           Do not implement logic yet — just the structure."

SESSION 2 (2-3h): Core API + memory
  Prompt: "Build /api/src/services/memoryService.js and
           /api/src/routes/memory.js per the spec.
           Use Firebase Admin SDK + Firestore.
           Auth via Firebase ID token middleware.
           Include Jest tests in __tests__/unit/memoryService.test.js"

SESSION 3 (2h): LLM gateway + prompt builder
  Prompt: "Build llmGateway.js and promptBuilder.js per the spec.
           Use the Anthropic SDK. System prompt must include
           identity, facts, calendar, and memory blocks as described."

SESSION 4 (2h): Calendar service + Google OAuth
  Prompt: "Build calendarService.js using the Google Calendar API v3.
           Auth via stored refresh token from Secret Manager.
           Also build the /auth/google and /auth/google/callback routes
           for the one-time OAuth setup flow."

SESSION 5 (3h): Alexa Skill handlers
  Prompt: "Build the full Alexa Skill in /skill/src/ per the spec.
           All 4 intents: Launch, AskVori, Remember, Calendar.
           Also generate the Alexa interaction model JSON for es-ES."

SESSION 6 (2h): Alexa Account Linking OAuth
  Prompt: "Build the /auth/alexa and /auth/alexa/token routes.
           Implements the OAuth 2.0 flow for Alexa Account Linking.
           The access_token returned should be the Firebase UID."

SESSION 7 (3h): Web dashboard
  Prompt: "Build the Next.js web dashboard in /web/ with 4 pages:
           Dashboard, Memory, History, Settings.
           Use Firebase Auth (Google Sign-In) + Firestore real-time listeners.
           Style with Tailwind — clean, minimal."

SESSION 8 (1h): CI/CD + deploy scripts
  Prompt: "Generate cloudbuild.yaml, deploy.sh script,
           and setup-secrets.sh script per the spec."
```

---

## Estimated costs for personal use

| Service | Free tier | Your estimated use | Monthly cost |
|---|---|---|---|
| Cloud Functions (Skill) | 2M invocations/mo | ~500/mo | €0 |
| Cloud Run (API) | 2M req/mo + 360k vCPU-sec | ~500 req, scales to 0 | €0 |
| Firestore | 50k reads, 20k writes/day | ~100/day | €0 |
| Firebase Hosting | 10GB storage, 360MB/day | Minimal | €0 |
| Cloud Storage | 5GB | Voice samples only | €0 |
| Secret Manager | 6 free secrets | 5 secrets | €0 |
| Cloud Build | 120 min/day | ~10 min per deploy | €0 |
| GCP Speech-to-Text | 60 min/mo free | Not used in personal MVP* | €0 |
| Claude API (Haiku) | Pay per use | ~500 queries × ~500 tokens | ~€2–4 |
| **Total** | | | **€2–4/mo** |

*Voice ID / speaker diarization not needed for single user — you are always the user.

---

## What you do NOT need for personal MVP

Skip these entirely until you have multiple users or are going public:

- ❌ Voice ID / Speaker diarization (you're the only user)
- ❌ Cloud SQL / PostgreSQL (Firestore handles everything)
- ❌ Stripe / billing
- ❌ Vertex AI / vector embeddings (simple turn memory is enough)
- ❌ SSO / Azure AD
- ❌ Audit trail (Firestore history IS your audit trail)
- ❌ React Native mobile app (web dashboard is enough to manage memory)
- ❌ Alexa for Business
- ❌ SAP / Salesforce connectors
- ❌ GDPR lawyer (personal use only)
- ❌ App Store submission
- ❌ Multi-region deployment

---

## Definition of done — personal MVP

You are done when you can do all of these by voice:

- [ ] "Alexa, open Vori" → Vori greets you by name
- [ ] "Alexa, ask Vori: what do I have tomorrow?" → Vori reads your Google Calendar
- [ ] "Alexa, tell Vori to remember my wife's name is María" → Vori confirms and stores it
- [ ] "Alexa, ask Vori: what's my wife's name?" → Vori answers "María"
- [ ] Open web dashboard → see all stored facts and recent conversations
- [ ] Delete a fact from the web dashboard → confirmed deleted in Firestore
- [ ] Ask Vori a general knowledge question → Claude answers correctly

---

## Language support (ES + EN)

### Strategy

Vori supports Spanish (es-ES) and English (en-US). The approach is:

- **Primary language: Spanish (es-ES)** — your Alexa device is in Spain
- **Secondary language: English (en-US)** — added as a second Alexa locale
- **Claude handles bilingual responses natively** — no translation service needed
- **Build es-ES first**, add en-US once Spanish works end-to-end (~1h extra)

### Rule: locale flows through every function

Add `locale` as a required parameter from the moment Alexa sends it — through the API, the prompt builder, and the calendar service. Never hardcode language strings.

```
Alexa request (locale: "es-ES")
  → Skill handler extracts locale
  → POST /query { text, userId, intent, locale }
  → promptBuilder.buildPrompt({ ..., locale })
  → calendarService.getTodayEvents({ userId, locale })
  → Claude system prompt: "Respond in the same language the user used"
  → Response in Spanish (or English — Claude detects from the message)
```

### Changes to each component

**1. `/skill/src/handlers/*.js` — extract locale from every request**

```javascript
// Add to every handler — one line
const locale = handlerInput.requestEnvelope.request.locale;
const lang = locale.startsWith('es') ? 'es' : 'en';

// Locale-aware strings object (add to /skill/src/utils/strings.js)
const STRINGS = {
  es: {
    launch:     'Hola, soy Vori. ¿En qué puedo ayudarte?',
    error:      'Lo siento, algo salió mal. Inténtalo de nuevo.',
    remembered: 'Perfecto, lo tengo guardado.',
    forgotten:  'Entendido, lo he eliminado.',
    help:       'Puedes pedirme que recuerde cosas, o preguntarme lo que quieras.',
    noCalendar: 'No tienes eventos programados.',
  },
  en: {
    launch:     'Hi, I\'m Vori. How can I help?',
    error:      'Sorry, something went wrong. Please try again.',
    remembered: 'Got it, I\'ll remember that.',
    forgotten:  'Done, I\'ve removed that.',
    help:       'You can ask me to remember things, or ask me anything.',
    noCalendar: 'You have no upcoming events.',
  }
};
```

**2. `/api/src/services/promptBuilder.js` — locale-aware identity block**

```javascript
// Updated buildSystemPrompt function signature
function buildSystemPrompt({ profile, facts, events, turns, locale }) {
  const lang = locale?.startsWith('es') ? 'Spanish' : 'English';

  const identity = `
You are Vori, ${profile.name}'s personal AI assistant.
Today is ${formatDate(new Date(), locale)}. The time is ${formatTime(new Date(), profile.timezone)}.

LANGUAGE RULES:
- Respond in ${lang} by default.
- ALWAYS match the language of the user's message exactly.
- If they switch language, switch immediately.
- Format dates and times using the ${locale} locale conventions.
- Keep voice responses to 1–3 sentences unless detail is requested.
`.trim();

  // ... rest of prompt assembly unchanged
}
```

**3. `/api/src/services/calendarService.js` — locale-aware date formatting**

```javascript
// Replace any hardcoded date strings with Intl — built into Node.js
function formatEventForVoice(event, locale = 'es-ES') {
  const tz = 'Europe/Madrid';
  const start = new Date(event.start.dateTime || event.start.date);

  const timeStr = new Intl.DateTimeFormat(locale, {
    weekday: 'long',
    hour: '2-digit',
    minute: '2-digit',
    timeZone: tz
  }).format(start);

  return `${timeStr} — ${event.summary}`;
  // es-ES → "lunes a las 10:00 — Reunión de equipo"
  // en-US → "Monday at 10:00 AM — Team meeting"
}
```

**4. Alexa interaction models — two files**

```
/skill/interactionModel/
  es-ES.json    ← primary (build first)
  en-US.json    ← add after Spanish works
```

The intent names and handler code are identical. Only the `samples` arrays differ (Spanish phrases vs English phrases). In the Alexa Developer Console, add the second locale under "Languages" in your Skill settings.

**5. `/api/src/routes/query.js` — pass locale through**

```javascript
// Request body now includes locale
const { text, userId, intent, locale = 'es-ES' } = req.body;

// Pass to prompt builder
const { systemPrompt, userMessage } = await promptBuilder.buildPrompt({
  userId, userText: text, intent, locale  // ← locale added
});
```

**6. Firestore user profile — add language fields**

```javascript
// Add to users/{userId} document
{
  name: "Andrés",
  preferredLanguage: "es",          // "es" | "en"
  preferredLocale: "es-ES",         // full locale for Intl
  timezone: "Europe/Madrid",
  // ... rest unchanged
}
```

### Calendar keyword detection (locale-aware)

```javascript
// /api/src/services/promptBuilder.js
const CALENDAR_KEYWORDS = {
  es: ['hoy', 'mañana', 'agenda', 'calendario', 'reunión', 'reuniones',
       'semana', 'tarde', 'próximo', 'cuándo', 'horario'],
  en: ['today', 'tomorrow', 'calendar', 'schedule', 'meeting', 'meetings',
       'this week', 'next week', 'appointment', 'when', 'agenda']
};

function isCalendarQuery(text, locale = 'es-ES') {
  const lang = locale.startsWith('es') ? 'es' : 'en';
  const lower = text.toLowerCase();
  return CALENDAR_KEYWORDS[lang].some(kw => lower.includes(kw));
}
```

### Add to `.cursorrules`

```
## Language rules — MANDATORY
- Primary language: Spanish (es-ES). Secondary: English (en-US).
- `locale` is a REQUIRED param in: POST /query, buildPrompt(), getTodayEvents()
- All date/time formatting uses Intl.DateTimeFormat(locale) — NEVER hardcoded English strings
- Hardcoded UI strings must use a STRINGS object keyed by lang ('es'|'en') — see strings.js
- Claude system prompt always includes: "Respond in the same language the user used."
- Never write locale-agnostic date formatting — always pass locale explicitly
```

### Updated definition of done — bilingual

You are done when you can do all of the following:

**Spanish (es-ES):**
- [ ] "Alexa, abre Vori" → Vori responde en español por su nombre
- [ ] "Alexa, pregúntale a Vori qué tengo mañana" → lee el calendario en español con fechas en formato español
- [ ] "Alexa, dile a Vori que recuerde que mi perro se llama Luna" → confirma en español
- [ ] "Alexa, pregúntale a Vori cómo se llama mi perro" → "Tu perro se llama Luna"

**English (en-US):**
- [ ] "Alexa, open Vori" → Vori greets in English
- [ ] "Alexa, ask Vori what do I have tomorrow" → reads calendar in English with English date format
- [ ] "Alexa, tell Vori to remember my dog is called Luna" → confirms in English
- [ ] "Alexa, ask Vori what my dog's name is" → "Your dog is Luna"

**Language switching:**
- [ ] Ask in Spanish, then ask in English → Vori switches language automatically
- [ ] Stored facts in Spanish are recalled correctly when asked in English

---

## Bilingual support — Spanish (es-ES) + English (en-US)

### How language detection works

Vori does not ask the user to configure a language. It reads the Alexa device locale on every request and responds in that language automatically.

```
Echo device set to Spanish → locale = "es-ES" → Vori responds in Spanish
Echo device set to English → locale = "en-US" → Vori responds in English
User changes Echo language in Alexa app → instantly switches with no Vori config change
```

### Change 1 — Alexa interaction model: add en-US

Add `/skill/interactionModel/en-US.json` alongside the existing `es-ES.json`.
Same intents, different sample utterances.

**es-ES sample utterances (Spanish):**
```json
"AskVoriIntent": [
  "pregúntale a vori {query}",
  "dile a vori {query}",
  "vori {query}",
  "quiero preguntarle {query}"
],
"RememberIntent": [
  "dile a vori que recuerde {fact}",
  "recuerda que {fact}",
  "vori recuerda {fact}",
  "guarda que {fact}"
],
"CalendarIntent": [
  "qué tengo hoy",
  "qué hay en mi agenda",
  "mis eventos de hoy",
  "qué tengo mañana"
]
```

**en-US sample utterances (English):**
```json
"AskVoriIntent": [
  "ask vori {query}",
  "tell vori {query}",
  "vori {query}",
  "I want to ask {query}"
],
"RememberIntent": [
  "tell vori to remember {fact}",
  "remember that {fact}",
  "vori remember {fact}",
  "store that {fact}"
],
"CalendarIntent": [
  "what do I have today",
  "what's on my calendar",
  "my agenda for today",
  "what do I have tomorrow"
]
```

### Change 2 — Skill handler: read and pass locale

In every handler, extract the locale and pass it to the API:

```javascript
// In every handler (askVoriHandler.js, rememberHandler.js, etc.)
const locale = handlerInput.requestEnvelope.request.locale; // "es-ES" or "en-US"

const response = await apiClient.post('/query', {
  text: query,
  userId,
  intent: 'AskVoriIntent',
  locale,               // ADD THIS — was missing from original spec
});
```

Replace hardcoded strings with a locale map:

```javascript
// skill/src/utils/strings.js
const strings = {
  'es-ES': {
    launch: 'Hola, soy Vori. ¿En qué puedo ayudarte?',
    error: 'Lo siento, algo salió mal. Inténtalo de nuevo.',
    help: 'Puedes preguntarme cualquier cosa, pedirme que recuerde algo, o consultar tu calendario.',
    stop: 'Hasta luego.',
    remembered: 'Perfecto, lo recordaré.',
  },
  'en-US': {
    launch: 'Hi, I\'m Vori. How can I help you?',
    error: 'Sorry, something went wrong. Please try again.',
    help: 'You can ask me anything, tell me to remember something, or check your calendar.',
    stop: 'Goodbye.',
    remembered: 'Got it, I\'ll remember that.',
  },
};
module.exports = strings;
```

### Change 3 — Prompt builder: language instruction (CRITICAL)

Without this, Claude may respond in English even when the user speaks Spanish.

```javascript
// In promptBuilder.js — add to the identity block
const languageNames = {
  'es-ES': 'Spanish',
  'en-US': 'English',
};

const identityBlock = `
You are Vori, ${userName}'s personal AI assistant.
Today is ${date}. The time is ${time} in ${timezone}.
IMPORTANT: Always respond in ${languageNames[locale] ?? 'Spanish'}. 
Never switch languages mid-response, even if the user mixes languages.
Be conversational, warm and concise. 
Voice responses should be under 3 sentences unless detail is requested.
`.trim();
```

### Change 4 — Calendar service: locale-aware date formatting

```javascript
// In calendarService.js — format dates per locale
function formatEventTime(date, locale) {
  return new Intl.DateTimeFormat(locale, {
    weekday: 'long',
    day: 'numeric',
    month: 'long',
    hour: '2-digit',
    minute: '2-digit',
    hour12: locale === 'en-US',   // English uses AM/PM, Spanish uses 24h
  }).format(date);
}

// Result examples:
// es-ES → "lunes, 14 de abril a las 10:00"
// en-US → "Monday, April 14th at 10:00 AM"
```

### Change 5 — Web dashboard: next-intl (lightweight i18n)

```bash
cd web && npm install next-intl
```

Create two message files:

```json
// web/messages/es.json
{
  "nav": { "dashboard": "Inicio", "memory": "Memoria", "history": "Historial", "settings": "Ajustes" },
  "dashboard": { "title": "Hola", "lastQuery": "Última consulta", "factsStored": "Datos guardados" },
  "memory": { "title": "Tu memoria", "addFact": "Añadir dato", "key": "Clave", "value": "Valor", "delete": "Eliminar" },
  "history": { "title": "Historial", "clear": "Borrar todo", "you": "Tú", "vori": "Vori" },
  "settings": { "title": "Ajustes", "language": "Idioma", "model": "Modelo IA", "calendar": "Google Calendar", "connected": "Conectado", "disconnect": "Desconectar" }
}
```

```json
// web/messages/en.json
{
  "nav": { "dashboard": "Home", "memory": "Memory", "history": "History", "settings": "Settings" },
  "dashboard": { "title": "Hello", "lastQuery": "Last query", "factsStored": "Facts stored" },
  "memory": { "title": "Your memory", "addFact": "Add fact", "key": "Key", "value": "Value", "delete": "Delete" },
  "history": { "title": "History", "clear": "Clear all", "you": "You", "vori": "Vori" },
  "settings": { "title": "Settings", "language": "Language", "model": "AI model", "calendar": "Google Calendar", "connected": "Connected", "disconnect": "Disconnect" }
}
```

Detect locale from the user's Firestore profile on login:
```javascript
// web/lib/useLocale.js
import { useDocument } from 'react-firebase-hooks/firestore';
export function useLocale(userId) {
  const [snap] = useDocument(doc(db, 'users', userId));
  return snap?.data()?.locale ?? 'es-ES'; // default Spanish
}
```

### Updated POST /query request shape

```json
{
  "text": "qué tengo mañana?",
  "userId": "FIREBASE_UID",
  "intent": "CalendarIntent",
  "locale": "es-ES"
}
```

### Updated Firestore user document

```json
{
  "name": "Andrés",
  "locale": "es-ES",
  "language": "Spanish",
  "timezone": "Europe/Madrid",
  "model": "claude-haiku-4-5",
  "calendarConnected": true,
  "createdAt": "..."
}
```

Auto-set locale on first Alexa request if not already stored:
```javascript
// In memoryService.js — updateUserProfile called after first query
if (!userProfile.locale) {
  await updateUserProfile(userId, { locale, language: languageNames[locale] });
}
```

### Bilingual definition of done

In addition to the original MVP checklist, verify both languages work:

- [ ] Echo set to Spanish → "Alexa, abre Vori" → Vori greets in Spanish
- [ ] "Alexa, pregúntale a Vori qué tengo mañana" → calendar in Spanish with Spanish date format
- [ ] "Alexa, dile a Vori que recuerde que mi perro se llama Max" → confirms in Spanish
- [ ] Echo set to English → "Alexa, open Vori" → Vori greets in English
- [ ] "Alexa, ask Vori what do I have tomorrow" → same calendar data, English format
- [ ] Web dashboard detects locale from profile → displays in correct language
- [ ] Store a fact in Spanish → ask about it in English → Claude answers correctly in English

### Total additional effort for bilingual support

| Change | Effort |
|---|---|
| Add en-US interaction model JSON | 30 min |
| Read locale in skill handlers + strings.js | 45 min |
| Language instruction in prompt builder | 15 min |
| Locale-aware date formatting | 30 min |
| next-intl + 2 message files for web | 1.5h |
| **Total** | **~3.5 hours** |

---

## Multilingual support — Spanish + English

> **Added to spec v1.1** — Vori must work in both Spanish (primary) and English (fallback).

### Decision summary

| Decision | Choice | Reason |
|---|---|---|
| Default language | Spanish | You live in Spain |
| Language detection | Auto from Alexa locale | Natural — speak Spanish → answers in Spanish, speak English → answers in English |
| Interaction models | es-ES (primary) + en-US (fallback) | One Skill ID, two locale files |
| Dashboard language | Spanish only | Personal admin panel, no i18n needed |
| Claude language handling | System prompt instruction | Claude handles both languages natively — no translation API needed |

---

### File structure changes

```
skill/interactionModel/
  es-ES.json          ← Spanish model (PRIMARY — build this first)
  en-US.json          ← English model (FALLBACK — required for Alexa certification)

skill/src/
  utils/
    locale.js         ← NEW: getLocale(handlerInput) utility
  responses/
    es-ES.js          ← NEW: all spoken strings in Spanish
    en-US.js          ← NEW: all spoken strings in English
    index.js          ← NEW: getResponses(locale) → returns correct set
```

---

### 1 · Locale detection (`skill/src/utils/locale.js`)

```javascript
/**
 * Gets the normalised locale from an Alexa request.
 * @param {Object} handlerInput
 * @returns {'es-ES' | 'en-US'}
 */
function getLocale(handlerInput) {
  const locale = handlerInput.requestEnvelope.request.locale || 'es-ES';
  return locale.startsWith('es') ? 'es-ES' : 'en-US';
}

/**
 * Gets the short language code for prompts and Firestore.
 * @param {string} locale - 'es-ES' | 'en-US'
 * @returns {'es' | 'en'}
 */
function getLang(locale) {
  return locale.startsWith('es') ? 'es' : 'en';
}

module.exports = { getLocale, getLang };
```

---

### 2 · Spoken response strings

**`skill/src/responses/es-ES.js`**
```javascript
module.exports = {
  LAUNCH:          'Hola, soy Vori. ¿En qué puedo ayudarte?',
  THINKING:        'Un momento...',
  ERROR:           'Lo siento, algo salió mal. Por favor, inténtalo de nuevo.',
  HELP:            'Puedes preguntarme cualquier cosa, pedirme que recuerde algo, o consultar tu calendario.',
  STOP:            'Hasta luego.',
  REMEMBER_OK:     'Perfecto, lo recordaré.',
  REMEMBER_FAIL:   'No pude guardar eso. Inténtalo de nuevo.',
  FORGET_OK:       'Listo, ya lo olvidé.',
  CALENDAR_EMPTY:  'No tienes eventos para esa fecha.',
  CALENDAR_ERROR:  'No pude acceder a tu calendario ahora mismo.',
};
```

**`skill/src/responses/en-US.js`**
```javascript
module.exports = {
  LAUNCH:          "Hi, I'm Vori. How can I help you?",
  THINKING:        'One moment...',
  ERROR:           "I'm sorry, something went wrong. Please try again.",
  HELP:            'You can ask me anything, tell me to remember something, or check your calendar.',
  STOP:            'Goodbye.',
  REMEMBER_OK:     "Got it, I'll remember that.",
  REMEMBER_FAIL:   "I couldn't save that. Please try again.",
  FORGET_OK:       'Done, I forgot that.',
  CALENDAR_EMPTY:  "You don't have any events for that date.",
  CALENDAR_ERROR:  "I couldn't access your calendar right now.",
};
```

**`skill/src/responses/index.js`**
```javascript
const es = require('./es-ES');
const en = require('./en-US');

function getResponses(locale = 'es-ES') {
  return locale.startsWith('es') ? es : en;
}

module.exports = { getResponses };
```

---

### 3 · Sample utterances — both locales

**AskVoriIntent — es-ES**
```
"pregúntale a Vori {query}"
"dile a Vori {query}"
"pregunta {query}"
"{query}"
"quiero saber {query}"
"necesito saber {query}"
"oye Vori {query}"
```

**AskVoriIntent — en-US**
```
"ask Vori {query}"
"tell Vori {query}"
"{query}"
"I want to know {query}"
"what is {query}"
"hey Vori {query}"
```

**RememberIntent — es-ES**
```
"recuerda que {fact}"
"guarda que {fact}"
"no olvides que {fact}"
"quiero que sepas que {fact}"
"anota que {fact}"
```

**RememberIntent — en-US**
```
"remember that {fact}"
"don't forget that {fact}"
"keep in mind that {fact}"
"make a note that {fact}"
"store that {fact}"
```

**CalendarIntent — es-ES**
```
"qué tengo hoy"
"cuál es mi agenda de hoy"
"qué tengo mañana"
"mis eventos de hoy"
"mi calendario de hoy"
"qué hay en mi agenda"
```

**CalendarIntent — en-US**
```
"what's on my calendar today"
"what do I have today"
"what's my schedule"
"what do I have tomorrow"
"show me my calendar"
```

---

### 4 · Updated POST /query — add locale field

```json
// Request body — add locale field
{
  "text": "qué tengo mañana en el calendario",
  "userId": "FIREBASE_UID",
  "intent": "CalendarIntent",
  "locale": "es-ES"
}
```

Update all Skill handlers to pass locale:
```javascript
// In every handler, replace:
const response = await apiClient.query({ text, userId, intent });

// With:
const locale = getLocale(handlerInput);
const response = await apiClient.query({ text, userId, intent, locale });
```

---

### 5 · Updated prompt builder — locale-aware identity block

Replace the identity block in `promptBuilder.js`:

```javascript
function buildIdentityBlock(userProfile, requestLocale) {
  const lang = getLang(requestLocale || userProfile.preferredLocale || 'es-ES');
  const now = new Date();

  const dateStr = new Intl.DateTimeFormat(requestLocale || 'es-ES', {
    weekday: 'long', year: 'numeric', month: 'long', day: 'numeric'
  }).format(now);

  const timeStr = new Intl.DateTimeFormat(requestLocale || 'es-ES', {
    hour: '2-digit', minute: '2-digit', timeZone: userProfile.timezone || 'Europe/Madrid'
  }).format(now);

  // Always write the instruction in both languages so Claude is unambiguous
  return `
Eres Vori / You are Vori, the personal AI assistant of ${userProfile.name}.
Today is ${dateStr}. The time is ${timeStr} (${userProfile.timezone || 'Europe/Madrid'}).

LANGUAGE RULE — CRITICAL:
- The user's current locale is: ${requestLocale || 'es-ES'}
- ALWAYS respond in the SAME language the user spoke.
- If the user spoke Spanish → respond entirely in Spanish.
- If the user spoke English → respond entirely in English.
- Never mix languages in a single response.
- Keep voice responses to 1–3 sentences unless more detail is asked for.
`.trim();
}
```

---

### 6 · Calendar date formatting — locale-aware

Update `calendarService.js`:

```javascript
/**
 * Formats a calendar event for voice speech.
 * @param {Object} event - Google Calendar event object
 * @param {string} locale - 'es-ES' | 'en-US'
 * @returns {string} Human-readable event string
 */
function formatEventForSpeech(event, locale = 'es-ES') {
  const start = new Date(event.start.dateTime || event.start.date);

  const timeStr = event.start.dateTime
    ? new Intl.DateTimeFormat(locale, {
        weekday: 'long',
        hour: '2-digit',
        minute: '2-digit',
        hour12: locale === 'en-US',
      }).format(start)
    : new Intl.DateTimeFormat(locale, { weekday: 'long' }).format(start);

  return `${event.summary} — ${timeStr}`;
  // es-ES → "Reunión con Carlos — lunes a las 15:00"
  // en-US → "Meeting with Carlos — Monday at 3:00 PM"
}
```

---

### 7 · Firestore user profile — updated schema

```
users/{userId}:
  name:             "Andrés"
  timezone:         "Europe/Madrid"
  language:         null           // null = auto (uses Alexa locale)
                                   // "es" = always Spanish
                                   // "en" = always English
  preferredLocale:  "es-ES"        // NEW: default Alexa locale for this user
  model:            "claude-haiku-4-5"
  calendarConnected: true
  createdAt:        timestamp
```

**Language priority logic** (add to `promptBuilder.js`):
```javascript
function getResponseLanguage(requestLocale, userProfile) {
  // 1. Alexa request locale (most specific — what the user actually spoke)
  if (requestLocale) return requestLocale.startsWith('es') ? 'es' : 'en';
  // 2. User's explicit preference in Firestore
  if (userProfile.language) return userProfile.language;
  // 3. User's default locale preference
  if (userProfile.preferredLocale) return userProfile.preferredLocale.startsWith('es') ? 'es' : 'en';
  // 4. Hardcoded default
  return 'es';
}
```

---

### 8 · Web dashboard — language selector in Settings

Add to `/web/app/settings/page.js`:

```jsx
// Language preference section
<div>
  <label>Idioma de respuesta</label>
  <select value={profile.language || 'auto'} onChange={handleLanguageChange}>
    <option value="auto">Automático (detecta el idioma que hablas)</option>
    <option value="es">Español siempre</option>
    <option value="en">English always</option>
  </select>
  <p className="hint">
    "Automático" es lo recomendado — Vori responde en el idioma
    en que le hablas.
  </p>
</div>
```

---

### What does NOT change

| Component | Reason |
|---|---|
| Claude API calls | Claude handles ES + EN natively — no translation API, no language-specific model |
| Firestore documents | Language-agnostic storage — stores and retrieves any UTF-8 text |
| Firebase Auth | Language-agnostic |
| GCP Secret Manager | Language-agnostic |
| Cloud Run / Cloud Functions | Language-agnostic infrastructure |
| Personal facts storage | Stored as-is in whatever language you dictate them |

---

### Updated build order for multilingual

Add these tasks to SESSION 5 (Alexa Skill):

```
SESSION 5 — Alexa Skill handlers (updated prompt):
"Build the full Alexa Skill in /skill/src/ per the spec.
All 4 intents: Launch, AskVori, Remember, Calendar.
The skill MUST support both es-ES and en-US locales.
Create:
  - interactionModel/es-ES.json with Spanish sample utterances
  - interactionModel/en-US.json with English sample utterances
  - responses/es-ES.js, responses/en-US.js, responses/index.js
  - utils/locale.js with getLocale() and getLang()
Every handler must call getLocale(handlerInput) and pass locale to the API."
```

Add to SESSION 3 (prompt builder):
```
"The identity block must be locale-aware. Include buildIdentityBlock(userProfile, requestLocale)
that writes the LANGUAGE RULE instruction as specified in SPEC.md multilingual section.
Also include getResponseLanguage() with the 4-level priority fallback."
```
