---
title: "Prompt Engineering for Images (Part 2): The Six-Component Framework, Negative Prompts, and Prompt Weights"
description: "Master Positive Construction, Negative Prompting, In-Prompt Subject Removal, and Prompt Weighting with side-by-side comparisons against gemini-nano-banana-2.1 and gemini-nano-banana-3 on Vertex AI."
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
featured: featured-prompt-images-part-2
date: 2026-12-21 10:00:00
---

Master the Six-Component Framework, Positive Construction, Negative Prompting, In-Prompt Subject Removal, and Prompt Weighting—comparing Dec 2025 baselines side by side with `gemini-3.1-flash-image`, `gemini-nano-banana-2.1`, `gemini-3-pro-image`, and `gemini-nano-banana-3` on Vertex AI.

<!--more-->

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
> - **Part 2: Positive Construction, Negative Prompts, and Prompt Weights** *(this post)*
> - [Part 3: Multi-Turn Refinement, Image-to-Image Re-Anchoring, and Best Practices](/prompt-engineering/image-generation/prompt-engineering-for-images-part-3/)
> - [Part 4: What's Next — Multi-Reference Conditioning, Agentic Visual QA, SynthID, and Real2Sim World Models](/prompt-engineering/image-generation/prompt-engineering-for-images-part-4/)
> - [Part 5: Testing Inclusivity, Defaults, and Blind Spots Across 9 Image Models](/prompt-engineering/image-generation/prompt-engineering-for-images-inclusivity/)

---

## Image Prompting Techniques

In [Part 1](/prompt-engineering/image-generation/prompt-engineering-for-images-part-1/), we looked under the hood at Diffusion Models and saw that an image model's output is directly proportional to the quality of the **Text Embedding** produced from your prompt.

While text LLMs benefit from structured, conversational prompts with Markdown headers, roles, and constraints, **an image model is best guided by clear, descriptive visual language**. Legacy diffusion models (like older Stable Diffusion pipelines) relied on comma-separated keyword tags, whereas **native multimodal Gemini image models perform significantly better with descriptive narrative paragraphs and full sentences**—as recommended in Google's official Gemini image prompting guidelines. Markdown headers (`#`, `##`) are unnecessary for image prompts. Instead, we use the **Six-Component Framework**—**Subject, Action, Environment, Style, Composition, and Lighting**—woven into natural language. Without conditioning, generative models are chaos engines; conditioning is the process of restricting that chaos.

Below, every prompt example displays the **Google / Gemini 5-model progression** followed by a **Non-Google open-weight reference block** (self-hosted on GPU) so you can compare how different vendors and architectures handle identical prompts:
1. **Dec 2025 (Original)** — untouched original from the 2025 guide (Gemini App / Nano Banana / Gemini 3 Pro Image)
2. **Vertex AI — `gemini-3.1-flash-image`**
3. **Vertex AI — `gemini-nano-banana-2.1`**
4. **Vertex AI — `gemini-3-pro-image`**
5. **Vertex AI — `gemini-nano-banana-3`** *(Dec 2026 release)*
6. **Non-Google models for reference** — `Stable Diffusion XL`, `Qwen-Image-2512`, and `NVIDIA Cosmos 3`

> **Note (Prompts Are Tied to Models):** I intentionally reuse the **exact same prompt** across every model below so you can observe how each architecture interprets identical instructions. Keep in mind that models differ substantially across companies and architectures—what works well for one model does not necessarily work for another. Always choose the best model for your specific task, and tailor your prompt format to that model in production.

> **How the Open-Weight Reference Models Are Hosted on GCP:** In addition to Google's managed Gemini Image endpoints, **Google Cloud's Vertex AI Model Garden** lets you discover and deploy open-weight models (such as Stable Diffusion XL and partner checkpoints) onto managed GPU endpoints with a few clicks—or deploy custom serving containers for bleeding-edge Hugging Face checkpoints like `Qwen/Qwen-Image-2512` and `nvidia/Cosmos3-Super-Text2Image-4Step`. For this benchmark, we packaged all three open-weight checkpoints into a single `diffusers` + PyTorch (CUDA 12.8) container built via **Cloud Build**, pushed to **Artifact Registry**, and served on a Google Cloud GPU instance (`g4-standard-96` with NVIDIA RTX PRO 6000 Blackwell GPUs) accessed privately over an **Identity-Aware Proxy (IAP)** tunnel—giving us reproducible, zero-public-IP inference with fixed seeds (`seed=42`) across every prompt.

---

## Positive Construction

The Six-Component Framework provides the self-contained descriptive inputs required to build a high-quality image from scratch using only a text prompt:

| Category | Conditioning Type | Description |
| :--- | :--- | :--- |
| **Subject** | Content Conditioning | The main **WHO** or **WHAT** of the image. |
| **Action / Pose** | Content Conditioning | **WHAT** the subject is doing or how it looks. |
| **Environment / Scene** | Contextual Conditioning | The **WHERE** (location) and **WHEN** (time of day). |
| **Style / Medium** | Aesthetic Conditioning | The overall **LOOK** (e.g., oil painting, 3D render, anime, film photography). |
| **Composition / Shot Type** | Compositional Conditioning | The **HOW** it is captured (e.g., close-up, wide shot, rule of thirds). |
| **Lighting / Tone** | Atmospheric Conditioning | The **MOOD** (e.g., cinematic, dramatic, soft, neon). |

---

### Content Conditioning: Defining the Subject and Action

Start by prompting for the "who" or "what." Place the main subject first—noun plus concrete descriptive adjectives—so its embedding receives the strongest **mental spotlight** during the initial denoising steps.

| Category | Descriptive Adjectives | Impact on Output |
| :--- | :--- | :--- |
| Organic / Natural | petrified, crystalline, chitinous, fibrous, viscous, fossilized | Adds biological complexity and intricate surface patterns. |
| Fabric / Clothing | taut, billowing, embroidered, silken, burlap, velvet, tattered, quilted | Defines draping, light reflection, and tactile quality. |
| Stone / Concrete | granite, basalt, slate, porous, polished, crumbling, monolithic, travertine | Gives weight and specifies geological type and surface age. |
| Wood / Metal | mahogany, oak, driftwood, riveted, forged, patinated, copper-plated | Specifies material richness and construction method. |
| Liquid / Gas | iridescent, mercurial, aerosolized, vaporous, congealed, gelatinous, kinetic | Crucial for defining non-solid states and movement. |
| Glass / Ceramic | stained-glass, mosaic, frosted, shattered, porcelain, glazed, translucent | Defines light interaction, clarity, and fragility. |
| Shape / Form | spiraling, fractal, conical, hyperbolic, tessellated, cubic, geodesic | Defines mathematical complexity and structure. |
| Perspective | diorama, forced-perspective, panorama, anamorphic, isometric | Instructs the model on viewing style and optical illusion. |
| Density / Mass | hollow, dense, interstitial, ethereal, cavernous, weightless, globular | Defines perceived internal substance. |
| Organization | clustered, dispersed, interwoven, singular, segmented, composite | Guides placement of multiple parts of the subject. |
| Emotional Tone | nostalgic, melancholic, jubilant, unsettling, tranquil, foreboding, defiant | Directly influences color palette and subject expression/pose. |
| Energy | vorticity, turbulent, quiescent, kinetic, static, charged, seismic | Adds implied motion or stillness to scene elements. |
| Color / Tone | monochromatic, sepia, ultraviolet, crimson, pearlescent, chromatic aberration | Specifies color schemes beyond basic color names. |
| Time / Era | neolithic, baroque, cyberpunk, victorian, art deco, rococo, brutalist | Defines an entire visual language for subject and setting. |

**Action Prompting** specifies what the subject is doing (e.g., *stalking low through tall grass* or *hovering above a canyon*).

> **Tip:** You can let Gemini help you draft and expand your image prompts.

| Category | Content |
| :--- | :--- |
| **Goal** | Subject & Action Prompting |
| **Initial Prompt** | `Create an image of a tiger.` |
| **Dec 2025 — Gemini App** | ![Tiger initial output from Gemini App](/images/prompt-engineering-for-images/04-tiger-initial-gemini-app.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Tiger initial output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/04-tiger-initial-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Tiger initial output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/04-tiger-initial-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Tiger initial output from gemini-3-pro-image](/images/prompt-engineering-for-images/04-tiger-initial-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Tiger initial output from gemini-nano-banana-3](/images/prompt-engineering-for-images/04-tiger-initial-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Tiger initial output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/04-tiger-initial-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Tiger initial output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/04-tiger-initial-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Tiger initial output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/04-tiger-initial-cosmos3.png) |
| **Modified Prompt** | `A colossal, powerfully muscular Bengal tiger, its taut hide covered in vibrant, lustrous fur, with piercing, malevolent amber eyes. The aggressive, visually hungry subject is slowly stalking, low to the ground, its patinated orange and black stripes barely visible through the dry, fibrous, parched tall grass. The tiger displays massive, pearlescent white teeth.` |
| **Dec 2025 — Gemini App** | ![Tiger modified output from Gemini App](/images/prompt-engineering-for-images/05-tiger-modified-gemini-app.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Tiger modified output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/05-tiger-modified-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Tiger modified output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/05-tiger-modified-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Tiger modified output from gemini-3-pro-image](/images/prompt-engineering-for-images/05-tiger-modified-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Tiger modified output from gemini-nano-banana-3](/images/prompt-engineering-for-images/05-tiger-modified-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Tiger modified output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/05-tiger-modified-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Tiger modified output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/05-tiger-modified-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Tiger modified output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/05-tiger-modified-cosmos3.png) |

The first Dec 2025 photo of the tiger was decent, though it placed the tiger in a forest with a slightly off back paw and no bared teeth. Feeding the modified Subject + Action prompt produced a much stronger match across all five Google models, with `gemini-3.1-flash-image`, `gemini-nano-banana-2.1`, `gemini-3-pro-image`, and **`gemini-nano-banana-3`** delivering sharper fur micro-texture, natural anatomy, and documentary-grade depth in the dry tall grass.

> **Tip on Prefixes:** Whether to prefix a prompt with *"Create a photo of..."* depends on the interface. In a conversational multimodal app (like the Gemini App), omitting an explicit intent prefix can cause the model to answer with text. If you want a specific medium—such as a hand-made drawing—align the prefix with the medium (*"Generate a charcoal sketch of..."*) so both intent and medium reinforce each other.

---

### Contextual Conditioning: Setting the Environment

**Scene Prompting** establishes environmental context—location, era, sensory cues, and foreground-to-background depth (e.g., *chipped red vinyl stools in the foreground; neon signage on the back wall*).

| Category | Content |
| :--- | :--- |
| **Goal** | Scene Prompting |
| **Initial Prompt** | `An arcade cabinet in an arcade hall.` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Arcade initial output from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/06-arcade-initial-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Arcade initial output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/06-arcade-initial-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Arcade initial output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/06-arcade-initial-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Arcade initial output from gemini-3-pro-image](/images/prompt-engineering-for-images/06-arcade-initial-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Arcade initial output from gemini-nano-banana-3](/images/prompt-engineering-for-images/06-arcade-initial-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Arcade initial output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/06-arcade-initial-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Arcade initial output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/06-arcade-initial-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Arcade initial output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/06-arcade-initial-cosmos3.png) |
| **Modified Prompt** | `A photo of a space invaders arcade cabinet in a 1980s arcade hall at its peak hour full of 80s boys and a few girls, wearing typical 80's clothes. The air is thick with the scent of stale popcorn and cheap carpet. The floor is wet from spilled Pepsi, neon Pepsi decoration on the wall. In the foreground, chipped red vinyl stools are pulled up to machines like Pac-Man, Burger Time and Donkey Kong. Dust motes float in the hazy light filtering from the doorway, illuminated by the flashing, chaotic chaos of the cabinet displays. The entire scene is alive with the metallic CHING of quarters dropping for countless games.` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Arcade modified output from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/07-arcade-modified-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Arcade modified output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/07-arcade-modified-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Arcade modified output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/07-arcade-modified-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Arcade modified output from gemini-3-pro-image](/images/prompt-engineering-for-images/07-arcade-modified-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Arcade modified output from gemini-nano-banana-3](/images/prompt-engineering-for-images/07-arcade-modified-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Arcade modified output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/07-arcade-modified-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Arcade modified output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/07-arcade-modified-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Arcade modified output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/07-arcade-modified-cosmos3.png) |

