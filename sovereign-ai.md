# Local Sovereign AI — Build Plan, Cost Projection & Setup Guide

**Budget target:** AUD $2,500 · **Parts reference:** [centrecom.com.au](https://www.centrecom.com.au) · **Revised:** 15 December 2026 (original: July 2026)
**Workload:** ~27–35B-class LLMs for coding assistance, technical documentation, and financial data processing, self-hosted and reachable from the internet with proper AuthN/AuthZ.

> **Pricing note:** Prices below were checked against Centre Com and AU price trackers (PGrid, PriceDrift, StaticICE) in the week of 8–15 December 2026. The market is moving weekly because of the global DRAM/NAND shortage, so re-check each line in Centre Com's [PC Builder](https://www.centrecom.com.au/buildpc) before ordering. Treat this as a shopping list, not a quote.

---

## 0. What changed since July 2026

| Item | July 2026 | Dec 2026 | Change |
|---|---|---|---|
| RTX 5060 Ti 16GB (cheapest in stock) | ≈ $750 | **$1,199** (Palit Infinity 3 @ Centre Com) | +60% |
| 64GB DDR5 kit (cheapest) | ≈ $290 | **$1,299** (Lexar THOR @ Centre Com); median ≈ $2,200 | ×4.5 |
| 32GB DDR5 kit | ≈ $150 | **$589** | ×4 |
| 32GB DDR4-3200 kit | ≈ $90 | **$269–330** | ×3 |
| 2TB NVMe Gen4 | ≈ $150 | **$369** (Biwin M350 @ Centre Com) | ×2.5 |
| 1TB NVMe Gen4 | ≈ $85 | **≈ $205–210** | ×2.5 |
| Ryzen 5 7600 / B650 board | $290 / $230 | ≈ $285–289 / ≈ $240 | ~flat |

**Consequences:**

1. **The July spec no longer fits the budget.** Repriced as-is, the July target build comes to ≈ $4,130 + 15% contingency ≈ **$4,750**. RAM alone went from $290 to $1,299.
2. **The models changed too, and that rescues the budget.** In July the plan was 32–33B dense models (Qwen2.5-Coder-32B, ~20GB at Q4) with heavy CPU offload, which needed 64GB of fast RAM. The current best local coding models are **Qwen3.6-27B** (dense, ~16.8GB at Q4_K_M) and **Qwen3.6-35B-A3B / Qwen3-Coder-30B** (MoE, ~3B active parameters). The 27B *nearly* fits a 16GB card, and the MoE models tolerate offload well. **32GB of system RAM is now enough**, so the money moves from RAM to the GPU.
3. **DDR4 is back in play.** With RAM the most expensive line item, a DDR4 platform (AM4 or Intel B760) saves ≈ $470 against AM5 + DDR5 for this GPU-bound workload. The target tier below uses AM4; an AM5 variant is listed if you want the upgrade path.
4. **Corrections to the July doc:** the minimum NVIDIA driver/CUDA it listed (550 / 12.4) does not support RTX 50-series (Blackwell) cards — see §5. And the "up" tier claim that dual GPUs roughly double tokens/sec was wrong for layer-split inference — see §4.

---

## 1. Why this architecture

Memory needed per current model (GGUF, approximate):

| Model | Type | Q4_K_M size | Fits 16GB VRAM? |
|---|---|---|---|
| Qwen3.6-27B | Dense, 256K ctx | ~16.8 GB | Almost — small spill to RAM, ~65K usable ctx |
| Qwen3.6-35B-A3B | MoE (~3B active) | ~22 GB | No — but offloaded experts cost little speed |
| Qwen3-Coder-30B-A3B | MoE (3.3B active) | ~19 GB | No — same as above |
| Qwen2.5-Coder-32B (July pick) | Dense, 32K ctx | ~20 GB | No — heavy offload, now superseded |

A single 16GB card runs the 27B dense model at roughly **30 tok/s** with a sliver of offload, which is comfortable for interactive coding, docs, and finance-analysis use. The "up" tier (32GB VRAM across two cards) removes the offload entirely and lets you run the 35B MoE fully on GPU or the 27B at Q5/Q6 with long context.

---

## 2. Recommended build (≈ AUD $2,460) — target tier

| Component | Item | Est. price (AUD) |
|---|---|---|
| GPU | **RTX 5060 Ti 16GB** GDDR7 (Palit Infinity 3 is cheapest; ASUS/MSI/Inno3D $1,249–1,399) | $1,199 |
| CPU | AMD **Ryzen 5 5600** (AM4, 6c/12t, Wraith Stealth cooler included) | $179 |
| Motherboard | AM4 **B550** ATX/mATX (e.g. MSI B550 Gaming Plus, Gigabyte B550M Gaming X) | $170 |
| RAM | **32GB DDR4-3200** (2×16GB) | $299 |
| Storage | **1TB NVMe Gen4** SSD (OS + models; ~45GB holds all three models above) | $210 |
| Case | Mid-tower ATX, good airflow | $100 |
| PSU | 650W 80+ Gold (5060 Ti is 180W; whole system < 350W) | $120 |
| CPU cooler | Stock Wraith Stealth (65W CPU, light load) | $0 |
| UPS | Line-interactive UPS (600VA+, protects an always-on box) | $150 |
| Cables/fans/thermal paste | Misc. | $30 |
| **Total** | | **≈ $2,457** |

**Headroom is only ~$45 (≈2%)** — the July plan's 15% contingency is gone. Realistically budget **$2,600–2,700**, or defer the UPS and add it later. The RTX 5060 Ti's 90-day low was ≈ $881 (late September); if you can wait for a dip like that, the build drops to ≈ $2,150.

**AM5 variant (+≈ $470, ≈ $2,930):** Ryzen 5 7600 ($289) + B650 ($240) + 32GB DDR5-6000 ($589). No inference benefit; you're paying for the AM5 upgrade path and PCIe 5.0.

### 2a. Upgrade-ready variant (≈ AUD $2,580 now → ≈ $3,780 with a second GPU later)

Same as the target build, but the base hardware is chosen so a second RTX 5060 Ti can be dropped in later, reaching the up tier's 32GB VRAM for ≈ $910 less than building §4 outright.

| Change vs §2 | Item | Est. price (AUD) | Delta |
|---|---|---|---|
| Motherboard | ATX B550 with a **second x16-length slot ≥ 3 slots below the first** (check the manual's slot layout) | $190 | +$20 |
| PSU | **850W** 80+ Gold, modular (two 180W GPUs + system ≈ 500W peak) | $190 | +$70 |
| Case | Mid-tower with ≥ 7 expansion slots and strong front intake (2–3 fans) | $130 | +$30 |
| **Total now** | | **≈ $2,577** | **+$120** |
| **Later:** 2nd GPU | RTX 5060 Ti 16GB | $1,199 | |
| **Total with 2 GPUs** | | **≈ $3,776** | vs §4 ≈ $4,690 |

**Notes:**
- The second slot on B550 boards usually runs at **PCIe 3.0 x4 via the chipset**. That's fine for Ollama/llama.cpp layer split, which sends little data between cards; it only slows model loading onto that card. It is a poor fit for vLLM tensor parallelism, which wants fast GPU-to-GPU links — use §4 if that's the plan.
- Leave at least one empty slot's gap between the two cards; dual-slot 5060 Ti coolers need it to breathe under sustained 24/7 load.
- Buy the same 5060 Ti model for both slots if possible — it simplifies `CUDA_VISIBLE_DEVICES` ordering and thermal tuning.
- Trade-off vs §4: no AM5 upgrade path, DDR4 instead of DDR5, and 1TB instead of 2TB storage (add a second NVMe later if needed). None of these affect token generation speed when the model sits fully in VRAM.

**Category links to build from:** [RTX 5000 series](https://www.centrecom.com.au/rtx-5000-series) · [AMD AM5 CPUs](https://www.centrecom.com.au/amd-am5-9000-series) · [AM5 motherboards](https://www.centrecom.com.au/amd-socket-am5-2) · [DDR5 RAM](https://www.centrecom.com.au/ddr5-desktop-ram) · [NVMe SSDs](https://www.centrecom.com.au/nvme-ssd) · [ATX PSUs](https://www.centrecom.com.au/atx-power-supplies) · [Mid-tower cases](https://www.centrecom.com.au/mid-tower)

**Expected performance:** Qwen3.6-27B at Q4_K_M ≈ 30 tok/s generation with a small spill to RAM and ~65K context. The 35B-A3B and Qwen3-Coder-30B MoE models run with experts partly in system RAM; because only ~3B parameters are active per token they stay interactive — benchmark on your box with `ollama run --verbose`. Not intended for high-concurrency serving.

**Why AM4 is acceptable here:** the 5060 Ti is a PCIe x8 card, so on B550 it runs at PCIe 4.0 x8. That only matters for the small slice of the model that spills to RAM and for model load time. The CPU barely affects generation speed.

---

## 3. One option down (≈ AUD $1,690) — budget tier

Swaps to AMD's 16GB card, which costs about half as much as the 5060 Ti right now.

| Component | Item | Est. price (AUD) |
|---|---|---|
| GPU | **Radeon RX 9060 XT 16GB** (RDNA 4) | $630 |
| CPU | AMD **Ryzen 5 5600** (AM4, cooler included) | $179 |
| Motherboard | AM4 B550 (budget mATX) | $150 |
| RAM | **32GB DDR4-3200** (2×16GB) | $299 |
| Storage | 1TB NVMe Gen4 SSD | $210 |
| Case | Budget mid-tower | $90 |
| PSU | 650W 80+ Bronze/Gold | $100 |
| CPU cooler | Stock | $0 |
| Misc. | Cables/fans/paste | $30 |
| **Total** | | **≈ $1,690** |

**Trade-offs:**
- **Slower:** memory bandwidth is 320 GB/s vs 448 GB/s on the 5060 Ti, so expect roughly 70% of the target tier's tokens/sec on the same model.
- **No CUDA:** runs via Ollama's ROCm build or llama.cpp's Vulkan backend. ROCm 7.x officially supports the RX 9060 XT, but in 2026 testing Vulkan was often *faster* than ROCm on RDNA 4 for llama.cpp. vLLM support on RDNA 4 still lags.
- No UPS included. Fine for a lab box; less polished than the NVIDIA stack.

Still 16GB of VRAM, so the same models run — this is the best $/GB-of-VRAM option today.

---

## 4. One option up (≈ AUD $4,690) — headroom tier

32GB of VRAM across two cards: the 35B MoE fits fully on GPU, the 27B runs at Q5/Q6 with long context, and there's room for an embedding model for RAG alongside.

| Component | Item | Est. price (AUD) |
|---|---|---|
| GPU ×2 | **2× RTX 5060 Ti 16GB** (32GB VRAM combined) | $2,398 |
| CPU | AMD **Ryzen 7 7700** (AM5, 8c/16t) | ≈ $330 |
| Motherboard | AM5 B650/X670E with two x16-length slots (second slot x4 is fine for layer split) | $300 |
| RAM | **32GB DDR5-6000** (2×16GB) — weights live in VRAM, so 64GB (+$710) is no longer worth it | $589 |
| Storage | 2TB NVMe Gen4 SSD | $369 |
| Case | Full/mid-tower with dual-GPU airflow | $160 |
| PSU | 850W 80+ Gold, modular | $190 |
| CPU cooler | Tower air cooler (65W CPU — AIO unnecessary) | $70 |
| UPS | Higher-capacity line-interactive UPS | $220 |
| Misc. | Cables/fans/paste | $60 |
| **Total** | | **≈ $4,690** |

**Why not a used RTX 3090 (24GB)?** They now sell for a median ≈ $2,459 on eBay AU — more than two new 5060 Tis with warranty and 8GB less VRAM. RTX 5070 Ti ($1,599+) and 5080 ($2,139+) are still 16GB cards, so they're faster but don't fit bigger models.

**Correction on dual-GPU inference:** `llama.cpp`/Ollama split model *layers* across the two cards and run them one after the other, so a dense model that already fit on one GPU does **not** get ~2× faster. What you gain is no CPU offload, larger quants, much longer context, and the ability to keep two models loaded. Use vLLM with tensor parallelism if you need real multi-GPU throughput.

---

## 5. Software stack

| Layer | Choice | Why |
|---|---|---|
| OS | **Ubuntu Server 26.04 LTS** ("Resolute Raccoon") | Current LTS (5-year support); native NVIDIA CUDA and AMD ROCm packaging; Linux 7.0 kernel |
| GPU drivers | NVIDIA driver **≥ 570, `-open` kernel modules** / **CUDA ≥ 12.8** | Minimum for RTX 50-series (Blackwell). The July doc's 550 / 12.4 will not detect these cards |
| AMD alternative | ROCm 7.x (Ubuntu packages) or Vulkan (Mesa RADV) | Budget tier only |
| Containers | **Docker + NVIDIA Container Toolkit** | Matches your Docker-first preference |
| Model runtime | **Ollama** (0.40.x current) — OpenAI-compatible API, easy GGUF management | Simple to run in Docker, good default |
| Alt. runtime | **vLLM** (or `llama-server` directly) | Higher throughput / tensor parallelism for the up tier |
| Models | **Qwen3.6-27B** (coding, docs, finance — primary), **Qwen3.6-35B-A3B** or **Qwen3-Coder-30B** (MoE, faster, agentic coding), plus a small embedding model for RAG | Current leaders in the size class; Qwen3.6-27B scores 77.2 on SWE-bench Verified |
| Reverse proxy | **Caddy** (in Docker) | Auto-TLS, simple config, sits in front of Ollama's API |
| Secure exposure | **WireGuard tunnel → small AWS EC2 (ap-southeast-2)** relay, or **Cloudflare Tunnel** | See §6 |
| Authoritative authZ | **Authelia** (self-hosted OIDC/2FA) fronting Caddy, or **Cloudflare Access** | See §6 |
| Source control | GitHub repo for docker-compose, Caddyfile, Authelia config | Matches your DevOps preference |
| Image registry | Docker Hub, for any custom images you build | Matches your preference |
| Monitoring | `nvidia-smi` exporter + Prometheus/Grafana (optional) | Track VRAM/thermal headroom |

---

## 6. Exposing it to the internet with authoritative authorization

Two credible approaches — pick based on how much you want to depend on a third party for the "authority" in authorization.

### Option A — Self-sovereign (recommended, matches "sovereign AI" intent)
Your home ISP almost certainly has CGNAT, so you need a public rendezvous point — this is the one piece that isn't purely local, but it carries no model weights or data, only encrypted tunnel traffic.

1. Spin up a **cheap AWS EC2 t4g.micro** in `ap-southeast-2` (Sydney) — matches your AWS preference. Budget ~AUD $15–20/month including AWS's public IPv4 address charge (check the AWS Pricing Calculator).
2. Run **WireGuard** on both the EC2 instance and the home server; EC2 forwards ports 443 → home server over the tunnel.
3. On the home server, **Caddy** terminates TLS (Let's Encrypt) and reverse-proxies to Ollama's API.
4. **Authelia** sits in front as an OIDC/forward-auth provider — enforces username+password+TOTP (or WebAuthn) before any request reaches Caddy/Ollama. This is your "authoritative" authorization layer: centrally defined access policy, MFA-backed, fully under your control.
5. No inbound ports opened on your home router at all — only the EC2 box is internet-facing, and it only relays WireGuard-encrypted traffic.

### Option B — Fastest to stand up
- **Cloudflare Tunnel** (`cloudflared`) from the home server — no open ports, no separate cloud VM needed.
- **Cloudflare Zero Trust Access** in front of it — policy-based auth via Google/GitHub SSO or one-time email codes, with device posture checks if wanted.
- Trade-off: your authorization boundary is now a US-headquartered third party rather than fully self-hosted — worth flagging given the "sovereign" goal, but it's genuinely fast and well-hardened.

Either way: put the model API behind an API key *in addition to* the auth layer (defence in depth), and never expose Ollama's raw port (11434) directly.

---

## 7. Installation outline

```bash
# 1. OS
# Install Ubuntu Server 26.04 LTS, enable OpenSSH during setup.

# 2. NVIDIA driver + CUDA (Blackwell needs the -open driver flavour; ubuntu-drivers picks it)
sudo ubuntu-drivers install
sudo reboot
nvidia-smi   # confirm GPU(s) detected and driver >= 570

# 3. Docker + NVIDIA Container Toolkit
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
curl -fsSL https://nvidia.github.io/libnvidia-container/gpgkey | sudo gpg --dearmor -o /usr/share/keyrings/nvidia-container-toolkit-keyring.gpg
curl -s -L https://nvidia.github.io/libnvidia-container/stable/deb/nvidia-container-toolkit.list | \
  sed 's#deb https://#deb [signed-by=/usr/share/keyrings/nvidia-container-toolkit-keyring.gpg] https://#g' | \
  sudo tee /etc/apt/sources.list.d/nvidia-container-toolkit.list
sudo apt update && sudo apt install -y nvidia-container-toolkit
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker

# 4. Ollama (containerized, GPU-enabled)
docker run -d --gpus=all -v ollama:/root/.ollama -p 127.0.0.1:11434:11434 \
  -e OLLAMA_FLASH_ATTENTION=1 -e OLLAMA_KV_CACHE_TYPE=q8_0 \
  --name ollama --restart unless-stopped ollama/ollama

docker exec -it ollama ollama pull qwen3.6:27b      # primary: coding, docs, finance
docker exec -it ollama ollama pull qwen3.6:35b      # MoE: faster, agentic coding
docker exec -it ollama ollama pull qwen3-coder:30b  # alt. coding MoE

#    Budget tier (RX 9060 XT) instead of the NVIDIA steps above:
#    docker run -d --device /dev/kfd --device /dev/dri -v ollama:/root/.ollama \
#      -p 127.0.0.1:11434:11434 --name ollama --restart unless-stopped ollama/ollama:rocm
#    (or set OLLAMA_VULKAN=1 to use the Vulkan backend, often faster on RDNA 4)

# 5. Caddy (reverse proxy, TLS) — run via docker-compose (repo below)
# 6. Authelia (authZ) — run via docker-compose (repo below)
# 7. WireGuard — install on both EC2 relay and home server; configure peers
#    sudo apt install wireguard; wg genkey | tee privatekey | wg pubkey > publickey

# 8. Verify end-to-end
curl -H "Authorization: Bearer <api-key>" https://ai.yourdomain.com/api/generate ...
```

The `OLLAMA_KV_CACHE_TYPE=q8_0` setting halves KV-cache memory, which is what lets the 27B model keep a useful context window on a 16GB card.

Keep `docker-compose.yml`, `Caddyfile`, and `authelia/configuration.yml` in a private GitHub repo (not `dispatch-outputs` — keep secrets/configs separate from generated outputs) with a `.env.example` for secrets, and use GitHub Actions (self-hosted runner on the box, or SSH deploy) to redeploy on push.

---

## 8. CPU platform comparison — AM4 vs AM5 vs Intel

The workload is GPU-bound, so this is a platform-cost and reliability decision, not a performance one. In December 2026 the deciding factor is **RAM type**, because DDR5 costs about twice as much as DDR4 per GB.

### Platform cost (32GB RAM, swapped into the target build)

| | AM4 (as specced) | Intel LGA1700 + DDR4 | AM5 + DDR5 |
|---|---|---|---|
| CPU | Ryzen 5 5600 — $179 (cooler incl.) | Core i5-12400F — $189 (cooler incl.) · or i5-14600KF — $359 (no cooler) | Ryzen 5 7600 — $289 |
| Motherboard | B550 — ≈ $170 | B760 DDR4 — ≈ $169 | B650 — ≈ $240 |
| RAM (32GB) | DDR4-3200 — ≈ $299 | DDR4-3200 — ≈ $299 | DDR5-6000 — ≈ $589 |
| **Platform total** | **≈ $648** | **≈ $657** (12400F) · ≈ $827 + cooler (14600KF) | **≈ $1,118** |

### Workload & software fit

| | AM4 / Intel DDR4 | AM5 |
|---|---|---|
| Inference impact | Negligible — CPU only handles tokenization, sampling, and any spilled layers | Same |
| PCIe for a 5060 Ti (x8 card) | PCIe 4.0 x8 | PCIe 5.0 x8 — only helps spill/offload and load times |
| Ubuntu/Docker/CUDA | Full support | Full support |
| 24/7 reliability | Ryzen 5000 and **i5-12400F (Alder Lake)** have no known issues. The i5-14600KF is Raptor Lake: its 2024 voltage/microcode instability is fixed by 0x129+ microcode/BIOS, but run it at Intel-spec power limits | No known issue |
| Upgrade path | End-of-life sockets | AM5 continues through Zen 5/Zen 6 |

**Recommendation:** for this build, the GPU is what you'd upgrade for more model headroom, so a dead-end socket costs little. **AM4 + DDR4 (or Intel i5-12400F + B760 DDR4, which also sidesteps the Raptor Lake history) is the right call while DDR5 is this expensive.** Choose AM5 only if you expect to reuse the platform for something CPU-heavy and can absorb the extra ≈ $470.

---

## 9. Minimum OS/software requirements summary

- Ubuntu Server 26.04 LTS ("Resolute Raccoon"), kernel ≥ 7.0
- NVIDIA driver ≥ 570 (`-open` modules), CUDA ≥ 12.8 — required for RTX 50-series
- (Budget tier) ROCm ≥ 7.0 or Mesa Vulkan for RX 9060 XT
- Docker Engine ≥ 26, NVIDIA Container Toolkit
- WireGuard (or `cloudflared`) for tunnel
- Ollama 0.40.x (current as of Dec 2026) — or vLLM for the up tier
- Caddy ≥ 2.7, Authelia ≥ 4.38 (Option A) — or a Cloudflare Zero Trust account (Option B)
- 100Mbps+ upload from your ISP recommended if serving larger contexts remotely; otherwise usable at lower speeds since inference is compute-, not bandwidth-, bound

---

## Sources (checked 8–15 Dec 2026)

- RTX 5060 Ti 16GB AU prices: [PGrid](https://www.pgrid.app/au/gpus/geforce-rtx-5060-ti-16gb) · [PLE](https://www.ple.com.au/Categories/1426/RTX-5060-Ti)
- 64GB DDR5 AU prices: [PGrid](https://www.pgrid.app/au/advice/compare-64gb-ddr5-ram) · [Parkways DDR5 tracker](https://parkwayscompute.com.au/guides/ddr5-memory-shortage-australia) · [PriceDrift RAM](https://pricedrift.com.au/ram/)
- DDR4 AU prices: [PriceDrift DDR4](https://pricedrift.com.au/category/ram_ddr4/) · [StaticICE](https://www.staticice.com.au/cgi-bin/search.cgi?q=32gb+ddr4+kit)
- SSD AU prices: [PGrid 2TB NVMe](https://www.pgrid.app/au/advice/compare-2tb-nvme-ssds) · [PGrid 1TB NVMe](https://www.pgrid.app/au/advice/compare-1tb-nvme-ssds)
- CPUs: [PGrid AM5](https://www.pgrid.app/au/advice/compare-am5-cpus) · [PGrid AM4](https://www.pgrid.app/au/advice/compare-am4-cpus) · [PLE Intel](https://ple.com.au/Categories/235/CPUs/Brands/121/Intel)
- RX 9060 XT 16GB: [GPUPrix AU](https://gpuprix.com/australia/gpus/radeon-rx-9060-xt-16gb?show=listings) · [PC Case Gear](https://www.pccasegear.com/category/2321/radeon-rx-9060-xt)
- Used RTX 3090: [pcprice.watch](https://www.pcprice.watch/search/RTX3090/AU/GPU)
- Models: [Qwen3.6-27B GPU guide](https://runaihome.com/blog/qwen36-27b-local-ai-gpu-guide-2026/) · [Best Ollama models (Nov 2026)](https://www.morphllm.com/best-ollama-models) · [Ollama models cheat sheet](https://computingforgeeks.com/ollama-models-cheat-sheet/)
- RDNA 4 / ROCm vs Vulkan: [ROCm 7.2 setup guide](https://dev.to/jovan_chan_9500711396d4e6/rocm-72-on-ubuntu-2404-for-local-llms-in-2026-full-setup-guide-for-amd-gpus-30fa) · [Phoronix](https://www.phoronix.com/review/lemonade-vulkan-rocm/2)
