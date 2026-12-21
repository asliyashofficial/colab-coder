<div align="center">

# MADE BY **ASLIYASH**
### [▶ Subscribe on YouTube — youtube.com/@asliyash](https://youtube.com/@asliyash)

[![Subscribe on YouTube](https://img.shields.io/badge/YouTube-Subscribe%20to%20%40asliyash-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@asliyash)
[![Open In Colab](https://img.shields.io/badge/Open%20In-Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/drive/1HigMrtbYtovtWvvRYT6hs20NbOqhQEXR)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

---

# ⚡ Qwen3-Coder Private API Server
**Turn a free Google Colab T4 GPU into your own private, API-key-protected OpenAI-compatible AI server.**

*Zero PC installation • 1-Time Drive Setup (~195 MB) • Unique Key Per User • Zero Compiling*

</div>

---

## What is this?

This repo gives you a single, beginner-friendly Google Colab notebook (**`Qwen3-Coder-API.ipynb`**) that runs **Qwen3-Coder** on a **free Colab T4 GPU (15 GB VRAM)** and exposes it as a secure **OpenAI-compatible HTTPS endpoint** (`/v1/chat/completions`, `/v1/models`).

Use it from **Cursor**, **Cline**, **Continue**, **Python (`openai` SDK)**, `curl`, or any OpenAI-compatible app — **nothing gets installed on your computer.**

---

## ✨ Features

| Feature | Why it matters |
| :--- | :--- |
| **🪶 Tiny Drive Usage (~195 MB)** | Only the prebuilt CUDA `llama-server` binary and your small `config.json` are saved in *your* Google Drive (`MyDrive/colab-qwen-coder/`). The **13.3 GB** model stays on temporary Colab disk so your 15 GB Drive stays clean. |
| **🔑 Unique Private API Key** | On your first run, a fresh `sk-colab-...` key is auto-generated and saved in **your own** Drive. Every person who copies the notebook automatically gets their own separate private key. |
| **🚀 Zero Compiling** | Uses a prebuilt CUDA 12.8 `llama-server` binary cached once in your Drive — skips the 20-minute compile completely. |
| **🌐 Permanent URL (Optional)** | Add a free static domain from [ngrok](https://dashboard.ngrok.com/) once in **Step 3** and keep the **exact same Base URL** on every future restart. *(Otherwise it falls back automatically to a free temporary `trycloudflare.com` URL.)* |
| **🔒 Auth-Protected** | Every API request requires `Authorization: Bearer <API_KEY>` — unauthorized calls are blocked with HTTP `401`. |
| **🛑 Clean Save & Disconnect** | **Step 5** stops background processes, flushes Google Drive safely, and releases the T4 GPU cleanly. |

---

## 🤖 Included Model Presets (Free T4 GPU)

| Preset | Model | Quant | Approx. Size | Context | Best for |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`30b-q3ks`** *(default)* | `Qwen3-Coder-30B-A3B-Instruct` | `Q3_K_S` | ~13.3 GB | `8,192` | **Smarter brain** — 30B MoE (~3.3B active) at fast speed on single-file/focused tasks |
| **`8b-q4km`** | `Qwen3-8B` | `Q4_K_M` | ~5.0 GB | `32,768` | **Larger memory** — fast dense model with huge context headroom |

Switch anytime in **Step 3**.

---

## 🚀 Quick Start (How to Use)

1. Click **Open In Colab** above (or open `Qwen3-Coder-API.ipynb` from this repo in Google Colab).
2. Click **`File` → `Save a copy in Drive`** so you get your own private copy.
3. Select the free GPU: **`Runtime` → `Change runtime type` → `T4 GPU` → `Save`**.
4. Run **Step 1** — confirms your `Tesla T4` GPU and free disk space.
5. Run **Step 2** — click **Allow** when Google Drive asks for access.
   - First run takes **~3–4 minutes** (caches `llama-server` in your Drive + downloads model to `/content/models/`).
   - Starts the server and prints your **`MODEL`**, **`BASE URL`**, **`CONTEXT`**, and **`API KEY`**.
6. *(Optional)* Use **Step 3** to set a custom/regenerated API key, add a permanent **ngrok** URL, or switch models.
7. *(Optional)* Run **Step 4** to verify GPU VRAM, `/health`, `401` auth lock, `/v1/models`, and a live generation test.
8. *(When done)* Run **Step 5** to stop the server, flush Drive safely, and cleanly disconnect the T4 runtime.

> **Next time you open your copy:** Just make sure **T4 GPU** is selected and run **Step 2** — your saved API key, settings, and cached server load automatically!

---

## 🌐 Optional: Get a Permanent Base URL (Free)

By default, **Step 2** uses a free Cloudflare quick tunnel (`https://*.trycloudflare.com/v1`), which changes each time you restart Colab.

For a **permanent URL that never changes**:
1. Create a free account at [dashboard.ngrok.com](https://dashboard.ngrok.com/).
2. Copy your **Authtoken** and claim your **1 free Static Domain** (e.g. `my-qwen.ngrok-free.app`).
3. Paste them into **Step 3** (`NEW_NGROK_AUTHTOKEN` and `NEW_NGROK_DOMAIN`) and run **Step 3** once — they save safely inside **your own** Drive `config.json`.
4. Re-run **Step 2**.

---

## 🔌 Using Your Live Endpoint

Replace `BASE_URL` and `API_KEY` with the values printed by **Step 2**.

### Python (`openai` SDK)
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://YOUR-URL/v1",
    api_key="sk-colab-YOUR-KEY",
)

resp = client.chat.completions.create(
    model="qwen3-coder-30b-a3b",
    messages=[{"role": "user", "content": "Write a clean Python LRU cache class."}],
    temperature=0.7,
    top_p=0.8,
)
print(resp.choices[0].message.content)
```

### `curl`
```bash
curl https://YOUR-URL/v1/chat/completions \
  -H "Authorization: Bearer sk-colab-YOUR-KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3-coder-30b-a3b",
    "messages": [{"role": "user", "content": "Hello!"}],
    "max_tokens": 128
  }'
```

### Any OpenAI-Compatible Tool (Cursor / Cline / Continue / etc.)
- **Provider:** OpenAI Compatible / Custom
- **Base URL:** `https://YOUR-URL/v1`
- **API Key:** `sk-colab-YOUR-KEY`
- **Model ID:** `qwen3-coder-30b-a3b` *(or `qwen3-8b` if switched in Step 3)*

---

## 🔒 Privacy & Sharing Notes

- When you share this notebook with someone else, **each person gets their own isolated Drive folder, unique API key, and Colab GPU quota**.
- **Never share** your Drive `config.json` or executed cell outputs — they contain your private API key.
- Before re-sharing a modified copy, always run **`Edit` → `Clear all outputs`** first.

---

## ❓ FAQ

**Q: Do I need to install anything on my PC?**
No — everything runs inside Google Colab.

**Q: Will this fill up my 15 GB Google Drive?**
No — only `~195 MB` is stored in Drive (`llama-server` binary + tiny `config.json`). The model weights live only on Colab's temporary `/content` disk.

**Q: Why did Colab stop after I closed the tab?**
Free Colab sessions disconnect when idle (~90 min) or closed. Just reopen your Drive copy and run **Step 2** — your API key (and ngrok URL, if configured) stay the exact same.

**Q: Does this work without a GPU?**
No — make sure **T4 GPU** is selected under `Runtime → Change runtime type`.

---

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">

**Made by [asliyash](https://youtube.com/@asliyash)**

[![Subscribe on YouTube](https://img.shields.io/badge/YouTube-Subscribe%20to%20%40asliyash-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@asliyash)

</div>