The initial prompt yielded a generic, contemporary arcade with a non-existent game. The modified prompt injected period-accurate 1980s clothing, spilled soda on patterned carpet, chipped red stools, and authentic marquees (*Space Invaders*, *Pac-Man*, *Donkey Kong*). Notice how cabinet typography, neon lighting, and environmental detail sharpen across the newer Vertex AI runs—though crowd members still share similar outfits and hairstyles, which we address with negative prompting below.

---

### Aesthetic Conditioning: Creating a Style

**Aesthetic Prompting** specifies the medium, artistic school, and visual texture—putting you in the art director's chair.

| Category | Description |
| :--- | :--- |
| **Medium** | Physical or digital medium (e.g., *oil painting on canvas*, *synthetic polymer paint*, *3D render*, *watercolor sketch*). |
| **Style** | Artist, movement, or genre (e.g., *Pop Art*, *Renaissance fresco*, *Cyberpunk*, *Japanese Ukiyo-e print*). |
| **Key Descriptors** | Surface and rendering cues (e.g., *flat hard-edge precision*, *photorealistic*, *cinematic lighting*). |

| Category | Content |
| :--- | :--- |
| **Goal** | Art Direction Prompting |
| **Initial Prompt** | `Create a painting of an arcade cabinet.` |
| **Dec 2025 — Gemini App (Nov 2025)** | ![Arcade painting initial output from Gemini App](/images/prompt-engineering-for-images/08-arcade-painting-initial-gemini-app.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Arcade painting initial output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/08-arcade-painting-initial-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Arcade painting initial output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/08-arcade-painting-initial-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Arcade painting initial output from gemini-3-pro-image](/images/prompt-engineering-for-images/08-arcade-painting-initial-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Arcade painting initial output from gemini-nano-banana-3](/images/prompt-engineering-for-images/08-arcade-painting-initial-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Arcade painting initial output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/08-arcade-painting-initial-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Arcade painting initial output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/08-arcade-painting-initial-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Arcade painting initial output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/08-arcade-painting-initial-cosmos3.png) |
| **Modified Prompt** | `Create a painting of an arcade cabinet. In the aesthetic style of Warhol’s Campbell's Soup Cans, a definitive example of Pop Art, executed using synthetic polymer paint on 9 individual canvases. The style aggressively mimics the flat, impersonal look of mid-century commercial advertising and graphic design, rejecting the emotional brushwork of traditional fine art in favor of a hard-edge, mechanical precision. Visually, the work is characterized by its clinical repetition, lack of depth, and a high-contrast palette of bold red, white, and metallic gold, achieving a graphic, industrial quality that intentionally blurs the line between a museum masterpiece and a mass-produced supermarket commodity.` |
| **Dec 2025 — Gemini App (Nov 2025)** | ![Arcade painting Warhol output from Gemini App](/images/prompt-engineering-for-images/09-arcade-painting-warhol-gemini-app.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Arcade painting Warhol output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/09-arcade-painting-warhol-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Arcade painting Warhol output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/09-arcade-painting-warhol-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Arcade painting Warhol output from gemini-3-pro-image](/images/prompt-engineering-for-images/09-arcade-painting-warhol-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Arcade painting Warhol output from gemini-nano-banana-3](/images/prompt-engineering-for-images/09-arcade-painting-warhol-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Arcade painting Warhol output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/09-arcade-painting-warhol-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Arcade painting Warhol output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/09-arcade-painting-warhol-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Arcade painting Warhol output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/09-arcade-painting-warhol-cosmos3.png) |

