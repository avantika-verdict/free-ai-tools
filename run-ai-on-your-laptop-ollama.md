# Run AI on your laptop with Ollama

Ollama is a free, open-source app that runs AI models on your own computer. No subscription needed.

## What you need

| | |
|---|---|
| **Mac** | macOS 14 (Sonoma) or newer, Apple Silicon or Intel |
| **Windows** | Windows 10 (22H2) or newer |
| **Free space** | About 2 GB for the model in this guide. On Windows, also allow at least 4 GB for the app |
| **Internet** | Only for downloading |

## Step 1: Install Ollama

1. Go to [ollama.com/download](https://ollama.com/download) and download the version for your computer.
2. **Mac:** open the file and drag Ollama into Applications. **Windows:** run `OllamaSetup.exe`.
3. Open Ollama. On a Mac, allow it to add its command line tool if it asks.

## Step 2: Download and start a model

Open **Terminal** (Mac) or **PowerShell** (Windows), paste this line and press Enter:

```
ollama run llama3.2:3b
```

The first time, it downloads Llama 3.2, a 2 GB model made by Meta. After that it starts from your own disk.

## Step 3: Ask your first question

When you see `>>>`, type a question and press Enter:

```
>>> Explain RAM like I'm 10
```

To leave the chat, type `/bye`. To come back, run the line from Step 2 again.

## Prompts for everyday things

Swap the part in [brackets] for your own text.

- **Email:** `Rewrite this email so it sounds friendlier: [your email]`
- **Notes:** `Summarise these notes in 5 lines: [your notes]`
- **Planning:** `Make a simple plan for my day. I need to: [your tasks]`
- **Learning:** `Explain this in simple words: [your topic]`
- **Ideas:** `Give me 10 caption ideas for a post about [your topic]`

To paste text with several lines, put `"""` before and after it.

## Useful commands

| Command | What it does |
|---|---|
| `ollama ls` | Shows the models you've downloaded |
| `ollama pull llama3.2:1b` | Downloads a smaller version (1.3 GB), a good pick for older laptops |
| `ollama rm llama3.2:3b` | Deletes a model and frees the space |

## Common problems

- **"command not found" or "not recognized":** open the Ollama app once, then close and reopen Terminal or PowerShell.
- **Answers are slow:** close other heavy apps, or use the smaller model: `ollama run llama3.2:1b`.
- **Not enough space:** remove models you don't use with `ollama rm` and the model's name.

## Is it private?

With a model on your own computer, like this one, Ollama says it doesn't see your prompts or data. Ollama also offers optional cloud models, and those do run on its servers.

## Official links

[Download](https://ollama.com/download) · [Llama 3.2 model page](https://ollama.com/library/llama3.2) · [FAQ](https://docs.ollama.com/faq) · [GitHub](https://github.com/ollama/ollama)
