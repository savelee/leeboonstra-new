---
title: "Prompt Engineering for Images (Part 3): Multi-Turn Refinement, Image-to-Image Re-Anchoring, and Best Practices"
description: "Solve spatial reasoning, counting, and direction across multi-turn edits using Full Context Reset, Iterative Re-Anchoring, hand-drawn I2I sketches, and a production prompt blueprint."
tags:
  - Prompt Engineering
  - Image Generation
  - Gemini
  - Nano Banana
  - Vertex AI
  - Diffusion Models
categories:
  - Prompt Engineering
  - Image Generation
featured: featured-prompt-images-part-3
date: 2026-12-28 10:00:00
---

Solve spatial reasoning, counting, and direction across multi-turn edits using Full Context Reset, Iterative Re-Anchoring, Image-to-Image sketches, 2D CAD floorplans, and technical architecture diagrams.

<style>
table { width: 100%; table-layout: auto; }
table th:first-child,
table td:first-child {
  min-width: 200px;
  width: 26%;
  font-size: 0.85em;
  line-height: 1.35;
  vertical-align: top;
}
/* 4-column Multi-Turn Rope Bridge table: smaller text, 2x narrower Model column, larger Output images */
table:has(th:nth-child(4)) {
  table-layout: fixed;
  width: 100%;
  font-size: 0.76em;
  line-height: 1.3;
}
table:has(th:nth-child(4)) th:nth-child(1),
table:has(th:nth-child(4)) td:nth-child(1) {
  width: 20%;
  min-width: 0;
  font-size: 0.92em;
}
table:has(th:nth-child(4)) th:nth-child(2),
table:has(th:nth-child(4)) td:nth-child(2) {
  width: 11%;
  font-size: 0.82em;
  word-break: break-word;
}
table:has(th:nth-child(4)) th:nth-child(3),
table:has(th:nth-child(4)) td:nth-child(3) {
  width: 51%;
  padding: 6px;
}
table:has(th:nth-child(4)) td:nth-child(3) img {
  width: 100%;
  max-width: 100%;
  height: auto;
  display: block;
}
table:has(th:nth-child(4)) th:nth-child(4),
table:has(th:nth-child(4)) td:nth-child(4) {
  width: 18%;
}
blockquote {
  border-left: 4px solid #1a73e8;
  background: #f4f8fe;
  padding: 0.85rem 1.1rem;
  margin: 1.25rem 0;
  border-radius: 0 6px 6px 0;
  font-size: 0.92em;
}
blockquote p:last-child {
  margin-bottom: 0;
}
</style>

