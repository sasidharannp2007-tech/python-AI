# Ollama Local AI — Windows Installation & Setup Guide

A beginner-friendly, step-by-step guide to install **Ollama** on Windows, download a local AI model, and call it from Python in VS Code.

---

## 1. Requirements

- Windows 10 or Windows 11 (64-bit)
- **8 GB RAM minimum** (close heavy apps when running models)
- Around **3–5 GB of free disk space** (for Ollama + one small model)
- Internet connection (only needed to download Ollama and the model; after that, it runs **offline**)
- Python 3.10+ (for calling Ollama from Python scripts)

---

## 2. Install Ollama on Windows

### Option A — Download the installer (Recommended)

1. Go to [https://ollama.com/download](https://ollama.com/download).
2. Click **Download for Windows**.
3. Run the downloaded `OllamaSetup.exe` file.
4. Click **Install** and wait for it to finish.
5. Ollama will start automatically and appear in the Windows system tray (bottom-right).

### Option B — Install with `winget` (PowerShell)

```powershell
winget install --id Ollama.Ollama -e --source winget
```

---

## 3. Verify the Installation

Open a **new** terminal (PowerShell or Command Prompt) in VS Code and run:

```powershell
ollama --version
```

If a version number is printed, Ollama is installed correctly.

You can also check that the local Ollama server is running by opening this URL in your browser:

```text
http://localhost:11434
```

You should see: **`Ollama is running`**

---

## 4. Download a Local Model

For an **8 GB RAM** laptop, start with a lightweight model. Do not download multiple large models at once.

### Recommended starter model: `llama3.2:3b` (~2 GB)

```powershell
ollama pull llama3.2:3b
```

### Lighter alternative: `qwen2.5:1.5b` (~1 GB)

```powershell
ollama pull qwen2.5:1.5b
```

| Model | Approx. Size | Best For |
|---|---:|---|
| `qwen2.5:1.5b` | ~1 GB | Fastest on 8 GB RAM |
| `llama3.2:3b` | ~2 GB | Best balance of quality & speed |
| `qwen2.5:3b` | ~2 GB | Good alternative if memory allows |
| `7B / 8B` models | 4–6+ GB | **Not recommended** on 8 GB RAM |

---

## 5. Run the Model in the Terminal

Start an interactive chat with your downloaded model:

```powershell
ollama run llama3.2:3b
```

Try asking a question:

```text
Explain Python functions with one simple example.
```

Type `/bye` to exit the chat.

---

## 6. Useful Ollama Commands

| Command | What it does |
|---|---|
| `ollama list` | Show all downloaded models |
| `ollama ps` | Show models currently loaded in memory |
| `ollama stop llama3.2:3b` | Unload a model from RAM |
| `ollama rm llama3.2:3b` | Delete a model to free disk space |
| `ollama pull <model>` | Download a new model |

---

## 7. Call Ollama from Python

### Step 1 — Activate your virtual environment

In PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

*(If PowerShell blocks scripts, run `Set-ExecutionPolicy -ExecutionPolicy Bypass -Scope Process` first.)*

### Step 2 — Install the `ollama` Python package

```powershell
python -m pip install ollama
```

### Step 3 — Create and run a Python example

Create a file named `local_ollama_demo.py`:

```python
import ollama

response = ollama.chat(
    model="llama3.2:3b",
    messages=[
        {
            "role": "system",
            "content": "You are a friendly AI tutor."
        },
        {
            "role": "user",
            "content": "Explain RAG in simple terms."
        }
    ]
)

print("LOCAL OLLAMA AI RESPONSE:")
print(response["message"]["content"])
```

Run it:

```powershell
python local_ollama_demo.py
```

---

## 8. 8 GB RAM Performance Tips

- Run **only one** local model at a time.
- Close extra browser tabs and heavy apps while chatting.
- Run `ollama stop llama3.2:3b` when you are done to free RAM.
- If the laptop feels slow, switch to `qwen2.5:1.5b`.

---

## 9. Troubleshooting

| Problem | Fix |
|---|---|
| `ollama` is not recognized | Restart VS Code / open a new terminal after installing Ollama. |
| Connection refused (`localhost:11434`) | Open the **Ollama** app from the Windows Start menu to start the service. |
| Model not found | Run `ollama pull llama3.2:3b` first. |
| `ModuleNotFoundError: No module named 'ollama'` | Activate `.venv`, then run `python -m pip install ollama`. |
| Laptop slows down or freezes | Stop the model (`ollama stop llama3.2:3b`) and try `qwen2.5:1.5b`. |

---

## 10. Official Links

- Download Ollama: [https://ollama.com/download](https://ollama.com/download)
- Documentation: [https://docs.ollama.com/](https://docs.ollama.com/)
- Model Library: [https://ollama.com/library](https://ollama.com/library)
