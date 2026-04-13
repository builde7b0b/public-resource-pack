# Public Resource Pack

A curated set of developer-facing resources, checklists, and marketing notes. Organized by topic for easy scanning and future expansion.

## Table of Contents

- [Overview](#overview)
- [Security](#security)
  - [Vercel + Next.js Security Checklist](#vercel--nextjs-security-checklist)
- [Architecture](#architecture)
  - [Recommended Architecture (Lightweight SaaS)](#recommended-architecture-lightweight-saas)
- [Marketing](#marketing)
  - [Marketing: Infinimvp (SaaS)](#marketing-infinimvp-saas)
  - [Software Engineer Hashtag Sets](#software-engineer-hashtag-sets)
- [Design](#design)
  - [Go-To Colors for Web Design](#go-to-colors-for-web-design)
- [Publishing Checklist](#publishing-checklist)
- [Safety Note](#safety-note)

## Overview

This repo is designed to be GitHub-ready and safe to share publicly.

## Security

### Vercel + Next.js Security Checklist

Path: `security/vercel-security-checklist.md`

## Architecture

### Recommended Architecture (Lightweight SaaS)

Path: `architecture/architecture-guidelines.md`

## Marketing

### Marketing: Infinimvp (SaaS)

Path: `marketing/marketing-saas.md`

### Software Engineer Hashtag Sets

Path: `marketing/marketing-hashtags-softwareengineer.md`

## Design

### Go-To Colors for Web Design

Path: `design/go-to-colors.md`

## Publishing Checklist

Rules I follow before any public push:

- Remove credentials, API keys, tokens, cookies, or session data.
- Replace any login details with `[REDACTED]`.
- Check for private URLs or invite links and sanitize if needed.
- Search for common secret patterns (`api_key`, `token`, `secret`, `password`, `bearer`).
- Confirm all files are safe to publish in a public repo.
- Commit in small, traceable steps with clear messages.

See `PUBLISHING_RULES.md` for the full checklist.

## Safety Note

Anything involving credentials, private links, or sensitive operational details should stay out of this repo. If you need a private version of any doc, keep it in a separate, non-public folder or repo.
