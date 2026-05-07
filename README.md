# Image-2 Reverse Prompt Skill

`image-2-reverse-prompt` is a Codex/Claude-style skill for turning a reference image into a detailed, customizable image generation prompt.

It is designed for workflows where a user provides an image and wants to:

- reverse-engineer the image into a usable prompt;
- preserve the image style but change the subject;
- adapt a visual style into a product poster, brand campaign, character design, architecture board, illustration, or social media cover;
- extract reusable "style DNA" from one or more images.

The skill defaults to Chinese output and includes an English prompt section for direct use with image generation models such as OpenAI image models.

## What It Adds

The skill does more than describe the image. It first clarifies the user's creative direction, then separates the reference into:

- style DNA to preserve;
- content that can be replaced;
- prompt-ready composition, lighting, color, material, and typography instructions;
- customization variables;
- quality constraints and avoid items.

If the user only provides an image without a direction, the skill asks them to choose a target such as:

- original recreation;
- product poster;
- brand campaign;
- character or portrait;
- architecture or space;
- illustration or storybook;
- social media cover;
- style DNA only.

## Installation

Copy the skill folder into your Codex skills directory:

```bash
cp -R image-2-reverse-prompt ~/.codex/skills/
```

Then restart or refresh the host environment if needed so the skill list reloads.

## Usage Examples

```text
我发一张图，帮我反推 image-2 提示词。
```

```text
保留这张图的风格，但主体换成一款香水，做成高级商品海报。
```

```text
这几张图风格很像，帮我提炼共同风格 DNA，再给 3 个可复用提示词模板。
```

```text
根据这张人物照片写反向提示词，保留构图和光线，把角色换成科幻机甲设计师。
```

## Output Structure

The skill normally returns:

- direction confirmation;
- image understanding;
- preserved style DNA;
- replacement strategy;
- Chinese master prompt;
- English prompt;
- customizable variables;
- quality constraints;
- personalized variants.

## Repository Contents

```text
image-2-reverse-prompt/
  SKILL.md
  evals/
    evals.json
image-2-reverse-prompt.skill
README.md
LICENSE
```

## License

MIT License.
