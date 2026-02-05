# ClawKey Setup Guide

This guide walks you through setting up ClawKey from scratch, including creating API keys, configuring Telegram, installing dependencies, and completing device verification.

---

## 0) Get OpenAI API Key

### 0.1 Sign in to OpenAI

1. Open Chrome or Edge.
2. Go to: [https://platform.openai.com](https://platform.openai.com)
3. Sign in to your account.

### 0.2 Create an API Key

1. Open: [https://platform.openai.com/api-keys](https://platform.openai.com/api-keys)
2. Click **Create new secret key**.
3. Name it (example: `openclaw`).
4. Click **Create**.
5. Copy the key (format: `sk-...`).
6. Paste it into Notepad and keep it safe.

---

## 1) Get Telegram Bot Token (via BotFather)

### 1.1 Create a New Bot

1. Open Telegram.
2. Search for **@BotFather**.
3. Click **Start**.
4. Type:

```bash
/newbot
```

5. Enter a bot name (any name).
6. Enter a username that ends with `_bot` (example: `mypalm_test_bot`).

### 1.2 Copy the Token

BotFather will send:

```
Use this token to access the HTTP API:
123456789:AAxxxxxxxxxxxxxxxx
```

Copy the entire token and store it safely.

---

## 2) Install Node.js (LTS)

### 2.1 Download and Install

1. Go to [https://nodejs.org](https://nodejs.org)
2. Download the **LTS** version.
3. Install it (Next → Install → Finish).

### 2.2 Verify Installation

Open PowerShell and run:

```bash
node -v
npm -v
```

You should see version numbers.

---

## 3) Install OpenClaw

In PowerShell:

```bash
npm install -g openclaw@latest
```

Verify installation:

```bash
openclaw --version
```

---

## 4) Run OpenClaw Onboard

> This is where you enter the API Key and Bot Token.

### 4.1 Start the Wizard

```bash
openclaw onboard
```

### 4.2 Answer the Wizard Prompts

* **AI Provider** → select `OpenAI`
* **Auth method** → select `API Key`
* Enter OpenAI API Key → paste your `sk-...` key
* **Messaging platform** → select `Telegram`
* Enter Telegram Bot Token → paste the token
* Any remaining questions → choose Default / press Enter

---

## 5) Open `device.json` and Copy the `deviceId`

In PowerShell:

```bash
notepad $env:USERPROFILE\.openclaw\identity\device.json
```

Find:

```json
"deviceId": "..."
```

Copy only the value inside the quotes