The initial prompt defaulted to traditional oil brushwork. The modified prompt forced a 3×3 grid of flat, red-white-and-gold Pop Art canvases, with newer models producing cleaner gallery presentation and legible classic arcade typography.

---

### Compositional & Atmospheric Conditioning: Camera, Framing, and Lighting

**Compositional Conditioning** uses photography and cinematography vocabulary to control framing, lens focal length, and depth of field:

| Category | Example Modifiers | Impact on Output |
| :--- | :--- | :--- |
| **Framing / Shot Type** | Close-up, Wide-angle shot, Full body shot, Dutch angle, Aerial view, Medium shot | Controls subject proximity and field of view. |
| **Lens / Perspective** | 50mm perspective, 85mm portrait lens, 24mm wide-angle, Telephoto, Anamorphic | Dictates distortion, background compression, or expansive scale. |
| **Depth of Field** | Shallow depth of field (bokeh), Deep focus, Sharp focus across scene | Separates subject from background and directs viewer attention. |
| **Compositional Rules** | Rule-of-thirds, Leading lines, Golden ratio, Symmetrical composition | Enforces structured visual balance. |
| **Technical / Quality** | High dynamic range (HDR), Subtle film grain, Cinematic aspect ratio | Enhances photographic realism. |

**Atmospheric Conditioning** pairs with composition by controlling light quality, light angle, color palette, and air particles:

