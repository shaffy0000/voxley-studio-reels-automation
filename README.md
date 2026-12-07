# Voxley Studio: Instagram Reels Autopilot

**A self-hosted app that schedules and auto-posts Instagram Reels across many pages, writes captions with Claude, and keeps its own long-term analytics.**

> 🔒 Source code is private. This repository is a showcase of the project.

![Today dashboard](screenshots/02-today-dashboard.png)

## Overview

Voxley Studio runs a portfolio of Instagram pages on autopilot. You upload folders of vertical videos (or let another machine drop finished clips into an S3 folder), map them to a page, and the app plans each page's queue against its posting schedule, publishes through the Instagram Graph API at the right minute, and collects insights every few hours.

Captions are written by **Claude**, which looks at frames from the video (plus an optional speech transcript) and writes in each page's own tone. The whole app is a single-admin tool with mandatory two-factor sign-in, designed to be deployed on one small server with Docker.

## Key features

**Publishing and scheduling**
- Per-page posting schedules: reels per day, time slots, days of week, timezone, optional time jitter and a warm-up mode for new accounts.
- Automatic queue planner that re-plans every page hourly and keeps **series parts in order** (Part 1, 2, 3...).
- Drag-and-drop **calendar** (day / week / month) across all pages, with free slots shown.
- Publisher runs every minute with publish locks, retries and a "Post now" override; optional hashtags in the first comment.

**Uploads and media**
- Resumable uploads (tus) of whole folders from desktop or individual videos from a phone; `captions.json` or `partNN.txt` sidecars for ready-made captions.
- Media checks with ffprobe (codec, size, duration), faststart, thumbnails and duplicate detection by file hash.
- **Clip sources (S3)**: clips that appear in a bucket folder are imported automatically, optionally **screened by Claude** against a rule (for example "English gameplay only") before they reach a page.

**AI captions**
- Claude via Amazon Bedrock or the Claude API; model selectable in Settings (Opus, Sonnet or Haiku).
- Captions built from 4 frames of the video and an optional OpenAI transcription, following each page's tone, language, hashtag count, fixed ending line and extra instructions.
- Review mode (approve each caption) or auto-approve per page; failed captions are retried automatically.

**Analytics and monitoring**
- Followers, reach, views and per-reel insights collected every 6 hours and kept forever as snapshots.
- Dashboards for follower growth, views per day, page comparison, top reels, **best posting times heatmap** and series performance.
- Alerts (queue under 3 days, series almost finished, token expiring, disk usage) in-app and via Telegram, plus a weekly summary.
- Server health page: CPU, memory, disk, containers, queues and backup status.

**Security**
- Single admin with argon2id passwords, **mandatory TOTP 2FA** and one-time backup codes; lockout after repeated failures.
- Server-side sessions in `__Host-` cookies, CSRF double-submit tokens and same-origin checks on every mutating request.
- Instagram tokens, API keys and 2FA secrets encrypted at rest with AES-256-GCM; audit log of every change.
- Automatic Instagram token refresh, nightly database backups with retention, and archival/cleanup of posted videos.

## Tech stack

![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-BullMQ-DC382D?logo=redis&logoColor=white)
![Claude](https://img.shields.io/badge/AI-Claude-D97757?logo=anthropic&logoColor=white)
![Instagram](https://img.shields.io/badge/Instagram-Graph_API-E4405F?logo=instagram&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

- **Web:** Next.js 16 (App Router) + React 19, Tailwind CSS 4, dnd-kit, Uppy + tus for resumable uploads, installable PWA
- **Worker:** Node.js + BullMQ on Redis for publishing, media probing (ffmpeg/ffprobe), captions, insights, alerts, token refresh and cleanup
- **Data:** PostgreSQL 16 with Prisma 7 (npm workspaces monorepo: `apps/web`, `apps/worker`, `packages/db`, `packages/shared`)
- **AI:** Claude (Anthropic SDK / Bedrock) for captions and clip screening, optional OpenAI transcription
- **Ops:** Docker Compose (Caddy for HTTPS, web, worker, Postgres, Redis), GitHub Actions CI/CD to a private container registry, Vitest unit tests

## Screenshots

| | |
|---|---|
| ![Login](screenshots/01-login.png) **Sign-in** (password + mandatory 2FA) | ![Today](screenshots/02-today-dashboard.png) **Today**: next reel, activity rings, pages |
| ![Calendar](screenshots/03-calendar.png) **Calendar**: every page on one drag-and-drop timeline | ![Analytics](screenshots/04-analytics.png) **Analytics**: growth, comparison, top reels, best times |
| ![Reels](screenshots/05-reels-queue.png) **Reels** queue, caption review and history | ![Page settings](screenshots/06-page-schedule-and-captions.png) **Page** schedule and caption style |

<sub>Screenshots taken from a local build with fictional demo pages and generated sample data.</sub>

## Architecture / how it works

```mermaid
flowchart LR
    A["Admin browser<br/>(PWA)"] -->|HTTPS| C["Caddy"]
    C --> W["Next.js web<br/>UI + API + tus uploads"]
    W --> PG[("PostgreSQL<br/>Prisma")]
    W -->|enqueue| R[("Redis")]
    R --> K["BullMQ worker"]
    K --> PG
    K -->|publish, insights,<br/>token refresh| IG["Instagram Graph API"]
    K -->|captions, screening| CL["Claude"]
    S3["S3 clip sources"] --> K
    K --> TG["Telegram alerts"]
    IG -->|fetches video| C
```

1. Videos are uploaded (or imported from S3), probed with ffprobe and stored privately.
2. Claude drafts a caption from video frames and the transcript; the admin approves it or the page auto-approves.
3. The planner assigns each ready reel to the page's next free slot, keeping series in order.
4. Every minute the worker publishes due reels: it exposes the file through a short-lived random URL, creates the Instagram media container, waits for processing and publishes.
5. Every 6 hours the worker collects account and per-reel insights for the analytics pages and raises alerts when something needs attention.

## Status

In daily use on a private self-hosted server, with automated CI/CD deploys. Instagram is supported today; the data model is prepared for YouTube as a second platform.
