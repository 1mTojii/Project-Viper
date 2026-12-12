<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Project-Viper - local pentest LLM on Kali with Ollama" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-early_build-0a0a12?style=for-the-badge&labelColor=ff2e88&color=0a0a12" alt="Status: early build" />
  <img src="https://img.shields.io/badge/Kali_Linux-0a0a12?style=for-the-badge&logo=kalilinux&logoColor=00f0ff" alt="Kali Linux" />
  <img src="https://img.shields.io/badge/Ollama-0a0a12?style=for-the-badge&logo=ollama&logoColor=ff2e88" alt="Ollama" />
</p>

My first big project. I dual-booted my laptop with Windows and Kali Linux, hardened the Kali side, and am building **Viper** on it: a pentest assistant that runs entirely on my own hardware. No cloud, no logging, no internet needed.

The goal is a tool that talks straight about offensive security, and that I can later feed my own CTF and Hack The Box notes so it gets better over time.

> [!NOTE]
> Viper is an early build and still rough. I'm a third-year cybersecurity student and this is a learning project, not a production tool.

## `> cat quickfacts.txt`

| Item | Value |
|---|---|
| Machine | Laptop, dual boot: Windows 11 (daily driver, untouched) + Kali Linux on an external SSD |
| Hardening | LUKS disk encryption, ProtonVPN (WireGuard, CLI) |
| LLM runtime | [Ollama](https://ollama.com) |
| Base model | Dolphin3 (moved from WhiteRabbitNeo-7B, see below) |
| Knowledge (planned) | My own notes, PTES and OWASP docs, MITRE ATT&CK, through [AnythingLLM](https://anythingllm.com) |
| Planned | Web search skills, a kill switch |

## `> cat devlog.txt`

- **The first base model kept rambling.** WhiteRabbitNeo-7B's default chat template didn't set stop tokens properly, so it kept writing fake conversations with itself. I fixed it with a custom chat template and stop tokens in the Modelfile. That took far too long to debug.
- **Newlines matter in Modelfiles.** Several early Modelfiles broke because of them.
- **It invented tools.** At one point it confidently described a toolkit that doesn't exist. That's why grounding it in real reference material (RAG) is the next step.
- **Switched to Dolphin3.** WhiteRabbitNeo kept struggling to follow instructions, so I moved the base model. Parts of the setup below still show the first version.
- **The system prompt keeps answers direct**, instead of walking through a long reasoning framework for every message.

## `> setup`

Rough version. The full step-by-step is still being cleaned up.

```bash
# Install Ollama
curl -fsSL https://ollama.com/install.sh | sh

# Pull a base model (first version shown)
ollama pull captainkyd/whiterabbitneo7b

# Build Viper from a Modelfile (mine is not uploaded yet)
ollama create viper -f ./Modelfile

# Run it
ollama run viper
```

The `Modelfile` isn't in this repo yet. When it is, it will hold the full system prompt, chat template and stop tokens.

## `> why --uncensored`

General-purpose assistants sometimes refuse legitimate pentest questions. Security-focused models like WhiteRabbitNeo are built for offensive and defensive security work, which matters for actually learning the material. It's not about doing anything shady; see responsible use below.

## `> cat responsible_use.txt`

This is a personal learning tool for CTFs, Hack The Box machines and my own lab. Point it, and anything it suggests, only at systems you own or have explicit permission to test. Like nmap or Metasploit, what makes it legal is the target, not the tool.

The first version is built on WhiteRabbitNeo, which ships under a permissive license **plus a Usage Restrictions Extension** (no military use, no harming minors, no disinformation, no discrimination, no misuse of personal data, and more). A Modelfile derived from it carries the same restrictions. Full terms are on WhiteRabbitNeo's model card on Hugging Face.

## `> cat ai_disclosure.txt`

I used Claude to help debug this: why my first Modelfiles kept breaking, and why the model kept hallucinating. I understand what every piece does and why. It's not a copy-paste project, but I didn't get the Modelfile syntax right on the first try either.

## `> status`

Dual boot done. Viper runs and mostly behaves. Feeding it knowledge (RAG) is in progress. I might move the LLM work to my more powerful PC once the laptop gets too slow.

## Credits

- [WhiteRabbitNeo](https://huggingface.co/WhiteRabbitNeo) / Kindo.ai: first base model
- [Dolphin3](https://ollama.com/library/dolphin3): current base model
- [Ollama](https://ollama.com): local LLM runtime
- [ProtonVPN](https://protonvpn.com): VPN
- [AnythingLLM](https://anythingllm.com): RAG layer (planned)

---

<sub><code>// part of <a href="https://github.com/1mTojii">1mTojii</a>'s lab.</code></sub>