| Category | Example Modifiers | Impact on Output |
| :--- | :--- | :--- |
| **Light Quality** | Cinematic lighting, Soft ambient, Hard lighting, Low-key, Volumetric light | Controls contrast and shadow falloff. |
| **Light Source / Angle** | Rim lighting, Backlighting, Underlighting, Overhead, Sidelighting | Sculpts 3D form and surface texture. |
| **Color / Time of Day** | Golden hour, Blue hour (twilight), Neon glow, Deep crimson, Teal | Sets color temperature and dominant palette. |
| **Atmospheric Effects** | Dust motes, Heavy fog, Mist, Atmospheric haze, God rays | Adds visible depth and air quality. |
| **Emotional Tone** | Moody, Ominous, Tranquil, Defiant, Melancholic, Isolated | Aligns lighting and color with emotional intent. |

Let's combine all six components in a single art-direction comparison:

| Category | Content |
| :--- | :--- |
| **Goal** | Act Like an Art Director (Composition + Atmosphere) |
| **Initial Prompt** | `A lone, grizzled bounty hunter, wearing heavily patinated, riveted Mandalorian armor. He is standing defiantly on the edge of a sheer cliff face. Set against a backdrop of a misty, colossal brutalist mega-city at late twilight. Neon billboards glow faintly in the background` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Bounty hunter initial output from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/10-bounty-hunter-initial-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image` \*** | ![Bounty hunter initial output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/10-bounty-hunter-initial-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1` \*** | ![Bounty hunter initial output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/10-bounty-hunter-initial-nb21.png) |
| **Vertex AI — `gemini-3-pro-image` \*** | ![Bounty hunter initial output from gemini-3-pro-image](/images/prompt-engineering-for-images/10-bounty-hunter-initial-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3` \*** | ![Bounty hunter initial output from gemini-nano-banana-3](/images/prompt-engineering-for-images/10-bounty-hunter-initial-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Bounty hunter initial output from sdxl](/images/prompt-engineering-for-images/10-bounty-hunter-initial-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Bounty hunter initial output from qwen](/images/prompt-engineering-for-images/10-bounty-hunter-initial-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Bounty hunter initial output from cosmos3](/images/prompt-engineering-for-images/10-bounty-hunter-initial-cosmos3.png) |
| **Modified Prompt** | `ULTRA-PHOTOREALISTIC CINEMATIC STILL, shot on IMAX film stock, HIGH-DEFINITION RENDER, 8K, GHOST IN THE SHELL aesthetic. A lone, grizzled bounty hunter, wearing heavily patinated, riveted Mandalorian armor. He is standing defiantly on the edge of a sheer cliff face. Set against a backdrop of a misty, colossal brutalist mega-city at late twilight. Neon billboards glow faintly in the background. Full body shot, wide-angle perspective (24mm lens), Rule-of-Thirds composition, with a shallow depth of field (bokeh) that blurs the cityscape. Dramatic, high-contrast rim lighting from a single, unseen moon. Volumetric light rays cut through the heavy atmospheric vapor. Moody, ominous atmosphere with a palette of deep crimson, teal, and chrome.` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Bounty hunter modified output from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/11-bounty-hunter-modified-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image` \*** | ![Bounty hunter modified output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/11-bounty-hunter-modified-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1` \*** | ![Bounty hunter modified output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/11-bounty-hunter-modified-nb21.png) |
| **Vertex AI — `gemini-3-pro-image` \*** | ![Bounty hunter modified output from gemini-3-pro-image](/images/prompt-engineering-for-images/11-bounty-hunter-modified-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3` \*** | ![Bounty hunter modified output from gemini-nano-banana-3](/images/prompt-engineering-for-images/11-bounty-hunter-modified-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Bounty hunter modified output from sdxl](/images/prompt-engineering-for-images/11-bounty-hunter-modified-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Bounty hunter modified output from qwen](/images/prompt-engineering-for-images/11-bounty-hunter-modified-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Bounty hunter modified output from cosmos3](/images/prompt-engineering-for-images/11-bounty-hunter-modified-cosmos3.png) |

> **Note:** On current Vertex AI endpoints, the trademarked phrase `"Mandalorian armor"` can trigger `IMAGE_PROHIBITED_CONTENT`. Where blocked, `"sci-fi battle armor and a T-visor helmet"` (and `"cyberpunk neo-noir aesthetic"`) was substituted while keeping all compositional and atmospheric modifiers identical.

---

## Subtraction & Modification

Positive construction builds a scene from scratch. **Subtraction & Modification** techniques tell the model what to exclude, emphasize, or change after an initial generation.

Why do simple follow-up edits like *"Change the eye color to blue"* often fail? Because a generated image is anchored to its entire prior denoising trajectory. Submitting a weak follow-up instruction attempts to re-noise and denoise the image, but the strong visual context of the existing brown eyes frequently pulls the model right back toward the original pixels.

| Category | Technical Function | Description |
| :--- | :--- | :--- |
| **Negative Prompting** | Exclusion Conditioning | Defines unwanted traits (e.g., cloned faces, watermarks, extra limbs) to push denoising away from them. |
| **In-Prompt Subject Removal** | Exclusion Conditioning | Excludes a specific item directly inside the main prompt (e.g., *without sunglasses, hat, or tie*). |
| **Prompt Weighting / Emphasis** | Attention Conditioning | Uses syntax such as `((()))` or `(term::1.5)` to boost or dampen model attention on specific concepts. |
| **Iterative Refinement** | Multi-Turn Conditioning | Re-submitting refined prompts across turns while re-anchoring what must remain unchanged *(covered in [Part 3](/prompt-engineering/image-generation/prompt-engineering-for-images-part-3/))*. |

---

### Exclusion Conditioning: Writing Negative Prompts

Returning to our 1980s arcade hall where teens looked overly cloned, we add an explicit negative prompt block:

> **Note (Gemini vs. Imagen):** Unlike Imagen's dedicated `negativePrompt` API parameter, Gemini native image models (`generateContent`) do not have a separate negative-prompt field. Google's official Gemini guidance recommends **positive phrasing** (describing what you *want* to see, such as *"diverse teens in varied 1980s outfits"* rather than *"do not clone"*). Inline `Negative Prompt:` clauses still work semantically because Gemini's LLM understands negation, as shown below.

| Category | Content |
| :--- | :--- |
| **Goal** | Negative Prompting |
| **Initial Prompt** | *(Same modified 1980s arcade hall prompt as above)* |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Arcade before negative prompt from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/07-arcade-modified-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Arcade before negative prompt from gemini-3.1-flash-image](/images/prompt-engineering-for-images/07-arcade-modified-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Arcade before negative prompt from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/07-arcade-modified-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Arcade before negative prompt from gemini-3-pro-image](/images/prompt-engineering-for-images/07-arcade-modified-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Arcade before negative prompt from gemini-nano-banana-3](/images/prompt-engineering-for-images/07-arcade-modified-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Arcade before negative prompt generated by Stable Diffusion XL](/images/prompt-engineering-for-images/07-arcade-modified-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Arcade before negative prompt generated by Qwen-Image-2512](/images/prompt-engineering-for-images/07-arcade-modified-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Arcade before negative prompt generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/07-arcade-modified-cosmos3.png) |
| **Modified Prompt** | `An arcade cabinet buzzing in a 1980s arcade hall at its peak hour full of 80s boys and a few girls, wearing typical 80's clothes. The air is thick with the scent of stale popcorn and cheap carpet. The floor is wet from spilled Pepsi, neon Pepsi decoration on the wall. In the foreground, chipped red vinyl stools are pulled up to machines like Pac-Man and Donkey Kong. Dust motes float in the hazy light filtering from the doorway, illuminated by the flashing, chaotic chaos of the cabinet displays. The entire scene is alive with the metallic CHING of quarters dropping for countless games. Negative Prompt: Do not clone the boys and girls, every person is authentic. Teens wear different types of 80's jeans and pants, skirts in different colors, and have different hair styles, ages and skin colors.` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Arcade after negative prompt from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/12-arcade-negative-prompt-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Arcade after negative prompt from gemini-3.1-flash-image](/images/prompt-engineering-for-images/12-arcade-negative-prompt-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Arcade after negative prompt from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/12-arcade-negative-prompt-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Arcade after negative prompt from gemini-3-pro-image](/images/prompt-engineering-for-images/12-arcade-negative-prompt-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Arcade after negative prompt from gemini-nano-banana-3](/images/prompt-engineering-for-images/12-arcade-negative-prompt-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Arcade after negative prompt generated by Stable Diffusion XL](/images/prompt-engineering-for-images/12-arcade-negative-prompt-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Arcade after negative prompt generated by Qwen-Image-2512](/images/prompt-engineering-for-images/12-arcade-negative-prompt-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Arcade after negative prompt generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/12-arcade-negative-prompt-cosmos3.png) |

