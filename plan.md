# CASEFILE: The Midnight Archive — Plan (Three.js Version)

A 2.5D top-down mystery & psychological-horror detective game that runs in the **browser**.
Built with **Three.js** for rendering, **HTML/CSS** for the investigation UI, and **client-side ML**
(ModernBERT via ONNX + transformers.js) for the interrogation and deduction systems.

---

## 1. Why Three.js (2.5D)

- **Atmosphere:** real 3D lights and shadows. A flashlight cone casts shadows behind shelves, plus fog
  and post-processing (film grain, vignette, chromatic aberration) for a psychological-horror look.
- **Text-heavy UI is native:** the journal, investigation board, dialogue and theory input are plain
  HTML/CSS laid over the canvas.
- **ML runs in the browser:** tone and NLI models run client-side, so no inference server is needed.
- **Shipping is just a link:** no installs and no bundled Python, which makes it a strong portfolio and ML showcase.

**Gameplay is 2D, rendering is 3D:** the player moves on the X/Z plane, viewed by an orthographic
(or slightly tilted perspective) camera from above.

---

## 2. Tech Stack

| Layer | Choice |
|---|---|
| Build / language | Vite + TypeScript |
| Rendering | Three.js (orthographic camera, `MeshStandardMaterial`, `SpotLight` shadows, `FogExp2`) |
| Post-processing | `pmndrs/postprocessing` (grain, vignette, bloom, chromatic aberration) |
| Collision | Simple AABB vs. wall boxes at first; Rapier (`@dimforge/rapier3d-compat`) if needed |
| Levels | Tiled (`.tmj`) maps → loader that extrudes walls/props, or hand-built GLTF rooms from Blender |
| Assets | GLTF/GLB low-poly models, `GLTFLoader` + `DRACOLoader` |
| UI | HTML/CSS overlay (optionally Preact/Svelte later for the board) |
| State | Plain TS store (event bus) for game state, suspects, evidence, knowledge graph |
| Audio | Howler.js or Three.js `PositionalAudio` (ambient drones, footsteps, whispers) |
| ML inference | transformers.js / onnxruntime-web (WebGPU, falls back to WASM), run in a **Web Worker** |
| Saves | IndexedDB (via `idb-keyval`) |
| Offline ML tooling | Python: training, evaluation, ONNX export, case generation + solver |
| Optional backend | One serverless function (Cloudflare Worker / Vercel) that proxies LLM dialogue calls |

---

## 3. Architecture

```mermaid
flowchart LR
  subgraph Browser
    R["Three.js Renderer<br/>(scene, lights, camera)"]
    G["Game Logic<br/>(player, NPCs, interactions)"]
    S["Game State Store<br/>(evidence, claims, stress, trust, gossip)"]
    UI["HTML/CSS UI<br/>(dialogue, journal, board, theory)"]
    W["ML Web Worker<br/>(tone classifier, NLI)"]
    C["Case Data<br/>(pre-generated JSON)"]
  end
  P["Python Tooling (offline)<br/>train, eval, ONNX export, case gen + solver"]
  L["Serverless LLM Proxy (optional)"]

  G <--> S
  R <--> G
  UI <--> S
  UI --> W --> S
  C --> S
  P -. "ONNX models + case JSON" .-> C
  P -. models .-> W
  UI -. "dialogue requests" .-> L
```

**Backend need:** none for core gameplay. The only server piece is the optional LLM proxy
(it keeps the API key secret). Without it, dialogue comes from pre-generated templates.

---

## 4. Project Structure

```
CaseFile/
├── web_client/                 # Three.js game (Vite + TS)
│   ├── index.html
│   ├── public/
│   │   ├── models/             # ONNX models (quantized)
│   │   ├── cases/              # pre-generated case JSON
│   │   └── assets/             # GLB, textures, audio
│   └── src/
│       ├── main.ts             # bootstrap, game loop
│       ├── engine/             # renderer, camera, input, loop, postfx, audio
│       ├── world/              # level loader, collision, props, lights
│       ├── entities/           # player, npc
│       ├── systems/            # interaction, dialogue, stress/trust, gossip, evidence
│       ├── ml/                 # worker.ts, tone.ts, nli.ts (transformers.js)
│       ├── case/               # case schema types, loader, solver checks
│       ├── state/              # store, save/load
│       └── ui/                 # journal, board, dialogue box, theory input (HTML/CSS)
├── ml/                         # Python (offline): training, eval, export
│   ├── datasets/
│   ├── train_tone.py
│   ├── train_nli.py
│   ├── export_onnx.py
│   └── eval/
├── casegen/                    # Python (offline): case generator + logic solver
├── serverless/                 # optional LLM dialogue proxy
└── godot_client/               # legacy prototype (to be archived/removed)
```

---

## 5. Innovations (Core Mechanics)

- **You prove your theory in your own words.** No multiple-choice accusation at the end. The player writes their theory:
  "The butler poisoned the tea because he was being blackmailed." NLI checks each claim against the real solution and the
  evidence the player has found. The game can respond with something like "Your motive is right, but you can't prove the means yet."
  - *Impl:* split the theory into claims (who / how / why / when), then run NLI for each claim against the solution facts and the
    discovered evidence → correct / unsupported / contradicted for each slot.

