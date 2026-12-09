---
name: open-generative-ai
description: Generate images, videos, and lip-sync content using Open-Generative-AI via the Muapi.ai API. Use when the user wants to generate or transform visual media (text-to-image, image-to-image, text-to-video, image-to-video, lip sync, dubbing) through Open-Generative-AI or Muapi.ai. Also use to run, configure, or automate the Open-Generative-AI app.
---

# Open-Generative-AI Skill

Open-Generative-AI is a local open-source studio (Next.js + Electron) that wraps the Muapi.ai API for AI media generation. Source: https://github.com/Anil-matcha/Open-Generative-AI

## Setup

**Run locally:**
```bash
git clone https://github.com/Anil-matcha/Open-Generative-AI.git
cd Open-Generative-AI
npm install
npm run dev        # http://localhost:3000
# or Docker:
docker compose up  # http://localhost:3001
```

**API key:** Get from https://muapi.ai (bring-your-own-key). The app stores it in localStorage on first use. For direct API calls, pass as header `x-api-key: YOUR_KEY`.

## API Reference

**Base URL:** `https://api.muapi.ai`  
**Auth header:** `x-api-key: YOUR_KEY`

### Generate image (text-to-image)
```bash
curl -X POST https://api.muapi.ai/v1/{model-endpoint} \
  -H "x-api-key: YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"prompt": "a futuristic city at sunset"}'
```

### Poll for result
```bash
curl https://api.muapi.ai/v1/predictions/{request_id}/result \
  -H "x-api-key: YOUR_KEY"
# Poll until status == "completed"
```

### Upload reference image (image-to-image / image-to-video)
```bash
curl -X POST https://api.muapi.ai/v1/upload_file \
  -H "x-api-key: YOUR_KEY" \
  -F "file=@/path/to/image.png"
# Returns a hosted URL to use as reference
```

### Lip sync
```javascript
// processLipSync({ image_url, audio_url })
// or processLipSync({ video_url, audio_url })
```

## Supported Studios

| Studio | Input | Output |
|--------|-------|--------|
| Image Studio | text or image | image |
| Video Studio | text or image | video |
| Lip Sync Studio | image/video + audio | video |
| Cinema Studio | text + lens/aperture params | cinematic image |
| Workflow Studio | multi-step pipeline | varies |

Supported models include: Flux, Midjourney, Kling, Veo, Sora, Stable Diffusion, and 600+ others via Muapi.ai catalog.

## Local models (Electron app only)

The desktop app supports running local models via:
- **sd.cpp** — Stable Diffusion
- **Wan2GP** — video generation

Configure via Model Manager inside the app.

## Workflow Studio

Workflows are callable via the Muapi API. Engine: https://github.com/SamurAIGPT/Vibe-Workflow  
Build multi-step pipelines visually in the app, then trigger via API.

## Tips

- Use `upload_file` first when doing image-to-image or image-to-video — get the hosted URL, then pass it as reference.
- Poll `/predictions/{id}/result` every 2–3 seconds until `status == "completed"`.
- For sensitive content, prefer local models (sd.cpp/Wan2GP) in the Electron app — Muapi.ai is a third-party service.
- Up to 14 reference images are supported for compatible models.