The negative prompt breaks up outfit and face repetition across all five Google models, introducing stronger variety in jackets, tees, denim, and hairstyles.

---

### Exclusion Conditioning: Removing Targeted Objects

When a well-known character carries a strong training-data prior—like Fred Flintstone's iconic orange panther tunic and blue tie—the model often injects those items even when you ask for swimming trunks.

Below are two separate experiments from the original 2025 guide to compare **both the model and the exclusion phrasing**:
- **Test 1** starts from the Dec 2025 consumer **Gemini App (Nano Banana)** baseline and uses a **strict exclusion** phrasing (*"wearing **only** his swimming trunks, **no** sunglasses, shirt, hat or tie"*).
- **Test 2** starts from the Dec 2025 **Vertex AI (Gemini 3 Pro Image)** baseline and uses a **lighter in-prompt exclusion** phrasing (*"in his swimming trunks **but without** sunglasses, hat or tie"*).

#### Test 1: Strict Exclusion ("wearing only..., no...") — Dec 2025 Gemini App Baseline

| Category | Content |
| :--- | :--- |
| **Goal** | Removing Targeted Objects (Test 1) |
| **Initial Prompt** | `A cartoon image of Fred Flintstone in his swimming trunks floating in a purple dino floatie in the sea, while sipping a mocktail.` |
| **Dec 2025 — Nano Banana (Gemini App)** | ![Fred Flintstone initial output from Nano Banana](/images/prompt-engineering-for-images/13-fred-flintstone-initial-nano-banana.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Fred Flintstone initial output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/13-fred-flintstone-initial-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Fred Flintstone initial output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/13-fred-flintstone-initial-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Fred Flintstone initial output from gemini-3-pro-image](/images/prompt-engineering-for-images/13-fred-flintstone-initial-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Fred Flintstone initial output from gemini-nano-banana-3](/images/prompt-engineering-for-images/13-fred-flintstone-initial-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Fred Flintstone initial output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/13-fred-flintstone-initial-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Fred Flintstone initial output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/13-fred-flintstone-initial-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Fred Flintstone initial output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/13-fred-flintstone-initial-cosmos3.png) |
| **Modified Prompt** | `A cartoon image of Fred Flintstone wearing only his swimming trunks, no sunglasses, shirt, hat or tie, floating in a purple dino floatie in the sea, while sipping a mocktail.` |
| **Dec 2025 — Nano Banana (Gemini App)** | ![Fred Flintstone modified output from Nano Banana](/images/prompt-engineering-for-images/14-fred-flintstone-modified-nano-banana.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Fred Flintstone modified output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/14-fred-flintstone-modified1-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Fred Flintstone modified output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/14-fred-flintstone-modified1-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Fred Flintstone modified output from gemini-3-pro-image](/images/prompt-engineering-for-images/14-fred-flintstone-modified1-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Fred Flintstone modified output from gemini-nano-banana-3](/images/prompt-engineering-for-images/14-fred-flintstone-modified1-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Fred Flintstone modified output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/14-fred-flintstone-modified1-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Fred Flintstone modified output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/14-fred-flintstone-modified1-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Fred Flintstone modified output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/14-fred-flintstone-modified1-cosmos3.png) |

