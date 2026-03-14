# Setup Guide

## Purpose
This page documents how to set up and run the project locally from scratch.

## Prerequisites
Make sure the following are installed:
- Node.js
- npm
- Git
- VS Code
- A modern browser such as Chrome

## Fresh Start Deployment Direction

This project will be restarted with a clean setup while keeping the same custom domain.

### Selected Direction
- Source control: GitHub
- Frontend framework: React + Vite + TypeScript
- Frontend hosting: Cloudflare Pages
- Custom domain: existing purchased domain
- IDE workflow: VS Code + Codex

### Planned Deployment Flow
1. Code is pushed to GitHub
2. Cloudflare Pages is connected to the GitHub repository
3. Cloudflare automatically builds and deploys the frontend
4. The custom domain points to the Cloudflare Pages project

### Important Notes
- Do not delete the old domain setup blindly
- First inspect current Cloudflare and DNS setup
- Keep the same domain, but rebuild the app and deployment path cleanly
- Old hosting/project settings should only be removed after the new setup is understood

### Build Assumption
For the React frontend, expected build setup will be:
- Build command: `npm run build`
- Output directory: `dist`

### Tooling Workflow
- VS Code will be the main development editor
- Codex extension will be used inside VS Code
- GitHub Wiki will store project documentation and learning notes

## Recommended Checks
Run these commands to verify installation:

```bash
node -v
npm -v
git --version

