# Neural Defend — Real-Time AI Voice Detection for B2B Calls (Round 2 MVP)

> **SIMULATED & ILLUSTRATIVE BUYER MODEL** — Know instantly whether a caller is a **Real Human** or an **AI-Cloned Voice** before high-trust company decisions or supplier payments happen. All scenarios, call scripts, reference IDs, and INR exposure figures are simulated. Zero real company data, zero real phone numbers, and no ML/audio deepfake detection or voice-cloning code are included.

---

## What This MVP Does

**"Don't rebuild detection: build what makes the buyer say yes."**

This single-page web application packages Neural Defend's detection proof into three buyer- and operations-ready tools using 100% pure HTML5, CSS3, and vanilla JavaScript (zero build tools, zero external servers):

1. **Tab 1 — Buyer Impact Calculator (AI Voice Misuse):** Interactive INR (`₹`) planning model for CFOs, Finance Heads, and CISOs, showing Monthly AI-Cloned Call Attempts (`500` monthly high-trust calls × `0.4%` AI-cloned call rate), Monthly Unprotected AI-Voice Exposure (`₹53,00,000`), Gross Estimated Loss Prevented (`70%` conservative cap), Less Illustrative Guardrail Cost (`₹15,000`), and Net Annualized Benefit.
2. **Tab 2 — AI-Voice Call Simulator (Staff Training):** Four simulated B2B scenarios loaded from `scenarios.json` (`SIM-01` Authentic Human Supplier Call → `Approve`; `SIM-02` AI-Cloned Supplier Director Voice → `Hold & Verify via Callback`; `SIM-03` AI-Cloned Finance Head Voice → `Hold & Verify via Callback`; `SIM-04` Synthetic Voice / Unverified Clearance Request → `Hold & Verify via Callback`) with instant Pass/Fail feedback and a live `Correct / Attempted` Training Score.
3. **Tab 3 — Live AI-Voice Signal Inside System:** Simulated company desk where users load a preset call or enter call context, toggle audio/context signals, view **Voice Authenticity** (`REAL HUMAN VOICE` vs. `AI-CLONED VOICE DETECTED`) with an animated SVG risk gauge and live waveform visualizer, and log every check in the Session Verification Audit Log.

---

## How It Works (3-Step Flow)

1. **Step 1 — Live Audio Stream Capture:** Listens to the active B2B call audio stream (`~89 ms` latency) alongside Neural Defend's detection proof (Podonos Independent Benchmark: **#1 of 28 systems at 99.93%** accuracy on AI audio detection; Pindrop 2025 Report: **1,300%** rise in deepfake voice attempts in 2024, **46 sec** attempt frequency in a US contact centre, **149%–475%** growth in synthetic voice attacks).
2. **Step 2 — AI vs. Human Voice Detection:** Neural Defend's detection signal (`99.93%` Podonos accuracy) classifies whether the voice is **Authentic Human** or **Synthetic / AI-Cloned Audio** (`0–100` score).
3. **Step 3 — In-System Signal & Verification:** Displays a clear **"AI Voice Detected"** alert inside the company's desk so staff verify via an official saved-number callback before releasing high-value payouts or sensitive approvals.

---

## Run Locally

Because `app.js` fetches `scenarios.json`, serve the folder over a local static HTTP server (Python, Node, or VS Code Live Server):

```bash
python3 -m http.server 8080
```

Then open [http://localhost:8080](http://localhost:8080) in your browser.

---

## Publish a Live Link via GitHub Pages

1. Push the repository to GitHub (`main` branch).
2. Open your repository on GitHub and go to **Settings → Pages**.
3. Under **Build and deployment**, select **Source: Deploy from a branch**.
4. Choose Branch **`main`** and folder **`/ (root)`**, then click **Save**.
5. Wait ~1–2 minutes for GitHub Pages to build; your live URL (`https://<org-or-user>.github.io/<repo-name>/`) will appear at the top of the Pages settings screen.