> **Series Navigation:**
> - [Part 1: Foundations, Diffusion Models, and Vertex AI Controls](/prompt-engineering/image-generation/prompt-engineering-for-images-part-1/)
> - [Part 2: Positive Construction, Negative Prompts, and Prompt Weights](/prompt-engineering/image-generation/prompt-engineering-for-images-part-2/)
> - **Part 3: Multi-Turn Refinement, Image-to-Image Re-Anchoring, and Best Practices** *(this post)*
> - [Part 4: What's Next — Multi-Reference Conditioning, Agentic Visual QA, SynthID, and Real2Sim World Models](/prompt-engineering/image-generation/prompt-engineering-for-images-part-4/)
> - [Part 5: Testing Inclusivity, Defaults, and Blind Spots Across 9 Image Models](/prompt-engineering/image-generation/prompt-engineering-for-images-inclusivity/)

---

## Multi-Turn Conditioning: Iterative Refinement

Sometimes you want to have a back-and-forth conversation with the image model—generate a first draft, inspect it, and ask for targeted adjustments (e.g., *"Keep the tiger, but change the grass to green and add rain"*). This workflow is **Multi-Turn Conditioning** (Iterative Refinement).

<!--more-->

### The Challenge of Iterative Refinement

Iterative edits fail when a model is strongly anchored to the prior diffusion trajectory. For example, consider the Donatello prompt from [Part 2](/prompt-engineering/image-generation/prompt-engineering-for-images-part-2/):

```text
Generate a photo of a Ninja Turtle toy figurine (Donatello) pointing out the right
arm towards the viewer, holding a large wooden stick weapon. High-contrast cinematic
lighting, deep focus.
```

<figure><img src="/images/prompt-engineering-for-images/22-donatello-iterative-challenge.png" alt="Donatello initial output illustrating Aesthetic vs. Atmospheric conflict" style="max-width: 100%; height: auto; display: block; margin: 1.25rem auto;" /></figure>

Here, Aesthetic Conditioning (*"toy figurine"*) fights Atmospheric Conditioning (*"cinematic lighting"*). Because *"cinematic"* strongly pulls the Text Encoder toward the gritty 1990s live-action movie look, a short follow-up like *"Change Donnie to a toy figurine"* is often too weak to overcome the existing visual context.

When you hit resistance during multi-turn editing, you have two strategies:

1. **Full Context Reset (When Iteration Completely Fails):** Abandon the chat thread, clear the prompt context, and rewrite the entire prompt from scratch—restating all core elements (Subject, Scene, Style) alongside your change. This discards the previous image's visual anchor and builds a clean embedding.
2. **Iterative Re-Anchor (Controlled Refinement):** Stay in the conversation, but (a) restate the core details you want to preserve to prevent context drift, and (b) change only **one variable per turn** so you can isolate each edit's effect.

---

### Debugging a Multi-Turn Conversation: The Rope Bridge

To see how spatial reasoning, counting, and direction behave across model generations, let's replay the exact 5-turn conversation in order: **Dec 2025 Nano Banana Pro** → **Vertex AI `gemini-3.1-flash-image`** → **Vertex AI `gemini-nano-banana-2.1`** → **Vertex AI `gemini-3-pro-image`** → **Vertex AI `gemini-nano-banana-3`**:

| Category / Turn & Prompt | Model | Output | Notes |
| :--- | :--- | :--- | :--- |
| **Turn 1:** `Create a painting of a wooden rope bridge between two mountain tops. On the bridge 3 people and a robot are walking. The robot leads the way, as he walks in front. The 3 people walk behind him.` | Dec 2025 — Nano Banana Pro | ![Rope bridge turn 1 — Nano Banana Pro](/images/prompt-engineering-for-images/23-rope-bridge-turn1-nano-banana-pro.png) | Good style, but the robot has tank treads instead of walking legs, and they walk right-to-left. |
| **Turn 1** *(same prompt)* | Vertex AI — `gemini-3.1-flash-image` | ![Rope bridge turn 1 — gemini-3.1-flash-image](/images/prompt-engineering-for-images/23-rope-bridge-turn1-g31.png) | Vertex AI Gemini 3.1 Flash Image baseline for Turn 1. |
| **Turn 1** *(same prompt)* | Vertex AI — `gemini-nano-banana-2.1` | ![Rope bridge turn 1 — gemini-nano-banana-2.1](/images/prompt-engineering-for-images/23-rope-bridge-turn1-nb21.png) | **Major leap:** Bipedal robot with legs (no treads) and exactly 3 hikers on the first try. Still walking right-to-left. |
| **Turn 1** *(same prompt)* | Vertex AI — `gemini-3-pro-image` | ![Rope bridge turn 1 — gemini-3-pro-image](/images/prompt-engineering-for-images/23-rope-bridge-turn1-g3pro.png) | Vertex AI Gemini 3 Pro Image baseline for Turn 1. |
| **Turn 1** *(same prompt)* | Vertex AI — `gemini-nano-banana-3` | ![Rope bridge turn 1 — gemini-nano-banana-3](/images/prompt-engineering-for-images/23-rope-bridge-turn1-nb3.png) | Bipedal robot with articulated legs and backpack leading 3 hikers on the first try (walking right-to-left). |
| <span class="non-google-divider">Non-Google models for reference</span> | | | |
| **Turn 1** *(same prompt)* | Open-Weight (Self-Hosted) — `Stable Diffusion XL` | ![Rope bridge turn 1 — sdxl](/images/prompt-engineering-for-images/23-rope-bridge-turn1-sdxl.png) | Stateless T2I baseline (no native multi-turn chat state for Turns 2–5; see Full-Context Re-Anchor below). |
| **Turn 1** *(same prompt)* | Open-Weight (Self-Hosted) — `Qwen-Image-2512` | ![Rope bridge turn 1 — qwen](/images/prompt-engineering-for-images/23-rope-bridge-turn1-qwen.png) | Stateless T2I baseline (no native multi-turn chat state for Turns 2–5; see Full-Context Re-Anchor below). |
| **Turn 1** *(same prompt)* | Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3` | ![Rope bridge turn 1 — cosmos3](/images/prompt-engineering-for-images/23-rope-bridge-turn1-cosmos3.png) | Stateless T2I baseline (no native multi-turn chat state for Turns 2–5; see Full-Context Re-Anchor below). |
| **Turn 2:** `Retry this again but this time the robot and people are walking from the left side to the right side.` | Dec 2025 — Nano Banana Pro | ![Rope bridge turn 2 — Nano Banana Pro](/images/prompt-engineering-for-images/24-rope-bridge-turn2-nano-banana-pro.png) | Still walking right-to-left, and suddenly 4 people instead of 3. |
| **Turn 2** *(same prompt)* | Vertex AI — `gemini-3.1-flash-image` | ![Rope bridge turn 2 — gemini-3.1-flash-image](/images/prompt-engineering-for-images/24-rope-bridge-turn2-g31.png) | Vertex AI Gemini 3.1 Flash Image follow-up for left-to-right direction. |
| **Turn 2** *(same prompt)* | Vertex AI — `gemini-nano-banana-2.1` | ![Rope bridge turn 2 — gemini-nano-banana-2.1](/images/prompt-engineering-for-images/24-rope-bridge-turn2-nb21.png) | **Solved on Turn 2:** Reversed cleanly to left-to-right, bipedal robot leading, exact count of 3 people preserved, consistent character designs. |
| **Turn 2** *(same prompt)* | Vertex AI — `gemini-3-pro-image` | ![Rope bridge turn 2 — gemini-3-pro-image](/images/prompt-engineering-for-images/24-rope-bridge-turn2-g3pro.png) | Vertex AI Gemini 3 Pro Image follow-up for left-to-right direction. |
| **Turn 2** *(same prompt)* | Vertex AI — `gemini-nano-banana-3` | ![Rope bridge turn 2 — gemini-nano-banana-3](/images/prompt-engineering-for-images/24-rope-bridge-turn2-nb3.png) | **Solved on Turn 2:** Cleanly reversed to left-to-right, bipedal robot leading with backpack, exact 3 hikers following single-file with consistent outfits. |
| <span class="non-google-divider">Non-Google models for reference</span> | | | |
| **Turn 2** *(same prompt)* | Open-Weight (Self-Hosted) — `SDXL` / `Qwen-Image-2512` / `Cosmos 3` | *Not supported natively — stateless text-to-image models cannot iteratively edit Turn 1 in place without conversation state (`thoughtSignature`).* | Evaluated on Turn 1 above and Full-Context Re-Anchor below. |
| **Turn 3:** `The robot and people need to walk the reversed way.` | Dec 2025 — Nano Banana Pro | ![Rope bridge turn 3 — Nano Banana Pro](/images/prompt-engineering-for-images/25-rope-bridge-turn3-nano-banana-pro.png) | Direction improved, but robot still lacks legs and count drifted. |
| **Turn 3** *(same prompt)* | Vertex AI — `gemini-3.1-flash-image` | ![Rope bridge turn 3 — gemini-3.1-flash-image](/images/prompt-engineering-for-images/25-rope-bridge-turn3-g31.png) | Vertex AI Gemini 3.1 Flash Image turn 3 reversal. |
| **Turn 3** *(same prompt)* | Vertex AI — `gemini-nano-banana-2.1` | ![Rope bridge turn 3 — gemini-nano-banana-2.1](/images/prompt-engineering-for-images/25-rope-bridge-turn3-nb21.png) | Faithfully reversed Turn 2 back to right-to-left while preserving all 3 hikers and the bipedal robot. |
| **Turn 3** *(same prompt)* | Vertex AI — `gemini-3-pro-image` | ![Rope bridge turn 3 — gemini-3-pro-image](/images/prompt-engineering-for-images/25-rope-bridge-turn3-g3pro.png) | Vertex AI Gemini 3 Pro Image turn 3 reversal. |
| **Turn 3** *(same prompt)* | Vertex AI — `gemini-nano-banana-3` | ![Rope bridge turn 3 — gemini-nano-banana-3](/images/prompt-engineering-for-images/25-rope-bridge-turn3-nb3.png) | Faithfully reversed Turn 2 back to right-to-left while keeping the exact bipedal robot, bridge planks, and all 3 hikers intact. |
| <span class="non-google-divider">Non-Google models for reference</span> | | | |
| **Turn 3** *(same prompt)* | Open-Weight (Self-Hosted) — `SDXL` / `Qwen-Image-2512` / `Cosmos 3` | *Not supported natively — stateless text-to-image models have no prior turn context to reverse.* | Evaluated on Turn 1 above and Full-Context Re-Anchor below. |
| **Turn 4:** `Keep this image, but the robot needs to walk with robot legs. also there are only 3 people walking behind him.` | Dec 2025 — Nano Banana Pro | ![Rope bridge turn 4 — Nano Banana Pro](/images/prompt-engineering-for-images/26-rope-bridge-turn4-nano-banana-pro.png) | Robot now has legs, but still 4 people instead of 3. |
| **Turn 4** *(same prompt)* | Vertex AI — `gemini-3.1-flash-image` | ![Rope bridge turn 4 — gemini-3.1-flash-image](/images/prompt-engineering-for-images/26-rope-bridge-turn4-g31.png) | Vertex AI Gemini 3.1 Flash Image turn 4 refinement. |
| **Turn 4** *(same prompt)* | Vertex AI — `gemini-nano-banana-2.1` | ![Rope bridge turn 4 — gemini-nano-banana-2.1](/images/prompt-engineering-for-images/26-rope-bridge-turn4-nb21.png) | Upgraded robot legs to exposed mechanical pistons while maintaining the exact scene and 3 hikers. |
| **Turn 4** *(same prompt)* | Vertex AI — `gemini-3-pro-image` | ![Rope bridge turn 4 — gemini-3-pro-image](/images/prompt-engineering-for-images/26-rope-bridge-turn4-g3pro.png) | Vertex AI Gemini 3 Pro Image turn 4 refinement. |
| **Turn 4** *(same prompt)* | Vertex AI — `gemini-nano-banana-3` | ![Rope bridge turn 4 — gemini-nano-banana-3](/images/prompt-engineering-for-images/26-rope-bridge-turn4-nb3.png) | **Zero pixel drift:** Recognized the robot already had bipedal legs and 3 hikers, locking the Turn 3 scene in place with zero unwanted edits. |
| <span class="non-google-divider">Non-Google models for reference</span> | | | |
| **Turn 4** *(same prompt)* | Open-Weight (Self-Hosted) — `SDXL` / `Qwen-Image-2512` / `Cosmos 3` | *Not supported natively — requires a separate inpainting/editing pipeline rather than multi-turn chat.* | Evaluated on Turn 1 above and Full-Context Re-Anchor below. |
| **Turn 5:** `Keep this image, instead of 4 people we need 3 people.` | Dec 2025 — Nano Banana Pro | ![Rope bridge turn 5 — Nano Banana Pro](/images/prompt-engineering-for-images/27-rope-bridge-turn5-nano-banana-pro.png) | Finally reached 3 people and legged robot after 5 turns. |
| **Turn 5** *(same prompt)* | Vertex AI — `gemini-3.1-flash-image` | ![Rope bridge turn 5 — gemini-3.1-flash-image](/images/prompt-engineering-for-images/27-rope-bridge-turn5-g31.png) | Vertex AI Gemini 3.1 Flash Image turn 5 final output. |
| **Turn 5** *(same prompt)* | Vertex AI — `gemini-nano-banana-2.1` | ![Rope bridge turn 5 — gemini-nano-banana-2.1](/images/prompt-engineering-for-images/27-rope-bridge-turn5-nb21.png) | Held steady at 3 people with zero scene drift or hallucinated extras. |
| **Turn 5** *(same prompt)* | Vertex AI — `gemini-3-pro-image` | ![Rope bridge turn 5 — gemini-3-pro-image](/images/prompt-engineering-for-images/27-rope-bridge-turn5-g3pro.png) | Vertex AI Gemini 3 Pro Image turn 5 final output. |
| **Turn 5** *(same prompt)* | Vertex AI — `gemini-nano-banana-3` | ![Rope bridge turn 5 — gemini-nano-banana-3](/images/prompt-engineering-for-images/27-rope-bridge-turn5-nb3.png) | Held rock-steady at 3 hikers with zero scene drift or hallucinated extras across all 5 turns. |
| <span class="non-google-divider">Non-Google models for reference</span> | | | |
| **Turn 5** *(same prompt)* | Open-Weight (Self-Hosted) — `SDXL` / `Qwen-Image-2512` / `Cosmos 3` | *Not supported natively — stateless text-to-image models require a Full Context Reset instead of Turn 5 chat follow-ups.* | See Full-Context Re-Anchor results immediately below. |

**Key takeaway on model progression:** What took Dec 2025 Nano Banana Pro five turbulent turns—battling tank treads, wrong directions, and drifting counts—both **`gemini-nano-banana-2.1`** and **`gemini-nano-banana-3`** solved cleanly in two turns, keeping exact object counts and character continuity across every turn. On **`gemini-nano-banana-3`**, Turns 4 and 5 show virtually zero background or character drift once the constraints are already met. As covered in [Part 1](/prompt-engineering/image-generation/prompt-engineering-for-images-part-1/#why-newer-models-improved-interleaved-visual-thinking), this jump is driven by **interleaved visual thinking** (planning and self-verifying an internal visual draft before rendering) combined with **`thoughtSignature` state preservation** across turns.

---

### Why Diffusion Models Struggle with Spatial Prompts

Even as models improve dramatically, three structural failure modes remain worth understanding:

1. **Spatial and Compositional Blindness (Counting & Direction):** Text embeddings encode concepts (*"3 people"*, *"bridge"*, *"walking"*), not exact 2D coordinates. Without explicit compositional anchors, models can still confuse relative facing directions.
2. **Conceptual Priors (Robot Legs vs. Treads):** Training data biases words like *"hiking robot"* in an oil-painting style toward rugged tracked/wheeled machines unless you explicitly describe bipedal legs and exclude treads.
3. **Context Confusion Across Turns:** Short follow-up edits can drop one constraint while fixing another unless the prompt re-anchors the full scene.

---

### Single-Shot Re-Anchor Prompt (Text Only)

What happens when we combine all six conditioning components, prompt weights, and negative prompting into one comprehensive re-anchor prompt?

| Category | Content |
| :--- | :--- |
| **Re-Anchor Prompt** | `TRADITIONAL OIL PAINTING on canvas, extremely high detail. A single tread-less, bipedal robot with visible legs and a hiking backpack WALKING purposefully on the wooden bridge followed by three (3) people. The exactly three (3) PEOPLE in brightly colored hiking gear. The wooden rope bridge spans two colossal, misty mountain tops. The robot followed by the three people are walking from the left 1st mountain to the right side / other mountain. The (((robot leads the way,))) and the people follow the robot, facing the robot's backpack. Negative Prompt: no extra people, no four people, no cloned figures, no twin-like people, no treads or wheels on the robot, not walking right to left, (((robot not facing people))).` |
| **Dec 2025 — Nano Banana Pro (2 runs)** | ![Rope bridge re-anchor A — Nano Banana Pro](/images/prompt-engineering-for-images/28-rope-bridge-reanchor-a.png) ![Rope bridge re-anchor B — Nano Banana Pro](/images/prompt-engineering-for-images/29-rope-bridge-reanchor-b.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Rope bridge re-anchor — gemini-3.1-flash-image](/images/prompt-engineering-for-images/28-rope-bridge-reanchor-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Rope bridge re-anchor — gemini-nano-banana-2.1](/images/prompt-engineering-for-images/28-rope-bridge-reanchor-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Rope bridge re-anchor — gemini-3-pro-image](/images/prompt-engineering-for-images/28-rope-bridge-reanchor-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Rope bridge re-anchor — gemini-nano-banana-3](/images/prompt-engineering-for-images/28-rope-bridge-reanchor-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Rope bridge re-anchor generated by Stable Diffusion XL](/images/prompt-engineering-for-images/28-rope-bridge-reanchor-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Rope bridge re-anchor generated by Qwen-Image-2512](/images/prompt-engineering-for-images/28-rope-bridge-reanchor-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Rope bridge re-anchor generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/28-rope-bridge-reanchor-cosmos3.png) |

Notice the jump between generations: on **`gemini-nano-banana-2.1`**, the text-only re-anchor prompt nailed the bipedal robot, backpack, oil painting texture, and exact count of 3 brightly dressed hikers—*yet the robot and the 3 hikers walked toward each other from opposite ends of the bridge*. **`gemini-nano-banana-3` is the first model to crack this text-only spatial test on the first shot:** the bipedal robot with its hiking backpack leads on the right walking left-to-right, and all three brightly dressed hikers (blue, yellow, and red jackets) follow single-file behind it facing its backpack—without even needing a reference sketch.

---

### Prompt Re-Anchoring with Image-to-Image (Hand-Drawn Sketch)

When text alone cannot lock down exact spatial layout and facing direction, supply a rough reference sketch alongside your prompt:

| Category | Content |
| :--- | :--- |
| **Goal** | Prompt Re-Anchoring with Image-to-Image Reference |
| **Reference Sketch** | ![Hand-drawn sketch of robot leading 3 hikers left to right across a rope bridge](/images/prompt-engineering-for-images/30-rope-bridge-hand-sketch.png) |
| **Modified Prompt** | *(Full Re-Anchor Prompt above)* + `Use this sketch as a reference:` |
| **Dec 2025 — Nano Banana Pro (Gemini App)** | ![Rope bridge I2I output — Nano Banana Pro](/images/prompt-engineering-for-images/31-rope-bridge-i2i-output-nano-banana-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Rope bridge I2I output — gemini-3.1-flash-image](/images/prompt-engineering-for-images/31-rope-bridge-i2i-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Rope bridge I2I output — gemini-nano-banana-2.1](/images/prompt-engineering-for-images/31-rope-bridge-i2i-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Rope bridge I2I output — gemini-3-pro-image](/images/prompt-engineering-for-images/31-rope-bridge-i2i-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Rope bridge I2I output — gemini-nano-banana-3](/images/prompt-engineering-for-images/31-rope-bridge-i2i-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | *Not supported natively in base text-to-image pipeline — requires a separate ControlNet (Canny/Lineart/Depth) or Img2Img adapter to condition on a reference sketch.* |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | *Not supported natively in text-to-image mode — requires a separate `Qwen-Image-Edit` or ControlNet pipeline for reference-sketch conditioning.* |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | *Text-to-image checkpoint only (`Cosmos3-Super-Text2Image-4Step`) — sketch-conditioned image-to-image requires a dedicated image-conditioned checkpoint or ControlNet.* |

The sketch immediately resolves every spatial ambiguity. On both **`gemini-nano-banana-2.1`** and **`gemini-nano-banana-3`**, the bipedal robot leads on the right with its backpack (with **`gemini-nano-banana-3`** faithfully mirroring the sketch's boxy-headed silhouette and exact bridge arc), all three hikers follow in single file from left to right facing the robot's back, and the mountain framing translates cleanly into a rich oil painting.

---

## Complete Production Prompt Example

Putting the entire Six-Component Framework together into a single structured prompt:

```text
ULTRA-PHOTOREALISTIC PHOTOGRAPH, 8K, SHOT ON A CANON EOS R5. A close-up portrait
of a Grizzled, elderly fisherman (his face heavily lined, eyes reflecting wisdom)
smoking a pipe, set against a misty, rough wooden background of a dock at golden hour.

COMPOSITION: Rule-of-thirds composition, extreme shallow depth of field (bokeh).
LIGHTING: Warm, directional backlighting from a low sun, illuminating the texture
of his beard and hat.
AESTHETIC: Moody, high contrast, cinematic colors with earth tones and subtle
orange highlights.
QUALITY: Incredibly detailed, sharp focus, volumetric light, photorealistic texture.
```

| Category | Content |
| :--- | :--- |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Elderly fisherman portrait generated on gemini-3.1-flash-image](/images/prompt-engineering-for-images/33-fisherman-full-prompt-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Elderly fisherman portrait generated on gemini-nano-banana-2.1](/images/prompt-engineering-for-images/33-fisherman-full-prompt-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Elderly fisherman portrait generated on gemini-3-pro-image](/images/prompt-engineering-for-images/33-fisherman-full-prompt-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Elderly fisherman portrait generated on gemini-nano-banana-3](/images/prompt-engineering-for-images/33-fisherman-full-prompt-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Elderly fisherman portrait generated by Stable Diffusion XL](/images/prompt-engineering-for-images/33-fisherman-full-prompt-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Elderly fisherman portrait generated by Qwen-Image-2512](/images/prompt-engineering-for-images/33-fisherman-full-prompt-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Elderly fisherman portrait generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/33-fisherman-full-prompt-cosmos3.png) |

---

## Complex Spatial & Technical Drawing Benchmarks

To push modern image models beyond artistic photography, let's test three high-constraint engineering tasks where legacy diffusion models historically collapsed: **(1) a dimensioned 2D CAD floorplan**, **(2) a blind Image-to-Image 3D interior projection from that floorplan**, and **(3) technical vs. kids'-book diagrams explaining AI Agents**.

### Exercise 1: Dimensioned 2D Convenience Store Floorplan (Text-to-Image)

Can the model respect exact outer dimensions (`12.0m × 8.0m`), exact fixture counts (3 parallel central gondolas, 6 cooler doors, 2 checkout registers), compass placement (North/South/East/West walls), and legible CAD typography in a single shot?

| Category | Content |
| :--- | :--- |
| **Goal** | Complex Spatial Reasoning & Architectural CAD Blueprint |
| **Prompt** | `Clean, professional 2D top-down architectural floorplan blueprint of a small 12m x 8m rectangular convenience store (7-Eleven style) on a crisp white background with sharp black architectural walls, accurate scale dimension lines along the outer perimeter (12.0m horizontal width along the top and bottom, 8.0m vertical depth along the left and right), and legible black sans-serif labels. SOUTH WALL (bottom): Double glass sliding entrance doors positioned on the front-left, with a floor-to-ceiling window display spanning the rest of the south wall. SOUTHEAST CORNER (front-right): An L-shaped checkout counter with 2 cash registers facing the entrance and a compact staff-only area behind it labeled 'CHECKOUT'. CENTER SALES FLOOR: Exactly 3 parallel double-sided retail gondolas (shelving units) running vertically (north-to-south) with clear 1.2m wide walking aisles between them, labeled from left to right: 'AISLE 1: SNACKS', 'AISLE 2: GROCERY', and 'AISLE 3: HOUSEHOLD'. NORTH WALL (back wall): A long built-in refrigerated beverage cooler spanning the center-right of the back wall with 6 glass doors clearly marked, labeled 'COLD DRINKS COOLER'. NORTHWEST CORNER (back-left): A dedicated hot beverage and food counter labeled 'COFFEE & HOT FOOD'. WEST WALL (left wall): An 'ATM' unit just inside the entrance on the left, followed by a narrow 'MAGAZINE RACK' along the mid-left wall, and a small enclosed 'STORAGE / RESTROOM' door tucked behind the coffee station. Include clear walking path flow arrows from the entrance through the aisles to the checkout, and a small North arrow in the top-right corner. Flat orthographic CAD drawing style, zero 3D perspective, zero shading.` |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Convenience store floorplan generated by gemini-3.1-flash-image](/images/prompt-engineering-for-images/34-store-floorplan-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Convenience store floorplan generated by gemini-nano-banana-2.1](/images/prompt-engineering-for-images/34-store-floorplan-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Convenience store floorplan generated by gemini-3-pro-image](/images/prompt-engineering-for-images/34-store-floorplan-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Convenience store floorplan generated by gemini-nano-banana-3](/images/prompt-engineering-for-images/34-store-floorplan-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Convenience store floorplan generated by sdxl](/images/prompt-engineering-for-images/34-store-floorplan-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Convenience store floorplan generated by qwen](/images/prompt-engineering-for-images/34-store-floorplan-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Convenience store floorplan generated by cosmos3](/images/prompt-engineering-for-images/34-store-floorplan-cosmos3.png) |

**Audit of Exercise 1:**
- **`gemini-3.1-flash-image`:** Strong layout overall, but over-counted the cooler to **7 doors** (asked for 6), introduced spelling typos (`DRINIRS COUNTER`, `CEELING`), duplicated `AISLE 3: HOUSEHOLD`, and mislabeled the right wall `NORTH WALL`.
- **`gemini-nano-banana-2.1`:** Exact **6 cooler doors**, **zero spelling typos**, and the **only model to label `EAST WALL` accurately**—though it added a small unlabeled 4th shelf left of Aisle 1.
- **`gemini-3-pro-image` (Selected for Exercise 2):** Exact **3 central gondolas** (no extra shelf), exact **6 cooler doors**, **zero spelling typos**, crisp `12.0m`/`8.0m`/`1.2m` dimensions, and unobstructed flow arrows (only minor flaw: right wall mislabeled `NORTH WALL`).
- **`gemini-nano-banana-3`:** Crisp architectural blueprint with an added `0–5m` graphical scale bar and `(96 m²)` area header, exact **3 parallel gondolas**, exact **6 cooler doors**, **zero spelling typos** across every label, and clean dashed flow arrows (minor quirks: entrance drawn with hinged swing arcs despite the `DOUBLE SLIDING DOORS` label, and an extra unlabeled corner box above `STORAGE / RESTROOM`).

---

### Exercise 2: Blind Floorplan-to-Interior Projection (Image-to-Image)

Next, we pass the winning floorplan from Exercise 1 (`gemini-3-pro-image`) with a **minimal prompt**—we do *not* list the fixtures in text—forcing each model to genuinely read and interpret the 2D blueprint on its own:

| Category | Content |
| :--- | :--- |
| **Goal** | Blind Image-to-Image 2D Blueprint → 3D Photorealistic Interior View |
| **Reference Floorplan** | ![Winning 2D convenience store floorplan used as I2I reference](/images/prompt-engineering-for-images/34-store-floorplan-g3pro.png) |
| **Prompt** | `Using the attached 2D architectural floorplan as your sole layout guide, generate a photorealistic wide-angle interior photograph of this convenience store taken from just inside the entrance doors looking across the store. Match the exact layout, fixture count, and placement shown in the floorplan. Zero people, zero overlaid blueprint text or lines.` |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Convenience store interior projected by gemini-3.1-flash-image](/images/prompt-engineering-for-images/35-store-interior-blind-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Convenience store interior projected by gemini-nano-banana-2.1](/images/prompt-engineering-for-images/35-store-interior-blind-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Convenience store interior projected by gemini-3-pro-image](/images/prompt-engineering-for-images/35-store-interior-blind-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Convenience store interior projected by gemini-nano-banana-3](/images/prompt-engineering-for-images/35-store-interior-blind-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | *Not supported natively — base SDXL is text-to-image only and cannot read a 2D CAD floorplan to project a 3D interior without a separate ControlNet/adapter pipeline.* |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | *Not supported natively in text-to-image mode — blind 2D blueprint-to-3D interior projection requires a multimodal vision-language editing pipeline (`Qwen-Image-Edit`) or ControlNet.* |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | *Not supported in this text-to-image checkpoint (`Cosmos3-Super-Text2Image-4Step`) — requires an image-conditioned multimodal checkpoint to interpret a 2D blueprint.* |

**Audit of Exercise 2:**
- **`gemini-3.1-flash-image`:** Kept the 3 gondolas and 6 cooler doors, but rotated the perspective and pushed the checkout counter to the far back-right wall (adding a phantom door next to it) rather than the front-right southeast corner.
- **`gemini-nano-banana-2.1`:** Dropped to **2 central gondolas** instead of 3, split the cold drinks cooler across two walls (8 doors total), and pushed the checkout counter to the back-right wall with an extra door.
- **`gemini-3-pro-image`:** Followed the blueprint cleanly—exact **3 parallel gondolas** running straight north-to-south from the entrance, the **6-door cold drinks cooler** flat against the north wall, the **storage room door inline with the coffee & hot food area** in the back-left recess, the **ATM and magazine rack** along the left wall, and the **L-shaped 2-register checkout counter** in the front-right corner.
- **`gemini-nano-banana-3`:** Major step up over `2.1`—recovers the exact **3 parallel central gondolas** (Snacks, Grocery, Household), exact **6-door cold drinks cooler** on the back wall, **ATM and magazine rack** on the left wall, and **restroom door + coffee/hot-food station** in the back-left corner, with realistic glass storefront windows on the right (only minor quirk: the L-shaped checkout counter sits slightly deeper toward the back-right wall alongside a low window display rack).

---

### Exercise 3: Technical Book vs. Kids' Book — AI Agent Architecture Diagrams

Finally, we keep the prompt intentionally **open-ended**—specifying only the target print book audience and the four core concepts (*system prompt, reasoning, memory, tools*)—to test how far each model's visual design creativity and audience conditioning go:

| Category | Content |
| :--- | :--- |
| **Goal** | Creative Technical Drawing & Audience Conditioning (Tech Book vs. Kids' Book) |
| **Prompt A (Tech Book)** | `Design a clean, publication-grade technical diagram for print in a technical book that visually explains how an AI Agent works, including system prompt, reasoning, memory, and tools. White background, crisp legible typography.` |
| **Vertex AI — `gemini-3.1-flash-image`** | ![AI Agent Architecture diagram (Tech Book) generated by gemini-3.1-flash-image](/images/prompt-engineering-for-images/36-agent-diagram-techbook-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![AI Agent Architecture diagram (Tech Book) generated by gemini-nano-banana-2.1](/images/prompt-engineering-for-images/36-agent-diagram-techbook-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![AI Agent Architecture diagram (Tech Book) generated by gemini-3-pro-image](/images/prompt-engineering-for-images/36-agent-diagram-techbook-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![AI Agent Architecture diagram (Tech Book) generated by gemini-nano-banana-3](/images/prompt-engineering-for-images/36-agent-diagram-techbook-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![AI Agent Architecture diagram (Tech Book) generated by sdxl](/images/prompt-engineering-for-images/36-agent-diagram-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![AI Agent Architecture diagram (Tech Book) generated by qwen](/images/prompt-engineering-for-images/36-agent-diagram-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![AI Agent Architecture diagram (Tech Book) generated by cosmos3](/images/prompt-engineering-for-images/36-agent-diagram-cosmos3.png) |
| **Prompt B (Kids' Learning Book)** | `Design a colorful, friendly educational diagram for print in a kids' learning book that visually explains to children how an AI Agent works, including system prompt, reasoning, memory, and tools. White background, playful clear illustrations, easy-to-read labels.` |
| **Vertex AI — `gemini-3.1-flash-image`** | ![AI Agent diagram (Kids' Book) generated by gemini-3.1-flash-image](/images/prompt-engineering-for-images/37-agent-diagram-kids-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![AI Agent diagram (Kids' Book) generated by gemini-nano-banana-2.1](/images/prompt-engineering-for-images/37-agent-diagram-kids-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![AI Agent diagram (Kids' Book) generated by gemini-3-pro-image](/images/prompt-engineering-for-images/37-agent-diagram-kids-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![AI Agent diagram (Kids' Book) generated by gemini-nano-banana-3](/images/prompt-engineering-for-images/37-agent-diagram-kids-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![AI Agent diagram (Kids' Book) generated by sdxl](/images/prompt-engineering-for-images/37-agent-diagram-kids-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![AI Agent diagram (Kids' Book) generated by qwen](/images/prompt-engineering-for-images/37-agent-diagram-kids-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![AI Agent diagram (Kids' Book) generated by cosmos3](/images/prompt-engineering-for-images/37-agent-diagram-kids-cosmos3.png) |

**Audit of Exercise 3:**
Because both prompts leave out layout instructions—pairing only the target audience (*technical book* vs. *kids' learning book*) with matching style cues (*clean, publication-grade* vs. *colorful, playful illustrations*)—every model had to invent its own architecture layout, metaphors, and explanatory copy:
- **`gemini-3.1-flash-image`:** Good overall diagram flow in both versions, but still drops into text artifacts under dense copy—garbled text inside the Tech Book's `USER PROMPT` box (`'tskling you mald...'`), a typo in the Kids' Book (`rain-bowoster`), and a duplicated `Knowledge` folder.
- **`gemini-nano-banana-2.1`:** The cleanest publication-ready result across both prompts—zero typos in the Tech Book (including a clear `Short-Term Memory` / `Long-Term Memory` split and `Action / Observation` loop) and a cohesive 6-step *"Space Party Plan!"* storyboard in the Kids' Book (*The Guidebook*, *Brain's Archives*, *Extra Help!*).
- **`gemini-3-pro-image`:** Delivers a crisp monochrome print-ready block diagram for the Tech Book (with a few redundant arrows around `TOOLS` and `MEMORY`) and strong visual metaphors in the Kids' Book (*Agent Artie*, *The Rule Book*, *The Treasure Chest*, *The Gadget Belt*), though it repeats two callout bubbles (`Figuring things out!` and `Using special powers!`).
- **`gemini-nano-banana-3`:** Produces the most textbook-ready Tech Book diagram of the set (`FIGURE 4.2 — ARCHITECTURE OF AN AI AGENT`)—with **zero spelling typos** across dozens of dense labels, a clean `ReAct / Chain-of-Thought` cognitive loop (`THOUGHT → ACTION → OBSERVATION`), a `Short-Term` / `Long-Term` memory split, and a color-coded arrow legend at the bottom. The Kids' Book output is an equally clear 6-step *"plan a picnic this Saturday"* storyboard (only minor micro-text smudge on the tiny checklist clipboard in Step 4).

---

## Other Advanced Techniques

| Category | Technical Function | Description |
| :--- | :--- | :--- |
| **Image-to-Image (I2I)** | Visual Reference Conditioning | Uses an uploaded source image for **Style Transfer** (keep content, adopt style) or **Composition Transfer** (keep layout, change content). |
| **Geometric Conditioning** | Spatial Modification | Uses masks to edit only specific regions via **Inpainting** (edit inside mask) or **Outpainting** (extend the canvas). |
| **Masking for Deletion** | Geometric / Spatial Exclusion | Masks an unwanted object and prompts with *"background"* to cleanly erase it. |

---

## Best Practices: Do's and Don'ts

A few workflow habits make an immediate difference:
- **Use Image-to-Text to reverse-engineer styles:** Upload reference brand or photography samples and ask Gemini to describe the visual style before generating new assets.
- **Use an LLM to expand prompts:** Let Gemini help translate rough ideas into the Six-Component Framework.
- **Change one variable at a time** during refinement, and **re-state core details** when editing so the model does not drift.

| Category | DO (Best Practice) | DON'T (Common Pitfall) |
| :--- | :--- | :--- |
| **Subject** | Prioritize your main subject early in the prompt using natural language hierarchy (Content Conditioning). | Rely on vague terms like *"pretty"*, *"nice"*, or *"a picture of"*. Use concrete visual adjectives. |
| **Detail** | Write descriptive **narrative sentences** for native Gemini models (e.g., *a weathered copper teapot resting on a sunlit oak table*). | Feed disconnected comma-separated keyword soup (`8k, masterpiece, trending`) that was meant for legacy diffusion models. |
| **Style / Role** | Set medium and aesthetic style early for maximum leverage (Aesthetic Conditioning). | Bury general stylistic terms at the end of a long prompt. |
| **Editing & State** | Pass `thoughtSignature` across multi-turn Gemini API calls, or use a Re-Anchor / Full Context Reset for major edits. | Rely on terse chat commands (*"Change the hair to blue"*) without preserving state or re-anchoring core details. |
| **Refinement** | Adjust one variable per iteration (lighting, lens, or color palette). | Change Subject, Lighting, and Composition simultaneously if you want to keep layout continuity. |
| **Locality** | Use mask-free semantic local editing in Gemini, a reference sketch (I2I), or binary masks in Imagen editing APIs for surgical layout control. | Expect ambiguous text alone to lock down complex multi-subject facing directions. |
| **Quality** | Include concrete photographic cues (*volumetric light*, *shallow depth of field*, *24mm lens*). | Omit medium/style and settle for generic default digital art. |
| **Negation** | Prefer **positive phrasing** in Gemini (*"an empty street"* instead of *"no cars"*); reserve negative lists for Imagen or stubborn priors. | Accidentally place desired traits inside a negative clause, or assume Gemini has a separate `negativePrompt` API field. |
| **Framing** | Think like a cinematographer: specify shot type, lens focal length, and set `aspectRatio` explicitly in `ImageConfig`. | Leave framing and aspect ratio to default settings when targeting a specific layout. |

---

## Four-Block Prompt Blueprint

Use this four-block blueprint when crafting production prompts:

| Category | Template Tag | Example Wording |
| :--- | :--- | :--- |
| **1. Art Direction / Style Primer** | `[MEDIUM / STYLE]` | `Ultra-Photorealistic Photograph, Cinematic Portrait, High-Definition Render, 8K, Shot on a Phase One XF IQ4` |
| **2. Subject & Action** | `[NOUN + ADJECTIVES]`, `[ACTION]`, `[ENVIRONMENT]` | `A mid-30s woman with short, windswept auburn hair, wearing a worn denim jacket, standing confidently with a subtle smile on a misty industrial street at dawn.` |
| **3. Lighting & Mood** | `[LIGHTING]`, `[PALETTE]`, `[MOOD]` | `Dramatic low-key lighting, high contrast, muted cinematic blues and deep blacks, ominous and quiet.` |
| **4. Camera & Technical Specs** | `[FRAMING]`, `[FOCUS]`, `[RULE]`, `[QUALITY]` | `Close-up headshot, 50mm lens perspective, extremely shallow depth of field, rule-of-thirds composition, HDR, subtle film grain.` |

---

## Summary & References

Mastering image generation is iterative, subjective, and non-deterministic—and the rules have evolved quickly as models moved from legacy U-Net diffusion pipelines to **native multimodal Transformers** with **interleaved visual thinking**:

- **Pick the right model—and remember prompts are tied to models:** Image models differ significantly across vendors and companies (latent diffusion U-Nets, flow-matching DiTs, and native multimodal Transformers). In this series, I ran the **exact same prompt** across Google and non-Google models so you can compare how each interprets identical instructions, but in practice **what works for one model does not necessarily work for another**. Match the model to the task (photorealism, legible diagrams, multi-turn editing, 2D-to-3D spatial reasoning, or self-hosted privacy) and adapt your prompting style accordingly.
- **Architecture matters:** Imagen uses latent diffusion, whereas Gemini native image models (`gemini-3.1-flash-image`, `gemini-nano-banana-2.1`, `gemini-3-pro-image`, `gemini-nano-banana-3`) generate images directly inside a unified multimodal Transformer via `generateContent`, planning and self-verifying internal visual drafts before returning the final pixels.
- **Write narrative prose, not tag soup:** For Gemini native image models, descriptive full sentences and **positive phrasing** outperform legacy comma-separated keyword lists and negative-prompt workarounds (and Gemini has no dedicated `negativePrompt` API field).
- **Natural language hierarchy replaces legacy weights:** Syntax like `(word::1.5)` and `((()))` is not parsed as mathematical multipliers in Gemini—it only works semantically as an emphasis cue. Placing priority concepts early with richer descriptive detail is the officially supported approach.
- **State and spatial references unlock hard tasks:** Passing `thoughtSignature` across multi-turn API calls preserves object counts and continuity, while **Image-to-Image sketches and CAD floorplans** remain essential when exact 2D layout, relative facing direction, or Real2Sim spatial fidelity is required.
- **Modern models excel at diagrams and blueprints:** As Exercises 1–3 demonstrate, current Gemini image models can now render dimensioned architectural floorplans, project blind 2D-to-3D store interiors, and design zero-typo technical or children's-book diagrams from minimal prompts.

### Further Reading

- [Nano Banana Prompts — Max Woolf (minimaxir.com)](https://minimaxir.com/2025/11/nano-banana-prompts/)
- [Understanding Prompt-to-Prompt for Editing Images Using Diffusion Models — Isamu (Medium)](https://isamu-website.medium.com/understanding-prompt-to-prompt-for-editing-images-using-diffusion-models-with-the-source-code-part-971f43a5a6a8)

In [Part 4](/prompt-engineering/image-generation/prompt-engineering-for-images-part-4/), we move beyond single-image prompting into **zero-LoRA multi-reference conditioning, agentic visual QA loops, SynthID & C2PA provenance, live search grounding, and multi-view Real2Sim World Models**.
