<div align="center">

# Wingman

**Plan the trip, split the costs, sort the visas and meet other travellers**

![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose-47A248?logo=mongodb&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)

</div>

---

## Overview

Wingman is a travel companion on the web. It keeps a whole trip in one place: the route, the budget, the travel documents and the people you share activities with. An AI assistant suggests ideas, forecasts costs and reads receipts.

## Features

| Area | What you can do |
|---|---|
| **Trips** | Create trips with dates, a budget and collaborators |
| **Itineraries** | Build a route city by city, with transport and stays |
| **Trip planning** | Get an AI cost forecast for a destination, and keep a history |
| **Budget** | Set a monthly budget by category from a template |
| **Expenses** | Record spending, scan a receipt, see analytics and export the data |
| **Visa manager** | Compare entry rules, store documents and see which ones expire soon |
| **Visa community** | Share tips, comment and mark posts as helpful |
| **Activities** | Create or join activities and talk in real time |
| **Map** | Explore places on an interactive map |
| **Assistant** | Chat with an AI travel assistant |
| **Account** | Sign in with email or Google, edit the profile and avatar |

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    UI["React pages<br/>Tailwind CSS"]
    MAP["Leaflet map"]
    SIO["Socket.IO client"]
  end
  subgraph Server["Next.js 15"]
    R["API routes<br/>src/app/api"]
    AUTH["Better Auth"]
    WS["Socket.IO server<br/>server.js"]
  end
  DB[("MongoDB")]
  G["Google Gemini"]
  GO["Google sign-in"]
  EXT["OpenWeather<br/>OpenTripMap"]
  UI --> R
  UI --> AUTH
  MAP --> EXT
  SIO <--> WS
  R --> DB
  R --> G
  R --> EXT
  AUTH --> DB
  AUTH --> GO
```

### Scanning a receipt

```mermaid
sequenceDiagram
  actor U as User
  participant W as Wingman
  participant G as Gemini
  participant D as MongoDB
  U->>W: photo of a receipt
  W->>G: POST /api/scan-receipt reads it
  G-->>W: amount and details
  W-->>U: expense ready to check
  U->>W: confirm
  W->>D: POST /api/expenses
```

### Talking in an activity

```mermaid
sequenceDiagram
  participant A as Traveller A
  participant S as Server
  participant B as Traveller B
  A->>S: join-activity
  B->>S: join-activity
  A->>S: send a message
  S->>S: save it in MongoDB
  S-->>B: new message, live
```

## Data model

```mermaid
erDiagram
  USER ||--o{ TRIP : creates
  USER ||--o{ ITINERARY : plans
  TRIP |o--o{ ITINERARY : "is detailed in"
  USER ||--o{ BUDGET : sets
  USER ||--o{ EXPENSE : records
  BUDGET |o--o{ EXPENSE : tracks
  USER ||--o{ VISA_DOCUMENT : stores
  USER ||--o{ VISA_POST : writes
  TRIP {
    ObjectId id PK
    string creatorId FK
    string destination
    date startDate
    date endDate
    float budgetEstimate
  }
  ITINERARY {
    ObjectId id PK
    string userId FK
    string tripId FK
    string name
    float totalEstimatedCost
  }
  BUDGET {
    ObjectId id PK
    string userId FK
    float totalMonthly
    string template
    date month
  }
  EXPENSE {
    ObjectId id PK
    string userId FK
    ObjectId budgetId FK
    float amount
    string category
    date date
  }
  VISA_DOCUMENT {
    ObjectId id PK
    string userId FK
    string type
    string country
    date expiryDate
  }
  VISA_POST {
    ObjectId id PK
    string userId FK
    string title
    string country
    int helpful
  }
  COUNTRY_REQUIREMENT {
    ObjectId id PK
    string countryCode UK
    boolean visaRequired
    int maxStay
    int complexityScore
  }
```

Expense categories are Accommodation, Food, Transport, Social and Miscellaneous.

## API overview

| Area | Routes |
|---|---|
| Sign-in | `/api/auth/*` |
| Trips | `/api/trips`, `/api/trips/[id]`, `/api/trip-planning/forecast` |
| Itineraries | `/api/itineraries`, `/api/itineraries/[id]`, `/api/locations/search` |
| Money | `/api/budget`, `/api/expenses`, `/api/expenses/analytics`, `/api/expenses/export`, `/api/scan-receipt` |
| Visas | `/api/countries/*`, `/api/documents`, `/api/documents/[id]`, `/api/documents/expiring` |
| Community | `/api/visa-posts`, `/api/visa-posts/[id]/comments`, `/api/visa-posts/[id]/helpful` |
| Activities | `/api/activities`, `/api/activities/[id]/join`, `/api/activities/[id]/messages`, `/api/activities/suggestions` |
| Assistant | `/api/chat` |
| Profile | `/api/user/profile`, `/api/user/stats`, `/api/user/upload-avatar` |

## Getting started

**You need:** Node.js 20 or newer and a MongoDB database.

```bash
git clone https://github.com/Emna147/wingman.git
cd wingman
npm install
npm run dev2
```

Open `http://localhost:3000`.

| Command | Purpose |
|---|---|
| `npm run dev` | Next.js only. Live chat is off |
| `npm run dev2` | Next.js and Socket.IO. Live chat is on |
| `npm run build`, `npm start` | Production build and start |
| `npm run lint` | Check the code |

### Environment

Create a `.env` file in the project folder. **Never commit it.**

| Variable | Purpose |
|---|---|
| `MONGODB_URI` | MongoDB address |
| `BETTER_AUTH_SECRET` | Long random value used to sign sessions |
| `BETTER_AUTH_URL`, `NEXT_PUBLIC_BETTER_AUTH_URL` | Address of the app |
| `NEXT_PUBLIC_APP_URL` | Address allowed to use live chat |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google sign-in |
| `GEMINI_API_KEY`, `GOOGLE_AI_API_KEY`, `GEMINI_MODEL_NAME` | AI features |
| `OPENTRIPMAP_API_KEY` | Places |
| `NEXT_PUBLIC_OPENWEATHER_API_KEY` | Weather |

Names that start with `NEXT_PUBLIC_` are visible to every visitor, so never put a secret in them.

More help: [`DEPLOYMENT.md`](DEPLOYMENT.md) and [`TRIP_PLANNING_SETUP.md`](TRIP_PLANNING_SETUP.md).

## Project structure

```text
src/
  app/(admin)/             Pages for signed-in users
  app/(full-width-pages)/  Sign-in, sign-up and error pages
  app/api/                 API routes
  components/              Interface, by feature
  lib/ai/                  Prompts and suggestions
  lib/db/models/           Mongoose models
  lib/auth.ts              Better Auth settings
server.js                  Next.js with Socket.IO
```

## Roadmap

- [ ] Move `NEXT_PUBLIC_GEMINI_API_KEY` to the server
- [ ] Remove the test, seed and debug routes before production
- [ ] Merge the two trip models into one
- [ ] Add automated tests

## Credits

The interface is based on [TailAdmin Next.js](https://tailadmin.com), released under the MIT License.
