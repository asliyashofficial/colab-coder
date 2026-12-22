<div align="center">

<img src="assets/banner.svg" alt="colab-coder by asliyash" width="100%" />

<br />

# **MADE BY ASLIYASH**
### [▶ Subscribe on YouTube — youtube.com/@asliyash](https://youtube.com/@asliyash)

[![Subscribe on YouTube](https://img.shields.io/badge/YouTube-Subscribe%20to%20%40asliyash-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@asliyash)
[![Open In Kaggle (Recommended)](https://img.shields.io/badge/Open%20In-Kaggle%20(2x%20T4%20Recommended)-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/code/asliyash/colab-coder)
[![Open In Colab (GitHub)](https://img.shields.io/badge/Open%20In-Colab%20(GitHub)-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)](https://colab.research.google.com/github/asliyashofficial/colab-coder/blob/main/colab-coder.ipynb)
[![Open In Colab (Drive Mirror)](https://img.shields.io/badge/Colab%20Mirror-Google%20Drive-4285F4?style=for-the-badge&logo=googledrive&logoColor=white)](https://colab.research.google.com/drive/1HigMrtbYtovtWvvRYT6hs20NbOqhQEXR?usp=sharing)
[![GPU: Free T4](https://img.shields.io/badge/GPU-Free%20Tesla%20T4-76B900?style=for-the-badge&logo=nvidia&logoColor=white)](#model-presets)
[![License: MIT](https://img.shields.io/badge/License-MIT-38BDF8?style=for-the-badge)](LICENSE)

<br />

**Turn a free Google Colab T4 GPU into your own private, API-key-protected OpenAI-compatible AI server.**<br />
*Nothing installed on your PC • ~195 MB Drive cache • Unique key per user • Zero compiling*

</div>

---

## ✨ What is `colab-coder`?

**`colab-coder`** is a single, clean, beginner-friendly Google Colab notebook (**`colab-coder.ipynb`**) that runs **Qwen3-Coder** on a **free Colab T4 GPU (15 GB VRAM)** and exposes it as a secure **OpenAI-compatible HTTPS API** (`/v1/chat/completions`, `/v1/models`).

Plug it straight into **Cursor**, **Cline**, **Continue**, **Python (`openai` SDK)**, `curl`, or any OpenAI-compatible client — with **zero local setup**.

---

## 🧠 How It Works

```mermaid
flowchart LR
    A["Your Editor / App<br/>(Cursor, Cline, Python, curl)"] -->|"HTTPS + Bearer API Key"| B["Public Tunnel<br/>(ngrok static URL or Cloudflare)"]
    B --> C["llama-server (CUDA 12.8)<br/>Auth Lock (401 without key)"]
    C --> D["Qwen3-Coder on Free T4<br/>(15 GB VRAM, Flash Attn, q8_0 KV)"]
    E["Your Google Drive (~195 MB)<br/>config.json + server binary"] -.->|"1-Time Cache"| C
```

| Highlight | What you get |
| :--- | :--- |
| **🪶 Tiny Drive Usage (~195 MB)** | Only the prebuilt `llama-server` binary & `config.json` live in *your* Google Drive (`MyDrive/colab-qwen-coder/`). The **13.3 GB** model stays on temporary Colab disk so your 15 GB Drive stays clean. |
| **🔑 Unique Key Per User** | First run auto-generates a private `sk-colab-...` API key saved in **your own** Drive. Anyone who copies the notebook gets their own isolated key. |
| **🚀 Zero Compiling** | Downloads a prebuilt CUDA 12.8 `llama-server` once and caches it in your Drive — skips the 20-minute compile forever. |
| **🌐 Permanent URL (Optional)** | Drop in a free static domain from [ngrok](https://dashboard.ngrok.com/) once in **Step 3** so your Base URL stays identical across restarts. |
| **🔒 Locked Down** | Requests without your API key are rejected with HTTP **`401`**. |
| **🛑 Safe Save & Disconnect** | **Step 5** cleanly stops the server, flushes Drive, and releases the T4 GPU. |

---

## ⭐ Recommended Platform: **Kaggle Free (2× T4 = 30 GB VRAM)**

> **Tip:** Run **`colab-coder.ipynb`** on **Kaggle (`GPU T4 x2`)** for the best experience! You get **2× more VRAM (30 GB vs 15 GB)** and **30 GB RAM** free — enough to run the default **`Qwen4-35B-A3B-Uncensored`** model smoothly with **16K context**!

| Platform | Free GPU | Free RAM | Best Model |
| :--- | :--- | :--- | :--- |
| **Kaggle (Recommended)** | **2× T4 (30 GB VRAM)** | 30 GB | **`qwen4-35b-uncensored`** *(default!)* — plus every other preset |
| **Google Colab** | 1× T4 (15 GB VRAM) | 12 GB | Switch Step 3 to **`30b-q3ks`**, **`deepseek-14b`**, or **`8b-q4km`** |

The notebook **auto-detects Kaggle vs Colab** — automatically enabling multi-GPU `--split-mode layer` on Kaggle 2× T4!

---

## Model Presets

| Preset ID | Model | Quant | Size | Context | Recommended GPU | Better for |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`qwen4-35b-uncensored`** *(default)* | `AtomicChat/Qwen4-35B-A3B-Uncensored` | `AD-IQ2_XS` *(2 shards)* | ~24.2 GB | `32,768 / slot` *(`-c 65536 -np 2`)* | **Kaggle 2× T4 (30 GB)** | **Uncensored 35B MoE** (~3B active) — 32K per slot × 2 parallel slots, fast & refusal-removed |
| **`30b-q3ks`** | `Qwen3-Coder-30B-A3B-Instruct` | `Q3_K_S` | ~13.3 GB | `8,192` *(~500–650 lines)* | Colab 1× T4 / Kaggle | **Smartest coding & debugging** — 30B MoE (~3.3B active), best for single-file edits & complex logic |
| **`deepseek-14b`** | `DeepSeek-R1-Distill-Qwen-14B` | `Q4_K_M` | ~9.0 GB | `16,384` *(~1,000+ lines)* | Colab 1× T4 / Kaggle | **Deep step-by-step reasoning** — `<think>` mode for math, algorithms, planning & hard logic |
| **`8b-q4km`** | `Qwen3-8B` | `Q4_K_M` | ~5.0 GB | `32,768` *(~2,000+ lines)* | Colab 1× T4 / Kaggle | **Big files & long chats** — dense 8B with huge context window and extra VRAM headroom |

Switch between them anytime in **Step 3**.

---

## 🚀 Quick Start

1. Click **Open In Colab** at the top (or open `colab-coder.ipynb` from this repo).
2. Click **`File` → `Save a copy in Drive`** so you have your own private copy.
3. Select the free GPU: **`Runtime` → `Change runtime type` → `T4 GPU` → `Save`**.
4. Run **Step 1** — verifies your `Tesla T4` GPU and free disk space.
5. Run **Step 2** — click **Allow** on the Google Drive popup.
   - First run takes **~3–4 minutes** (caches server binary in Drive + downloads model to `/content/models/`).
   - Starts the server and prints your **`MODEL`**, **`BASE URL`**, **`CONTEXT`**, and **`API KEY`**.
6. *(Optional)* Run **Step 3** to set a custom/new key, permanent **ngrok** URL, or switch models.
7. *(Optional)* Run **Step 4** to verify VRAM usage, `/health`, `401` auth lock, `/v1/models`, and a live test response.
8. *(When finished)* Run **Step 5** to stop processes, flush Drive safely, and disconnect your T4 GPU.

> **Every session after setup:** Just make sure **T4 GPU** is selected and run **Step 2** — your saved key, settings, and cached server load automatically!

---

## 🔌 Plug Into Any OpenAI-Compatible App

<details>
<summary><b>Python (<code>openai</code> SDK)</b></summary>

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
</details>

<details>
<summary><b><code>curl</code></b></summary>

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
</details>

<details>
<summary><b>Cursor / Cline / Continue / Any Custom Provider</b></summary>

- **Provider:** OpenAI Compatible / Custom
- **Base URL:** `https://YOUR-URL/v1`
- **API Key:** `sk-colab-YOUR-KEY`
- **Model ID:** `qwen3-coder-30b-a3b` *(or `qwen3-8b` if switched in Step 3)*
</details>

---

### Permanent Key & URL on **Kaggle** *(Important!)*
Kaggle resets `/kaggle/working/` when a session stops. To keep your **exact same API key & permanent ngrok URL** forever on Kaggle:
1. In your Kaggle notebook top menu, click **`Add-ons` → `Secrets`**.
2. Add these 3 secrets and toggle each one **ON**:
   - **`API_KEY`** → your chosen fixed secret key (e.g. `sk-coder-my-key`)
   - **`NGROK_AUTHTOKEN`** → from [dashboard.ngrok.com/get-started/your-authtoken](https://dashboard.ngrok.com/get-started/your-authtoken)
   - **`NGROK_DOMAIN`** → your free static domain from [dashboard.ngrok.com/domains](https://dashboard.ngrok.com/domains) *(only the domain, no `https://`)*
3. Run **Step 2** — it **auto-reads Kaggle Secrets** every session!

---

## 🌐 Optional: Permanent Base URL (Free ngrok Domain)

<details>
<summary><b>Click to expand 4-step setup</b></summary>

By default, **Step 2** creates a free Cloudflare quick URL (`https://*.trycloudflare.com/v1`), which changes each restart. For a **permanent URL that never changes**:

1. Create a free account at [dashboard.ngrok.com](https://dashboard.ngrok.com/).
2. Copy your **Authtoken** and claim your **1 free Static Domain** (e.g. `my-qwen.ngrok-free.app`).
3. Paste both into **Step 3** (`NEW_NGROK_AUTHTOKEN` & `NEW_NGROK_DOMAIN`) and run **Step 3** once — saved straight to your Drive `config.json`.
4. Re-run **Step 2**.

> **Troubleshooting `ERR_NGROK_6024` / "rejected API key":** ngrok's free tier shows an HTML warning page unless requests include header **`ngrok-skip-browser-warning: true`**. If your client doesn't support custom headers, leave ngrok blank to use the free Cloudflare quick URL (`trycloudflare.com`) — zero warning page!
</details>

---

## 🔒 Privacy & Sharing

- Every person who copies this notebook gets their **own isolated Drive folder, unique API key, and Colab GPU quota**.
- **Never share** your Drive `config.json` or executed cell outputs — they contain your private API key.
- Before sharing a copy, always click **`Edit` → `Clear all outputs`**.

---

## ❓ FAQ

<details>
<summary><b>Do I need to install anything on my PC?</b></summary>
No — everything runs inside Google Colab.
</details>

<details>
<summary><b>Will this fill up my 15 GB Google Drive?</b></summary>
No — only <code>~195 MB</code> is saved in Drive (<code>llama-server</code> binary + tiny <code>config.json</code>). The model weights live only on temporary <code>/content</code> disk.
</details>

<details>
<summary><b>Why did the server stop after I closed the tab?</b></summary>
Free Colab disconnects idle or closed sessions (~90 min idle limit). Reopen your Drive copy and run <b>Step 2</b> — your API key (and ngrok URL, if configured) stay identical.
</details>

<details>
<summary><b>Does it work without a GPU?</b></summary>
No — select <b>T4 GPU</b> under <code>Runtime → Change runtime type</code>.
</details>

---

## 📄 License

Released under the [MIT License](LICENSE).

<div align="center">

<br />

**Made by [asliyash](https://youtube.com/@asliyash)**

[![Subscribe on YouTube](https://img.shields.io/badge/YouTube-Subscribe%20to%20%40asliyash-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@asliyash)

</div>
