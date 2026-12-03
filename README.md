# Trove

![CI](https://github.com/Andy-J-B/Trove/workflows/CI/badge.svg?branch=main)
![Server Coverage](https://img.shields.io/badge/coverage-90%2B%25-brightgreen)
![Platform](https://img.shields.io/badge/platform-iOS-000000?logo=apple)

IOS App Store (mobile): https://apps.apple.com/ca/app/trove-wishlist-manager/id6759027450

*Overview of private repo*

Trove is a single place for everything you find online. Instead of scattering products across screenshots, bookmarks, notes, and platform-specific wishlists, Trove pulls it all into one organized, searchable library that acts as your source of truth.

Share a link from any app, snap a photo, pick from your gallery, paste a URL, or just type what you're looking for — Trove handles the rest. AI extracts the product details, assigns a category, and stores it. When you need to find something later, the AI Rummage assistant searches through everything you've ever saved using natural language, so you get results instantly instead of scrolling through old screenshots or digging through bookmarks.

It works with TikTok, YouTube Shorts, Instagram Reels, Facebook Reels, Pinterest, any website, your camera, and freeform text. iOS only.

The stack is a [React Native](https://reactnative.dev/) client built with [Expo](https://expo.dev/), an [Express](https://expressjs.com/) API backed by [PostgreSQL](https://www.postgresql.org/) and [Redis](https://redis.io/), and [Cloudflare Workers](https://workers.cloudflare.com/) for edge rendering.

## Architecture

```
┌─────────────┐      ┌─────────────────┐      ┌──────────────────┐
│  iOS App    │◄────►│  Express API    │◄────►│  PostgreSQL      │
│  Expo 54    │  WS  │  + Socket.IO    │      │  Prisma ORM      │
│  React 19   │      │  + BullMQ Jobs  │◄────►│  Redis           │
└──────┬──────┘      └────────┬────────┘      └──────────────────┘
       │                      │
       │                      ├──► Google Gemini (product extraction)
       │                      ├──► ScrapeCreators (video transcripts)
       │                      ├──► Cohere (embeddings + semantic search)
       │                      ├──► Cloudflare R2 (image storage)
       │                      └──► Firebase (push notifications)
       │
       └──► Cloudflare Workers (share pages, image proxy)
```

## Input Methods

| Method | Source | How it works |
|--------|--------|-------------|
| **Video links** | TikTok, YouTube Shorts, Instagram Reels, Facebook Reels | Transcript extraction via [ScrapeCreators](https://scrapecreators.com/), then [Gemini](https://ai.google.dev/) parses the transcript for products. Falls back to image analysis if transcript quality is low. |
| **Pinterest** | Pins and boards | Downloads the pin image and runs Gemini Vision directly — no transcript needed. |
| **Websites** | Any URL (Amazon, blogs, product pages) | Scrapes the page with [Cheerio](https://cheerio.js.org/), then Gemini extracts products from the page content. |
| **Camera** | In-app capture | Photo taken with back/front camera, zoom, flash, tap-to-focus. Image sent to Gemini Vision for OCR and product extraction. |
| **Gallery** | Photo library | Pick an existing image. Same Gemini Vision pipeline as camera. |
| **Quick Add** | Text input | Type up to 50 characters (e.g. "Nike Air Max 90 blue"). Gemini parses the brand, name, and category. |

Video platforms enforce a 3-minute duration limit and only accept short-form content (Shorts/Reels). Regular YouTube videos and Instagram posts are rejected.

## Techniques

- **AI extraction pipeline** — Video URLs go through transcript retrieval, then [Google Gemini](https://ai.google.dev/) parses the transcript to identify products with structured JSON output. A fallback chain handles cases where transcripts aren't available: yt-dlp metadata, web scraping with [Cheerio](https://cheerio.js.org/), then direct image analysis. Each extracted product includes a confidence score (0–1), and low-confidence or generic results are filtered out.

- **Semantic search (AI Rummage)** — Queries are embedded with [Cohere](https://cohere.com/) embed-v4.0, matched against product embeddings via PostgreSQL vector search, then synthesized with Cohere's reranker. Pagination after the first query pulls from cached vector results at zero additional cost.

- **Real-time sync with [Socket.IO](https://socket.io/)** — Product creation, queue progress, and collection updates push to connected clients over WebSocket. The server uses a [Redis adapter](https://socket.io/docs/v4/redis-adapter/) for horizontal scaling.

- **Background job processing** — [BullMQ](https://docs.bullmq.io/) runs three queues on Redis: text extraction (8 concurrency), image processing (5 concurrency), and video fallback (2 concurrency). Jobs include retry logic and progress updates broadcast to the client in real time.

- **Edge-rendered share pages** — Cloudflare Workers generate full HTML with [Open Graph](https://ogp.me/) and [Twitter Card](https://developer.twitter.com/en/docs/twitter-for-websites/cards/overview/abouts-cards) meta tags. Pages are responsive across mobile, tablet, and desktop using [backdrop-filter](https://developer.mozilla.org/en-US/docs/Web/CSS/backdrop-filter) for frosted glass nav, staggered [CSS animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_animations/Using_CSS_animations), and [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) support.

- **[Deep linking](https://developer.apple.com/documentation/xcode/defining-a-custom-url-scheme-for-your-app)** — Share pages detect iOS via user-agent and open the app through a `trove://` custom URL scheme. Desktop visitors see a fallback.

- **Image proxy worker** — A separate Cloudflare Worker streams HTTP images through HTTPS to satisfy [App Transport Security](https://developer.apple.com/documentation/bundleresources/information_property_list/nsapptransportsecurity). Zero-memory streaming with SSRF protection against private IP ranges and 7-day edge caching.

- **Offline queue** — The app queues share intents locally with [AsyncStorage](https://react-native-async-storage.github.io/async-storage/) when offline. A delayed flush mechanism processes the queue when connectivity returns.

## Stack

| Layer | Technology |
|-------|-----------|
| Mobile | [Expo](https://expo.dev/) 54 / [React Native](https://reactnative.dev/) 0.81 / [React](https://react.dev/) 19 |
| Navigation | [Expo Router](https://docs.expo.dev/router/introduction/) (file-based) |
| State | [Legend State](https://legendapp.com/open-source/state/) / [Zustand](https://zustand.docs.pmnd.rs/) / [TanStack Query](https://tanstack.com/query) |
| Auth | [BetterAuth](https://www.better-auth.com/) (email, OAuth, Apple Sign-In) |
| Animation | [React Native Reanimated](https://docs.swmansion.com/react-native-reanimated/) |
| Server | [Express](https://expressjs.com/) / [TypeScript](https://www.typescriptlang.org/) |
| Database | [PostgreSQL](https://www.postgresql.org/) / [Prisma](https://www.prisma.io/) ORM |
| Queue | [BullMQ](https://docs.bullmq.io/) / [Redis](https://redis.io/) |
| AI | [Google Gemini](https://ai.google.dev/) / [Cohere](https://cohere.com/) |
| Storage | [Cloudflare R2](https://developers.cloudflare.com/r2/) |
| Edge | [Cloudflare Workers](https://workers.cloudflare.com/) |
| Push | [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging) |
| Email | [Resend](https://resend.com/) |
| Fonts | [DM Sans](https://fonts.google.com/specimen/DM+Sans) / [DM Serif Display](https://fonts.google.com/specimen/DM+Serif+Display) (share pages) |
| CI | [GitHub Actions](https://github.com/features/actions) |

## Project Structure

```
trove/
├── app/                    # Expo Router file-based routes
│   ├── (tabs)/             # Tab navigation (home, rummage, camera, collections, categories)
│   ├── (auth)/             # Auth screens
│   ├── product/            # Product detail
│   └── collection/         # Collection detail
├── components/             # UI components (modals, cards, sheets)
├── hooks/                  # 30+ custom hooks (auth, mutations, websocket, camera, offline queue)
├── contexts/               # React Context (queue progress, websocket)
├── stores/                 # Zustand stores (modals, widgets, quick add)
├── constants/              # Types, colors, categories
├── util/                   # Helpers (share, logger, http client)
├── lib/                    # Auth client
└── assets/                 # Images and icons
server/
├── src/
│   ├── api/                # REST endpoints (products, collections, queue, assistant, share data)
│   ├── external/           # Third-party integrations (Gemini, Cohere, ScrapeCreators, yt-dlp)
│   ├── jobs/               # BullMQ processors (video, image, web scraping, cleanup)
│   ├── lib/                # Core libraries (auth, db, redis, websocket, R2, firebase)
│   └── utils/              # Helpers (validation, platform detection, error handling)
├── prisma/                 # Database schema and migrations
└── tests/                  # Jest test suite (534 tests)
workers/
├── share-redirect/         # Share page renderer (OG tags, deep links, responsive CSS)
└── image-proxy/            # HTTPS image proxy (ATS compliance, SSRF protection)
design/                     # .pen design files
docs/                       # Technical documentation
```

[server/src/external/](server/src/external/) holds integrations with five services, each with its own rate limiting and fallback logic.

[workers/share-redirect/](workers/share-redirect/) renders full HTML pages at the edge — no framework, just template literals and inline CSS.

## Data Model

Prisma manages 13 models: `User`, `Session`, `Account`, `Verification`, `Category`, `Product`, `Collection`, `CollectionProduct`, `QueueItem`, `ProductNote`, `ShoppingUrl`, `PushToken`, and `ApiKey`. The schema is in [server/prisma/schema.prisma](server/prisma/schema.prisma).

Products go through a quality pipeline: each AI extraction includes a confidence score (0–1), a generic flag, and mentioned context. Low-confidence and generic results are filtered before saving. 45 predefined categories cover fashion, beauty, home, electronics, sports, entertainment, food, wellness, and pets — users can also create custom categories.

## Code Quality

```bash
# Server — lint, format, and run 534 tests
cd server && npm run check && npm test

# Mobile — lint and format
cd trove && npm run check

# Workers — type check
cd workers/share-redirect && npx tsc --noEmit
```

CI runs on every pull request via [GitHub Actions](.github/workflows/ci.yml). Server tests require 70% minimum coverage across statements, branches, functions, and lines.

## License

MIT
