---
title: "Prompt Engineering for Images (Part 1): Diffusion Models, Nano Banana, and Vertex AI Controls"
description: "How Diffusion Models turn text embeddings into pixels, what Nano Banana and Vertex AI controls actually do, and why image prompting is fundamentally different from text prompting."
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
featured: featured-prompt-images-part-1
date: 2026-12-14 10:00:00
---

How Diffusion Models and native multimodal Transformers turn text embeddings into pixels, what Nano Banana and Vertex AI controls actually do, and why newer models with interleaved visual thinking made such a dramatic leap.

> **Series Navigation:**
> - **Part 1: Foundations, Diffusion Models, and Vertex AI Controls** *(this post)*
> - [Part 2: Positive Construction, Negative Prompts, and Prompt Weights](/prompt-engineering/image-generation/prompt-engineering-for-images-part-2/)
> - [Part 3: Multi-Turn Refinement, Image-to-Image Re-Anchoring, and Best Practices](/prompt-engineering/image-generation/prompt-engineering-for-images-part-3/)
> - [Part 4: What's Next — Multi-Reference Conditioning, Agentic Visual QA, SynthID, and Real2Sim World Models](/prompt-engineering/image-generation/prompt-engineering-for-images-part-4/)
> - [Part 5: Testing Inclusivity, Defaults, and Blind Spots Across 9 Image Models](/prompt-engineering/image-generation/prompt-engineering-for-images-inclusivity/)

---

## Preface

This five-part series is a direct continuation of the conversation started by the *Prompt Engineering Guide*. That guide, which offered accessible expert insights and best practices for using Gemini in Vertex AI, achieved viral status shortly after its revised release:

- **Viral Downloads and Reach:** Over 400k unique downloads on Kaggle, with the second release accumulating 360k unique views and over 550k total views in the first two weeks alone.
- **Industry Influence:** Its comprehensive nature and timely release spurred an immediate response from major industry competitors, with both OpenAI and Anthropic releasing similar guides within two weeks.
- **Key Advocate Recognition:** The paper was championed by top voices in the AI community, shared by Jeff Dean, and referenced in over 500 unique LinkedIn posts.
- **Educational Foundation:** It served as foundational reading for the *5 Days of Generative AI* Kaggle course, which reached 280,538 registrations in its second run.

The guide's practical patterns, derived from Google Cloud OCTO (Office of the CTO) projects I worked on, led to direct integration discussions within Google product teams. The most frequent feedback was praise for its accessible, relatable reading style—explaining how Generative AI actually works using clear language and practical examples.

Core prompt engineering concepts that emerged from that work included giving the AI structure instead of just a wish, providing clear instructions over vague constraints, and using precise generation parameters like Temperature and Top-P.

In **Prompt Engineering for Images**, we apply those exact principles to the visual domain of text-to-image generation. Across these posts, we analyze the underlying Diffusion Model architecture, walk through the controls available in Vertex AI, and demonstrate concrete prompting techniques—comparing untouched Dec 2025 originals side by side with newer Vertex AI Gemini image models (`gemini-3.1-flash-image`, `gemini-nano-banana-2.1`, `gemini-3-pro-image`, and the newly released **`gemini-nano-banana-3`**) as well as self-hosted non-Google open-weight models (`Stable Diffusion XL`, `Qwen-Image-2512`, and `NVIDIA Cosmos 3`) on the exact same prompts.

---

<!--more-->

## Introduction

Image generation turns plain language into pixels—and it is moving fast. This series analyzes text-to-image prompting techniques, focusing on Google's image models: the Gemini Image models available in Vertex AI Model Garden and the consumer-facing Gemini App image models widely known as **Nano Banana**. All of these models are built from the ground up as natively multimodal—meaning they simultaneously process and understand text and visual data—which is crucial for translating written instructions into precise visual output.

The style and realism of the final image vary significantly depending on the specific model implementation. Google's dedicated diffusion architecture is **Imagen** (a latent diffusion model developed by Google DeepMind and Research). By contrast, **Gemini Image** (including **Nano Banana** in the Gemini App and **`gemini-3-pro-image`**, **`gemini-3.1-flash-image`**, **`gemini-nano-banana-2.1`**, and **`gemini-nano-banana-3`** in Vertex AI) generates images natively inside a **unified multimodal Transformer** via `generateContent`—not by handing off prompts to a separate U-Net. Crucially, the Gemini Image models in Vertex AI and newer generations can behave quite differently even on identical prompts.

For example, **Gemini 2.5 Flash Image** yields a more stylized, illustration-leaning aesthetic, whereas **Gemini 3 Pro Image**, **`gemini-nano-banana-2.1`**, and **`gemini-nano-banana-3`** produce far higher realism and tighter prompt adherence. Understanding *why* this divergence occurs—even with identical prompts—is central to mastering text-to-image prompting.

> **Important Note — Models Differ Across Vendors, and Prompts Are Tied to Models:** Image generation models vary widely across companies and architectures—from latent diffusion U-Nets (such as Stable Diffusion XL and Google's earlier Imagen architecture) and flow-matching Diffusion Transformers / Mixture-of-Transformers (such as FLUX.1, Qwen-Image-2512, and NVIDIA Cosmos 3) to native multimodal Transformers with interleaved visual thinking (Gemini Image). Always pick the model that best fits your specific task (photorealism, legible typography, multi-turn editing, 2D-to-3D spatial reasoning, or self-hosted deployment). Throughout Parts 2, 3, and 5, I intentionally run the **exact same prompt** across Google and non-Google models so you can directly see how each model responds—but keep in mind that **prompts are tightly coupled to the model you target**. What works well for one model does not necessarily work for another, and in production you should tailor your prompt style (narrative prose vs. tag lists, positive phrasing vs. negative prompts, or native multimodal edits vs. ControlNet adapters) to the specific model you choose.

Before diving into prompting techniques, let's look under the hood at the technology that turns text into pixels: the Diffusion Model.

---

## Diffusion Models and How They Work

At its heart, modern image generation relies on a **Diffusion Model**. Think of a Diffusion Model as a sculptor working with a block of unformed clay. It starts with a canvas of random noise (the raw clay) and iteratively removes that noise (sculpts the clay) guided by your prompt until a coherent image emerges.

Denoising transforms every pixel on the canvas rather than discarding them. Every pixel remains present throughout the process, much like individual colored dots on an old television screen. The model learns to find the correct color and intensity for every dot, systematically moving them from static chaos to a recognizable picture, guided at every step by the embedding of your text prompt.

Technically, a Diffusion Model is a deep generative model trained to progressively denoise data. It learns to reverse a process of diffusion—undoing the gradual addition of noise until only the pure visual concept remains. The entire lifecycle breaks down into forward diffusion, reverse diffusion (training), and inference.

### 1. Setting Training Goals: Forward Diffusion (Adding Noise)

You start with a training dataset of clean images. Forward Diffusion systematically destroys each training image by adding Gaussian noise (statistical noise following a normal distribution, or "bell curve") over many small steps.

This phase does not involve machine learning. A clean, high-quality image (*x*<sub>0</sub>) is selected, and a tiny amount of Gaussian noise is added to create a slightly noisier version (*x*<sub>1</sub>). This step is repeated until only pure, random noise remains (*x*<sub>*T*</sub>). Conceptually, this forward process is a Markov chain where each step depends only on the previous one.

<figure><img src="/images/prompt-engineering-for-images/01-forward-diffusion.png" alt="Phase 1: Forward Diffusion — progressively adding Gaussian noise to a clean image from x0 to xT" style="max-width: 100%; height: auto; display: block; margin: 1.25rem auto;" /></figure>

#### The Reparameterization Trick

While forward diffusion is conceptually a Markov chain (where *x*<sub>*t*</sub> depends on *x*<sub>*t*−1</sub>), modern implementations such as DDPMs (Denoising Diffusion Probabilistic Models) use the **reparameterization trick** to make training efficient.

Because the cumulative sum of Gaussian noise steps is itself a Gaussian distribution, you can skip the sequential chain and compute any noisy version *x*<sub>*t*</sub> directly from the clean image *x*<sub>0</sub> in a single shot. This mechanism is crucial because it allows the training loop to:

- **Efficiently generate training samples:** Instead of running 1,000 sequential steps per image, you pick a random timestep *t* and instantly compute the noisy image *x*<sub>*t*</sub> along with the exact ground-truth noise ε the model must predict.
- **Simplify the loss function:** It links step *t* directly back to the original image and the added noise, simplifying the training objective.

### 2. Training: Reverse Diffusion (Learning to Denoise)

If a Large Language Model learns by predicting a missing word in a sentence, a **Diffusion Model** learns by predicting missing visual information. Both systems reconstruct a clean, coherent whole from a corrupted input.

Phase 2—reverse diffusion—is where actual neural network training occurs. A neural network (commonly a U-Net or Diffusion Transformer) learns the exact inverse of the forward process. Given a noisy image *x*<sub>*t*</sub> and timestep *t*, the network predicts the noise component and subtracts it, transforming *x*<sub>*t*</sub> into a slightly cleaner image *x*<sub>*t*−1</sub>.

<figure><img src="/images/prompt-engineering-for-images/02-reverse-diffusion.jpg" alt="Phase 2: Reverse Diffusion — iteratively removing noise guided by a text prompt" style="max-width: 100%; height: auto; display: block; margin: 1.25rem auto;" /></figure>

### 3. Inference: Image Generation

After training, the model generates completely new images from scratch by running the learned reverse process starting from pure random noise. As noise is iteratively removed, a coherent image emerges from the static.

Models like Imagen operate in a compressed, lower-dimensional **latent space** rather than directly on raw pixels. Latent diffusion models first encode images into this compact representation, perform diffusion in latent space, and decode the refined latent representation back into pixel space—dramatically reducing compute requirements.

Your text prompt acts as a **conditioning signal** that guides every denoising step via text embeddings. Image generation workflows fall into three primary categories:

- **Text-to-Image (T2I):** Starting from pure noise and generating a brand-new image from a text prompt (e.g., *"A spaceship flying over a forest"*).
- **Image-to-Image (I2I):** Supplying both an existing image and a text prompt. The model anchors itself to the source image by adding a controlled amount of noise (strength/fidelity), acting as an editor guided by your prompt.
- **Text-to-Image Masking (Inpainting / Outpainting):** Using a digital stencil so the model adds noise and regenerates content *only* within the masked region while preserving everything else.

---

## Nano Banana

The nickname **Nano Banana** originated from an internal placeholder codename that went viral when the model was first tested anonymously on public evaluation leaderboards. The name stuck and became the popular shorthand for Google's natively multimodal Gemini image generation and editing capability across the Gemini app, Google Photos (*"Help me edit"*), and developer APIs—progressing from **`gemini-nano-banana-2.1`** to the December 2026 release of **`gemini-nano-banana-3`** on Vertex AI.

What makes Gemini image models unique is their native multimodal architecture. Rather than bolting a separate text model onto a separate image generator, Gemini processes text and images in a single unified model. This enables strong character and product likeness consistency across revisions, multi-image composition, and logical reasoning about visual content.

### What's New in Nano Banana 3 (`gemini-nano-banana-3`)

Launched on December 8, 2026 ([SiliconANGLE](https://siliconangle.com/2026/12/08/googles-nano-banana-3-launches-with-more-precise-editing-tools/)), **Nano Banana 3** is Google's most advanced image model, rolling out across the Gemini app, Google Search, and Google Workspace apps for AI Pro and Ultra subscribers alongside the Vertex AI endpoint (`gemini-nano-banana-3` on `locations/global`). Whereas earlier image generators treated every render as a flat bitmap that had to be regenerated from scratch whenever one detail went wrong, Nano Banana 3 moves directly into production-grade editing: users can tap a single object to edit it in isolation, automatically decompose a flat image into separate editable layers (background, foreground objects, and text, with occluded pixels filled in behind them), and export **transparent PNGs** (native RGBA alpha channel) or **editable SVGs** for the first time. Despite the jump in spatial control, typography, and editing precision, API pricing stays flat at **$1.50 per million input tokens** and **$30 per million output tokens**.

### Why Newer Models Improved: Interleaved Visual Thinking

If you have noticed that recent Gemini image models (`gemini-3-pro-image`, `gemini-3.1-flash-image`, **`gemini-nano-banana-2.1`**, and **`gemini-nano-banana-3`**) suddenly handle photorealism, exact object counts, typography, and structured layouts—such as architectural floorplans or Real2Sim scenes—far better than earlier diffusion models, the leap comes from four concrete architectural shifts:

1. **Interleaved Visual Thinking (Test-Time Compute for Images):** Older diffusion models compressed your prompt into a single static text embedding and ran one blind denoising pass with zero self-checking. Structured layouts like floorplans failed constantly because a single pass cannot verify wall connectivity, room adjacency, or label placement. Newer Gemini image models run an internal multi-step reasoning loop before returning the final pixels:
   - **Plan (`text`, `thought`):** Reason in text about spatial layout, geometry, and constraints.
   - **Internal Draft (`image`, `thought`):** Render an internal draft image as a visual scratchpad.
   - **Self-Verify (`text`, `thought`):** Inspect the draft against the prompt (counts, alignment, physics, lighting).
   - **Final Render (`image` + `thoughtSignature`):** Emit the refined final image.
2. **Unified Native Multimodal Backbone:** Instead of a frozen text encoder feeding a separate U-Net through a narrow cross-attention bottleneck, visual tokens are generated directly inside the same multimodal transformer that handles world knowledge, physics, and spatial reasoning.
3. **Stateful Multi-Turn Memory (`thoughtSignature`):** Passing the model's `thoughtSignature` across turns preserves exact spatial and object-identity state during iterative edits instead of drifting or hallucinating extra objects.
4. **High-Resolution Native Training & Typography:** Training natively at higher aspect-ratio-preserving resolutions (`1K`–`4K`) with strong text alignment eliminated the warped lines and garbled labels that previously ruined diagrams and floorplans.

Keep this shift in mind as you read Parts 2 and 3: every side-by-side comparison with **`gemini-nano-banana-2.1`** and **`gemini-nano-banana-3`** shows these improvements in action—and reveals which edge cases still require explicit prompt engineering.

---

## Gemini Image Generation in Vertex AI

Using Gemini Image models in **Vertex AI** offers granular control over output parameters that consumer interfaces do not expose. When generating print-ready assets, commercial creatives, or automated application workflows, Vertex AI Model Garden and the Vertex AI API expose explicit configuration controls:

- **Model Selection:** Choose the exact Gemini Image model version (e.g., `gemini-3-pro-image`, `gemini-3.1-flash-image`, `gemini-nano-banana-2.1`, `gemini-nano-banana-3`).
- **Output Format:** Specify `Image` only or `Image & Text` (`responseModalities`).
- **Resolution and Aspect Ratio:** Set exact aspect ratios (e.g., `1:1`, `4:3`, `16:9`) and output resolutions (`1K`, `2K`, `4K`).
- **File Type:** Choose PNG or JPEG output.
- **Safety Controls:** Configure person-generation policies (e.g., *Allow adults only*).
- **Grounding with Google Search:** Anchor visual generation to up-to-date real-world facts (such as a newly released product or recent event) rather than relying solely on static training data.

<figure><img src="/images/prompt-engineering-for-images/03-vertex-ai-model-settings.png" alt="Vertex AI Model Settings panel for Gemini Image generation" style="max-width: 480px; width: 100%; height: auto; display: block; margin: 1.25rem auto;" /></figure>

Scrolling further down in Vertex AI, you will also see familiar LLM parameters: **Output Token Limit**, **Temperature**, and **Top-P**. These parameters govern the underlying LLM component (the Text Encoder and any accompanying text output), *not* the pixel resolution directly. For example, **Output Token Limit** does not control image dimensions—output resolution is controlled separately via `ImageConfig`.

### Temperature

Temperature controls randomness in token selection. In multimodal image generation, it does not directly alter pixels, but it influences:
1. Any accompanying text response when using `Image & Text` mode.
2. How broadly the Text Encoder interprets conceptual ambiguity in your prompt.

Consider the prompt *"Homer Simpson eating ice cream"*:
- **Low Temperature (e.g., `0.2`):** Favors the most literal, highest-probability interpretation—likely a standard vanilla waffle cone in a predictable pose.
- **High Temperature (e.g., `0.9`):** Encourages less probable semantic associations—potentially yielding an ice cream sandwich, banana split, or an unconventional style and setting.

### Top-P (Nucleus Sampling)

Top-P restricts the token vocabulary pool considered during next-token prediction:
- **Low Top-P (e.g., `0.1–0.5`):** Narrow, high-probability associations and predictable visual defaults.
- **High Top-P (e.g., `0.95–1.0`):** Wider semantic exploration and greater conceptual diversity.

When using **"Image Only"** output, Output Token Limit, Temperature, and Top-P have minimal direct impact on the rendered pixels compared to `ImageConfig` settings (model, aspect ratio, resolution) and the prompt text itself.

---

## Why Image Prompting Is Hard

An image model does not read a prompt the way a human does. It passes your words through a **Text Encoder**, converting them into a high-dimensional mathematical vector called an **Embedding**. That vector acts as the GPS guiding the Diffusion process, which is why phrasing matters so much:

- **Specificity is Clarity:** *"A dog"* defines a massive search radius. *"A happy Golden Retriever puppy wearing a blue bandana"* points the embedding at a tight, unambiguous visual concept.
- **The Weight of Words:** Models typically prioritize concepts introduced early in the prompt. Think of the opening words as a **mental spotlight** that heavily influences composition.
- **The Pitfall of Ambiguity:** Abstract words like *"great"* or *"good"* carry almost no visual signal. Concrete visual adjectives like *"dramatic"*, *"vibrant"*, or *"ominous"* give the denoising process actionable direction.

In [Part 2](/prompt-engineering/image-generation/prompt-engineering-for-images-part-2/) *(publishing one week from when this article was posted)*, we put this theory into practice with the **Six-Component Framework**, negative prompting, and prompt weighting—comparing untouched Dec 2025 originals against newer Vertex AI Gemini image models and self-hosted open-weight reference models on the exact same prompts.
