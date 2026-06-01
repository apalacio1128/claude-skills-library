---
name: nano-banana
description: Generate and edit images using Nano Banana via Gemini CLI. Use when the user asks to create, generate, make, draw, design, or edit any image, thumbnail, icon, diagram, pattern, illustration, photo, or visual content. Also use when the user asks for prompt ideas or inspiration for image generation.
---

# Nano Banana Image Generation

Generate professional images via the Gemini CLI's nanobanana extension.

## When to Use

Use when the user:
- Asks for any image, graphic, illustration, or visual
- Wants a thumbnail, featured image, or banner
- Requests icons, diagrams, or patterns
- Asks to edit, modify, or restore a photo
- Wants prompt ideas or inspiration for image generation

## Setup (first time only)

```bash
# 1. Install Gemini CLI
npm install -g @google/gemini-cli

# 2. Set API key
export NANOBANANA_GEMINI_API_KEY="your-key"

# 3. Install nanobanana extension
gemini extensions install https://github.com/gemini-cli-extensions/nanobanana
```

Verify: `gemini extensions list | grep nanobanana`

## Commands

Always use `--yolo` to auto-approve tool actions.

| Command | Use Case |
|---------|----------|
| `gemini --yolo "/generate 'prompt'"` | Text-to-image |
| `gemini --yolo "/edit file.png 'instruction'"` | Modify existing image |
| `gemini --yolo "/restore old_photo.jpg 'fix scratches'"` | Repair damaged photos |
| `gemini --yolo "/icon 'description'"` | App icons, favicons |
| `gemini --yolo "/diagram 'description'"` | Flowcharts, architecture |
| `gemini --yolo "/pattern 'description'"` | Seamless textures |
| `gemini --yolo "/story 'description'"` | Sequential/narrative images |
| `gemini --yolo "/nanobanana prompt"` | Natural language interface |

## Common Sizes

| Use Case | Dimensions | Flag |
|----------|------------|------|
| YouTube thumbnail | 1280x720 | `--aspect=16:9` |
| Blog featured image | 1200x630 | Social preview friendly |
| Square social | 1080x1080 | Instagram, LinkedIn |
| Twitter/X header | 1500x500 | Wide banner |
| Vertical story | 1080x1920 | `--aspect=9:16` |

## Options

- `--count=N` - Generate N variations (1-8)
- `--preview` - Auto-open generated images
- `--styles="style1,style2"` - Apply artistic styles
- `--format=grid|separate` - Output arrangement

## Model Selection

Default: `gemini-2.5-flash-image` (~$0.04/image)

For higher quality: `export NANOBANANA_MODEL=gemini-3-pro-image-preview`

## Output

All images saved to `./nanobanana-output/` in the current directory.

## Prompt Crafting Tips

1. **Be specific** - include style, mood, colors, composition
2. **Add "no text"** - if you don't want text rendered in the image
3. **Reference styles** - "editorial photography", "flat illustration", "3D render", "watercolor"
4. **Specify aspect context** - "wide banner", "square thumbnail", "vertical story"

For a curated collection of 9,900+ community prompts organized by category, see `references/prompt-gallery.md`.

## Prompt Categories (quick reference)

**Use Cases**: profile/avatar, social media post, infographic, YouTube thumbnail, comic/storyboard, product marketing, e-commerce, game asset, poster/flyer, app/web design

**Styles**: photography, cinematic, anime/manga, illustration, sketch/line art, 3D render, chibi, isometric, pixel art, oil painting, watercolor, ink/Chinese, retro/vintage, cyberpunk/sci-fi, minimalism

**Subjects**: portrait, character, group/couple, product, food/drink, fashion, animal/creature, vehicle, architecture/interior, landscape/nature, cityscape/street, diagram/chart, text/typography, abstract/background

## Example Prompts

### Quote Card
```
A wide quote card with a brown background and light-gold serif font: "Stay Hungry, Stay Foolish" and smaller text: "—Steve Jobs." Large subtle quotation mark before text. Portrait on left, text on right. Text occupies two-thirds, portrait one-third, slight gradient transition.
```

### Blog Header
```
modern flat illustration of developer coding at laptop, purple and blue gradient background, minimalist style, no text
```

### Product Shot
```
professional editorial photo of coffee cup next to laptop on wooden desk, morning sunlight, shallow depth of field, no text
```

### Tech Abstract
```
abstract visualization of neural network connections, dark background with glowing blue nodes, futuristic style
```

## After Generation

1. List `./nanobanana-output/` to find generated files
2. Present the image(s) to the user
3. Offer to regenerate with variations if needed

## Iterations

- **"Try again"** → regenerate with `--count=3`
- **"Make it more [adjective]"** → adjust prompt
- **"Edit this one"** → use `/edit nanobanana-output/filename.png 'adjustment'`
- **"Different style"** → add `--styles="requested_style"`

## Troubleshooting

| Problem | Solution |
|---------|----------|
| API key not set | `export NANOBANANA_GEMINI_API_KEY="your-key"` |
| Extension not found | `gemini extensions install https://github.com/gemini-cli-extensions/nanobanana` |
| Quota exceeded | Wait for reset or switch to flash model |
| Generation failed | Simplify prompt, check for policy violations |
