# 8 free swaps for paid apps

**Easiest to start with:** Ollama, OpenWhispr, AppFlowy, Penpot and Cap. You download an app or open a website.
**Need more setup:** n8n and Documenso, if you host them yourself.

| Instead of | Try | Good for | Start here |
|---|---|---|---|
| ChatGPT | [Ollama](#1-ollama) | AI chat on your laptop | [Download](https://ollama.com/download) |
| ElevenLabs | [VoiceStudio](#2-voicestudio) | AI voices | [Download](https://github.com/debpalash/VoiceStudio/releases/latest) |
| Wispr Flow | [OpenWhispr](#3-openwhispr) | Dictation | [Download](https://github.com/OpenWhispr/openwhispr/releases/latest) |
| Notion | [AppFlowy](#4-appflowy) | Notes and projects | [Download](https://github.com/AppFlowy-IO/AppFlowy/releases) |
| Figma | [Penpot](#5-penpot) | Design | [Open in browser](https://design.penpot.app) |
| DocuSign | [Documenso](#6-documenso) | Signing documents | [Website](https://documenso.com) |
| Loom | [Cap](#7-cap) | Screen recording | [Download](https://cap.so/download) |
| Zapier | [n8n](#8-n8n) | Connecting apps | [Install guide](https://docs.n8n.io/hosting/installation/docker/) |

## 1. Ollama

1. Install it from [ollama.com/download](https://ollama.com/download).
2. Open Terminal (Mac) or PowerShell (Windows) and run `ollama run llama3.2:3b`.
3. Type your question.

Full walkthrough: [Run AI on your laptop with Ollama](run-ai-on-your-laptop-ollama.md)

## 2. VoiceStudio

1. Download the version for your computer from the [latest release](https://github.com/debpalash/VoiceStudio/releases/latest).
2. Open it, then pick and download a voice model in the app.
3. Type your text and create the audio.

**Know first:**
- On Intel Macs the app has to connect to VoiceStudio running on another computer. Apple Silicon Macs and Windows PCs (x64) can run it directly.
- The app is free, but the default voice model is licensed for **non-commercial use only**. For paid or client work, pick a model whose licence allows it.
- Only clone a voice if it's yours or you have the person's permission.

## 3. OpenWhispr

1. Download it from the [latest release](https://github.com/OpenWhispr/openwhispr/releases/latest) for Mac, Windows or Linux.
2. Choose a local model during setup if you want it free, with no account and no word limit.
3. Follow the [quickstart](https://docs.openwhispr.com/quickstart) to start dictating.

**Know first:** its own cloud service has a free weekly limit and paid plans.

## 4. AppFlowy

1. Download the desktop app from the [releases page](https://github.com/AppFlowy-IO/AppFlowy/releases) for Mac, Windows or Linux.
2. Open it and create your first page.
3. Add a board or a list for your projects.

## 5. Penpot

1. Go to [design.penpot.app](https://design.penpot.app) and create an account.
2. Start a new file and design in your browser.
3. Want it on your own server? Use the [self-host options](https://penpot.app/self-host).

## 6. Documenso

1. **Quickest:** sign up at [documenso.com](https://documenso.com), and check the current plan limits there.
2. **Host it yourself:** follow the official [Docker Compose guide](https://docs.documenso.com/docs/self-hosting/deployment/docker-compose).

**Know first:** self-hosting this one suits people who are comfortable with servers.

## 7. Cap

1. Download it from [cap.so/download](https://cap.so/download) for Mac, Windows or Linux.
2. Sign in or create an account.
3. Choose Instant Mode or Studio Mode and record.
4. Share the link, export the file, or keep it on your computer.

**Know first:** some cloud features are paid. You can also [host it yourself](https://cap.so/docs/self-hosting).

## 8. n8n

1. Install and open [Docker Desktop](https://www.docker.com/products/docker-desktop/).
2. In Terminal or PowerShell, run these two lines one at a time:

   ```
   docker volume create n8n_data
   docker run -it --rm --name n8n -p 5678:5678 -v n8n_data:/home/node/.n8n docker.n8n.io/n8nio/n8n
   ```

3. Open `http://localhost:5678` in your browser and create your account.

**Know first:** n8n is free to host yourself under its own "fair-code" licence, with some limits on commercial use. The hosted version is paid.

## Before you cancel anything

Export your data from the paid app first, and use the free one for a week alongside it.
