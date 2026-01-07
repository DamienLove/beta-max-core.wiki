# Beta Max Overview

**Beta Max** is a retro-futuristic platform that turns beta testing into a competitive, AI-augmented game for power users. It unifies Play Store betas, multi-account identities, and repository automation into a single web and mobile experience.

## Vision

Beta Max reclaims the dead tech name "Betamax" and remixes it as **Maximum Beta** access for testers who want tomorrow's features today. Instead of treating testers as unpaid QA, the platform treats them as Recon Agents directing the evolution of apps with signal-rich feedback.

## Core Loop

- Briefing: Read the app's **Manifest** (what the app is, what's in scope, and known limitations) before testing.
- Scan: Search **The Archives** (public anomaly logs) to avoid duplicates and understand current issues.
- Log: File an **Anomaly Log** with structured device, build, and context data that can flow straight into the app's repo.
- Score: Earn or lose reputation based on the quality and uniqueness of each submission.

Valid, well-documented anomalies raise a tester's rank and unlock higher tiers of access and rewards, while duplicates or "intended behavior" reports incur penalties.

## Multi-Identity & Beta Discovery

- Single master account with internal linking of multiple Google identities (personal, work, dedicated tester email).
- Scanner that enumerates all Play Store beta registrations across linked accounts and surfaces them in one **My Betas** dashboard.
- Support for web-only/internal tests so PC users on Chrome, macOS, Windows, and Linux can participate through the browser app.

This gives serious testers a single pane of glass for everything they are testing, regardless of which Google account they used to enroll.

## Reputation, Bounties, and Challenges

- **Vector Points (VP):**  
  - Positive VP for valid anomalies and critical issues.  
  - Negative VP for duplicates, non-bugs, or "this is a feature" reports.

- **Pre-monetization Challenge Layer:**  
  Testers are motivated to keep their VP high via leaderboards, seasonal ranks, and app-specific ladders before money enters the picture.

- **Bounties & Retainers (Opt-in for devs):**  
  - Apps can attach cash bounties to specific anomaly classes (critical, performance, UX).
  - Developers can scout high-accuracy testers and offer ongoing retainers to keep them focused on their products.

This structure rewards diligence and pattern recognition instead of brute-force spamming bug forms.

## Developer Controls & Repo Integration

- Connect GitHub, GitLab, or Bitbucket repositories per app project.
- Anomaly submissions generate structured JSON that can open Issues automatically and trigger CI/CD workflows or AI agents (auto-triage, suggested fixes, or draft PRs).
- **Visibility controls:**  
  - Public anomalies go into The Archives, visible and searchable by testers.  
  - Redacted anomalies stay private for security or sensitive issues.

Developers keep full control over what is visible while still leveraging community testers to reduce noise and duplicates.

## Interface & Modes

### Deck (Visual Mode)

- Synthwave / cyberpunk-inspired interface with CRT scanlines, neon accents, and monospace typography.
- Card-based **Missions** representing apps, builds, and focused test scenarios (for example, "Test the new party system in v0.9.3").
- Feature Spotlight panel per build that:  
  - Lists new features.  
  - Bold highlights experimental features that may be removed if they test poorly.  
  - Provides explicit "How to test this" steps.

### Terminal (Command Line Mode)

- In-browser CLI with commands like `help`, `scan`, `manifest`, `archives`, and `log`.
- Boot sequence and prompts styled as a retro system console, with lore-style nods to "Architect: Damien Nichols".
- Fast workflows for power users: keyboard-only navigation, scripted test flows, and quick anomaly logging.

## Query Core & BMQL

The **Query Core** is an AI-assisted console for exploring issues, test data, and repo metadata using a custom **Beta Max Query Language (BMQL)**.

- Users type natural language such as:  
  - "Show me open critical anomalies on Android 15 for build 0.9.3."  
- The system:  
  - Translates this to BMQL (and shows the query).  
  - Executes it against the bug/archive backend.

Over time, testers pick up query patterns (BMQL, SQL-style filters, JIRA-like syntax) by seeing their natural language converted into structured queries. This turns Beta Max into a stealth training ground for database and issue-query skills.

## Platform Shape

- Primary experience: responsive **web app** accessible from Chrome, Safari, Edge, and Firefox on any OS.
- Secondary clients: Android/iOS shells that wrap the web experience while adding Play Store integration and native telemetry where allowed.
- Single sign-in into Beta Max; an internal account vault holds and manages linked Google identities and other tester handles.