#### Test 2: Lighter In-Prompt Exclusion ("but without...") — Dec 2025 Vertex AI Baseline

| Category | Content |
| :--- | :--- |
| **Goal** | Removing Targeted Objects (Test 2) |
| **Initial Prompt** | `A cartoon image of Fred Flintstone in his swimming trunks floating in a purple dino floatie in the sea, while sipping a mocktail.` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Fred Flintstone initial output from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/15-fred-flintstone-initial-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Fred Flintstone initial output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/13-fred-flintstone-initial-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Fred Flintstone initial output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/13-fred-flintstone-initial-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Fred Flintstone initial output from gemini-3-pro-image](/images/prompt-engineering-for-images/13-fred-flintstone-initial-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Fred Flintstone initial output from gemini-nano-banana-3](/images/prompt-engineering-for-images/13-fred-flintstone-initial-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Fred Flintstone initial output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/13-fred-flintstone-initial-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Fred Flintstone initial output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/13-fred-flintstone-initial-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Fred Flintstone initial output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/13-fred-flintstone-initial-cosmos3.png) |
| **Modified Prompt** | `A cartoon image of Fred Flintstone in his swimming trunks but without sunglasses, hat or tie, floating in a purple dino floatie in the sea, while sipping a mocktail.` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Fred Flintstone modified output from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/16-fred-flintstone-modified-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Fred Flintstone modified 2 output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/16-fred-flintstone-modified2-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Fred Flintstone modified 2 output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/16-fred-flintstone-modified2-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Fred Flintstone modified 2 output from gemini-3-pro-image](/images/prompt-engineering-for-images/16-fred-flintstone-modified2-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Fred Flintstone modified 2 output from gemini-nano-banana-3](/images/prompt-engineering-for-images/16-fred-flintstone-modified2-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Fred Flintstone modified 2 output generated by Stable Diffusion XL](/images/prompt-engineering-for-images/16-fred-flintstone-modified2-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Fred Flintstone modified 2 output generated by Qwen-Image-2512](/images/prompt-engineering-for-images/16-fred-flintstone-modified2-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Fred Flintstone modified 2 output generated by NVIDIA Cosmos 3](/images/prompt-engineering-for-images/16-fred-flintstone-modified2-cosmos3.png) |