- **Characters gossip.** If you tell suspect A about the glove you found, suspect B may hear about it later and change their story.
  The order you question people in becomes a strategy.
  - *Impl:* knowledge graph `who knows what, learned from whom, when`. A gossip tick between scenes spreads facts along
    relationship edges, with a probability for each spread.

- **A new mystery every playthrough.** Generate the case itself (killer, motive, timeline, who knows what), and run a logic solver
  to make sure it has exactly one solvable answer. An LLM then only writes the dialogue on top. You get replayability that
  hand-written mysteries can't match, and the logic never breaks.
  - *Impl:* generate and verify cases offline in Python (a constraint solver such as OR-Tools or Z3), then ship a pack of verified cases as JSON.
    A JS generator can come later.

- **Contradictions you can catch.** Each suspect keeps a record of what they've claimed. Liars have to stay consistent with their
  lie, but they can slip when stressed. The player catches them by pointing out conflicts: "You said you were in the pantry, but
  the cook says it was locked."
  → An encoder model fine-tuned for NLI (natural language inference: deciding whether one statement supports or contradicts another) checks this.
  ModernBERT is good at that task. This is Ace Attorney's "present evidence" mechanic, but with free text.
  - *Impl:* the player drags two journal entries (statement + statement/evidence) onto each other on the board → NLI in the worker.

- **How you ask matters.** ModernBERT classifies your tone (accusatory, empathetic, flattering, threatening), not just your
  question. Each character reacts differently:
  - The nervous maid shuts down if you're aggressive.
  - The arrogant lord slips up if you flatter him.

  Stress builds over the conversation, and at high stress characters let things slip. Interrogation becomes a skill.
  - *Impl:* a tone label + confidence for each player line, then a per-character reaction matrix updates stress and trust.

- **You can bluff.** "Your wife already told me everything." The character checks this against what they actually know about the
  wife. If she really could have told you, they might crack. If the bluff is impossible, they catch you, and lose trust in you.
  - *Impl:* detect a bluff (intent classifier / pattern), then query the knowledge graph: could the source know this fact,
    and has the player talked to them?

---

## 6. Client-Side ML Plan

| Model | Base | Task | Target size (quantized) |
|---|---|---|---|
| Tone classifier | ModernBERT-base (or a smaller distilled encoder) | 4–6 class tone | ~50–150 MB |
| NLI | ModernBERT-base fine-tuned on MNLI/ANLI + custom mystery pairs | entail / neutral / contradict | ~100–150 MB |

- Run both in **one Web Worker** so the render loop never stalls.
- Load lazily: start the download during the title screen and show progress; cache it via the browser Cache API.
- Use WebGPU when available, otherwise WASM. Show a "thinking…" state in the UI while the model runs.
- **Training and eval stay in Python:** labeled datasets in `ml/datasets/`, accuracy/F1 reports, export with
  `optimum` → ONNX → int8/q4 quantization → `web_client/public/models/`.
- If the models are too big, distill to a smaller encoder, or merge tone + NLI into one multi-head model.

---

## 7. Dialogue Strategy

1. **Default (no server):** pre-generated, slot-filled dialogue lines for each case template (generated offline with an LLM).
2. **Optional live mode:** a serverless LLM proxy writes responses, constrained by the case facts + the suspect's claim record
   + stress state (the LLM never decides the facts, it only phrases them).
3. Every claim a suspect makes is written to their claim record so NLI contradiction checks work in both modes.

---

## 8. Roadmap

| Phase | Goal | Key deliverables |
|---|---|---|
| **0. Setup** | Scaffold | `web_client/` with Vite + TS + Three.js, lint, folder structure, archive the Godot prototype |
| **1. Walkable room** | Feel | Ortho camera, player WASD movement, AABB collision, archive room greybox |
| **2. Atmosphere** | Horror | Flashlight `SpotLight` + shadows, fog, flicker, post-FX, ambient audio |
| **3. Interaction** | Investigate | Interact prompts, pick up evidence, journal UI, save/load (IndexedDB) |
| **4. NPCs + dialogue** | Interrogate | NPC entities, dialogue box, free-text input, claim records, scripted case #1 |
| **5. ML in browser** | Smart | Worker + transformers.js, tone classifier → stress/trust, NLI contradiction checks |
| **6. Board + theory** | Deduce | Investigation board (drag/connect), present-evidence, final written theory scored by NLI |
| **7. Gossip + bluff** | Strategy | Knowledge graph, gossip ticks, bluff detection + validation |
| **8. Case generation** | Replay | Python generator + solver, pack of verified cases, case loader |
| **9. Optional LLM** | Polish | Serverless proxy, live dialogue mode, rate limiting |
| **10. Ship** | Release | Static deploy (GitHub Pages / Netlify / Cloudflare Pages), perf pass, model caching |

---

## 9. Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Model download too large | Quantize (int8/q4), distill, lazy-load during the title screen, cache |
| Slow inference on weak devices | Web Worker, WASM fallback, batch NLI checks, short inputs |
| Three.js lacks engine tooling | Keep scope 2.5D, use Tiled/Blender for levels, small focused systems |
| NLI misjudges free text | Custom mystery-domain fine-tuning data, confidence thresholds, "unclear — rephrase?" fallback |
| LLM breaks case logic | LLM only phrases facts from structured case data; it never invents facts |
