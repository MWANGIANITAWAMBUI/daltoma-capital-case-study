# Daltoma Capital AM — Private Investment Portal (Frontend)

**Live demo:** [daltoma-capital-am.vercel.app](https://daltoma-capital-am.vercel.app/)
**Role:** Frontend Engineer
**Stack:** TypeScript, React/Next.js, CSS

> Note: this is a client project for Daltoma Capital AM, a private wealth management firm. The live demo uses placeholder client data throughout — no real investor information is shown. The platform is frontend-complete and currently awaiting backend integration.

## Overview

Daltoma Capital AM needed a private client portal where investors can log in, track their portfolio performance, manage deposits and withdrawals, and access KYC and account documents. I built the entire frontend: authentication screens, the investment dashboard, the deposit/withdraw flow, a documents center, and the client profile view.

![Sign-in screen](screenshots/signin.png)

## What I built

- **Gated authentication** — a restricted sign-in screen for invited clients only, matching the private, invitation-only nature of the platform
- **Portfolio overview** — a dashboard summarizing total invested, returns earned, and current portfolio value, with day/week/month performance toggles

  ![Portfolio overview](screenshots/overview.png)

- **Investment detail view** — a dedicated "My Investment" page showing active fund positions, capital invested vs. current value, and performance broken down by week, month, and since inception

  ![My Investment page](screenshots/my-investment.png)

- **Deposit & withdraw flow** — the transaction interface clients use to add or remove funds from their investment
- **Document center** — a tabbed view for KYC verification certificates, agreements, and statements, each with view/download actions and a verification status badge

  ![Documents page](screenshots/documents.png)

- **Client profile** — account details and verification status, with guidance to contact a relationship manager for changes

  ![Client profile](screenshots/profile.png)

## Technical challenges

**Deposit/withdraw flow logic.** Getting the deposit and withdraw interactions right required carefully managing form states, validation, and confirmation steps for financial transactions where a mistake has real consequences — even though this is a frontend built ahead of live backend processing, the flow needed to behave exactly as it will once real money moves through it, with no gaps to patch later.

**Communicating invite-only access.** Because the platform is restricted to invited clients, I had to work through how to signal that clearly on the frontend without confusing or discouraging a legitimate visitor who hadn't received an invitation yet. That meant deciding what a non-invited visitor should see and do (a "Request Access" path rather than a dead end), and how directly to state the restriction on the sign-in screen itself, so the platform reads as exclusive and secure rather than broken or inaccessible.

**Matching the tone of a private financial product.** Unlike a consumer app, this platform needed to read as trustworthy and restrained — clear hierarchy between numbers that matter (portfolio value, returns) and secondary detail, consistent verification/status indicators (KYC Verified, Active, Verified documents) throughout, and no playful UI patterns that would undercut client confidence.

## Status

Frontend complete and deployed; backend integration in progress for live client data, real-time portfolio calculations, and transaction processing.