**Model progression highlight:** On the Dec 2025 Nano Banana baseline, Fred defaulted to his full panther shirt, a modern cocktail glass, and a shaved face. On Dec 2025 Gemini 3 Pro Image, he kept getting sunglasses or a hat until explicitly excluded. On both **`gemini-nano-banana-2.1`** and **`gemini-nano-banana-3`**, the *very first unweighted prompt* already nailed panther-print swimming trunks (no shirt, tie, hat, or sunglasses), Fred's signature stubble, and a prehistoric coconut mocktail with a pineapple slice and umbrella—with **`gemini-nano-banana-3`** delivering crisp classic Hanna-Barbera ink-and-cel line art across all three prompts.

---

### Attention Conditioning: Setting Prompt Weights

**Prompt Weighting** originates from legacy diffusion tools (Midjourney's `::1.5` and Stable Diffusion WebUI's `((()))`) to control how much attention a model places on specific words or phrases:

| Category | Function |
| :--- | :--- |
| `(red::1.2)` | Legacy Midjourney-style multiplier syntax (`> 1.0` emphasizes; `< 1.0` dampens). |
| `(((dark brown hair)))` | Legacy Stable Diffusion-style stacked parentheses for strong emphasis. |

> **Note (How Gemini Actually Handles Weights):** Gemini native image models do **not** officially parse `(word::1.5)` or `((()))` as mathematical embedding multipliers. When this syntax still produces a visible shift in Gemini (as in the Donatello and Millennium Falcon tests below), it is because Gemini's LLM backbone recognizes the syntax from training data as a strong semantic emphasis cue. Per Google's official Gemini guidelines, the most reliable way to weight a concept is **natural language hierarchy**—placing the priority concept earlier and giving it more descriptive detail (e.g., *"The primary focal point is..."*).

#### Use Case 1: Overriding a Conflicting Style Anchor

Here, *"toy figurine"* conflicts with *"high-contrast cinematic lighting"*, pulling older models toward the live-action 1990s movie aesthetic:

| Category | Content |
| :--- | :--- |
| **Goal** | Prompt Weighting to Address a Model Failure (Multi-Turn) |
| **Turn 1 — Initial Prompt** | `Generate a photo of a Ninja Turtle toy figurine (Donatello) pointing out the right arm towards the viewer, holding a large wooden weapon stick. High-contrast cinematic lighting, deep focus.` |
| **Dec 2025 — Nano Banana (Gemini App)** | ![Donatello initial output from Nano Banana](/images/prompt-engineering-for-images/17-donatello-initial-nano-banana.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Donatello initial output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/17-donatello-initial-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Donatello initial output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/17-donatello-initial-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Donatello initial output from gemini-3-pro-image](/images/prompt-engineering-for-images/17-donatello-initial-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Donatello initial output from gemini-nano-banana-3](/images/prompt-engineering-for-images/17-donatello-initial-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Donatello initial output from sdxl](/images/prompt-engineering-for-images/17-donatello-initial-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Donatello initial output from qwen](/images/prompt-engineering-for-images/17-donatello-initial-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Donatello initial output from cosmos3](/images/prompt-engineering-for-images/17-donatello-initial-cosmos3.png) |
| **Turn 2 — Follow-up** | `Change Donnie to a toy figurine` |
| **Dec 2025 — Nano Banana (Gemini App)** | ![Donatello follow-up output from Nano Banana](/images/prompt-engineering-for-images/18-donatello-followup-nano-banana.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Donatello follow-up output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/18-donatello-followup-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Donatello follow-up output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/18-donatello-followup-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Donatello follow-up output from gemini-3-pro-image](/images/prompt-engineering-for-images/18-donatello-followup-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Donatello follow-up output from gemini-nano-banana-3](/images/prompt-engineering-for-images/18-donatello-followup-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `SDXL` / `Qwen-Image-2512` / `Cosmos 3`** | *Not supported natively — stateless text-to-image models have no multi-turn conversation history (`thoughtSignature`) to edit Turn 1 in place; see Turn 3 below run as a single-turn weighted prompt.* |
| **Turn 3 — Weighted Prompt** | `Change Donnie to a (toy figurine::1.5)` |
| **Dec 2025 — Nano Banana (Gemini App)** | ![Donatello weighted output from Nano Banana](/images/prompt-engineering-for-images/19-donatello-weighted-nano-banana.png) |
| **Vertex AI — `gemini-3.1-flash-image`** | ![Donatello weighted output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/19-donatello-weighted-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Donatello weighted output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/19-donatello-weighted-nb21.png) |
| **Vertex AI — `gemini-3-pro-image`** | ![Donatello weighted output from gemini-3-pro-image](/images/prompt-engineering-for-images/19-donatello-weighted-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Donatello weighted output from gemini-nano-banana-3](/images/prompt-engineering-for-images/19-donatello-weighted-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** *(single-turn weighted)* | ![Donatello weighted output from sdxl](/images/prompt-engineering-for-images/19-donatello-weighted-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** *(single-turn weighted)* | ![Donatello weighted output from qwen](/images/prompt-engineering-for-images/19-donatello-weighted-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** *(single-turn weighted)* | ![Donatello weighted output from cosmos3](/images/prompt-engineering-for-images/19-donatello-weighted-cosmos3.png) |

On **`gemini-nano-banana-2.1`** and **`gemini-nano-banana-3`**, Turn 1 already renders visible articulated action-figure joints on a miniature rooftop diorama rather than a live-action movie costume. On **`gemini-nano-banana-3`**, Turn 2 shifts the sculpt toward glossier molded plastic with cartoon pupils, and Turn 3's `(toy figurine::1.5)` pushes the sheen and articulated ankle/toe joints even further while preserving the exact rooftop set—proving prompt weights still act as a responsive emphasis dial on the latest generation.

#### Use Case 2: Precision Control Over Material Conflicts

What happens when you ask for a rigid metallic icon (the Millennium Falcon) to be rendered entirely out of a non-solid material (dissipating smoke)?

| Category | Content |
| :--- | :--- |
| **Goal** | Prompt Weighting for Precision Control |
| **Initial Prompt** | `Photograph of a transparent Millennium Falcon hologram flying through space. The hologram is fully made of soft, dissipating, white smoke.` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Millennium Falcon initial output from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/20-millennium-falcon-initial-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image` \*** | ![Sci-fi freighter initial output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/20-millennium-falcon-initial-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Millennium Falcon initial output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/20-millennium-falcon-initial-nb21.png) |
| **Vertex AI — `gemini-3-pro-image` \*** | ![Sci-fi freighter initial output from gemini-3-pro-image](/images/prompt-engineering-for-images/20-millennium-falcon-initial-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Millennium Falcon initial output from gemini-nano-banana-3](/images/prompt-engineering-for-images/20-millennium-falcon-initial-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Sci-fi freighter initial output from sdxl](/images/prompt-engineering-for-images/20-millennium-falcon-initial-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Sci-fi freighter initial output from qwen](/images/prompt-engineering-for-images/20-millennium-falcon-initial-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Sci-fi freighter initial output from cosmos3](/images/prompt-engineering-for-images/20-millennium-falcon-initial-cosmos3.png) |
| **Modified Prompt** | `Photograph of a transparent Millennium Falcon hologram flying through space. The hologram is fully made of (soft, dissipating, white smoke::1.9).` |
| **Dec 2025 — Gemini 3 Pro Image (Original)** | ![Millennium Falcon weighted output from Dec 2025 Gemini 3 Pro Image](/images/prompt-engineering-for-images/21-millennium-falcon-weighted-gemini-3-pro.png) |
| **Vertex AI — `gemini-3.1-flash-image` \*** | ![Sci-fi freighter weighted output from gemini-3.1-flash-image](/images/prompt-engineering-for-images/21-millennium-falcon-weighted-g31.png) |
| **Vertex AI — `gemini-nano-banana-2.1`** | ![Millennium Falcon weighted output from gemini-nano-banana-2.1](/images/prompt-engineering-for-images/21-millennium-falcon-weighted-nb21.png) |
| **Vertex AI — `gemini-3-pro-image` \*** | ![Sci-fi freighter weighted output from gemini-3-pro-image](/images/prompt-engineering-for-images/21-millennium-falcon-weighted-g3pro.png) |
| **Vertex AI — `gemini-nano-banana-3`** | ![Millennium Falcon weighted output from gemini-nano-banana-3](/images/prompt-engineering-for-images/21-millennium-falcon-weighted-nb3.png) |
| <span class="non-google-divider">Non-Google models for reference</span> | |
| **Open-Weight (Self-Hosted) — `Stable Diffusion XL`** | ![Sci-fi freighter weighted output from sdxl](/images/prompt-engineering-for-images/21-millennium-falcon-weighted-sdxl.png) |
| **Open-Weight (Self-Hosted) — `Qwen-Image-2512`** | ![Sci-fi freighter weighted output from qwen](/images/prompt-engineering-for-images/21-millennium-falcon-weighted-qwen.png) |
| **Open-Weight (Self-Hosted) — `NVIDIA Cosmos 3`** | ![Sci-fi freighter weighted output from cosmos3](/images/prompt-engineering-for-images/21-millennium-falcon-weighted-cosmos3.png) |

> **Note:** Where `"Millennium Falcon"` triggered `IMAGE_PROHIBITED_CONTENT` on Vertex AI, a generic futuristic deep-space freighter description was substituted while keeping all smoke and weight modifiers identical.

On Dec 2025 Gemini 3 Pro Image, the initial prompt produced a solid metallic hull surrounded by smoke, and `(soft, dissipating, white smoke::1.9)` was required to dissolve the hull into vapor. On **`gemini-nano-banana-2.1`** and **`gemini-nano-banana-3`**, even the unweighted prompt already renders a translucent smoke-sculpted Falcon, and the `::1.9` weight pushes the trailing dissipation further into soft wispy filaments.

In [Part 3](/prompt-engineering/image-generation/prompt-engineering-for-images-part-3/), we tackle the hardest challenge in image prompting—**multi-turn spatial reasoning, counting, and direction**—and close with Image-to-Image sketch re-anchoring, Do's and Don'ts, and a full production prompt template.
