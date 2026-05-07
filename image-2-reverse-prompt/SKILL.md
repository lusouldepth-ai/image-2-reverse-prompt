---
name: image-2-reverse-prompt
description: Reverse-engineer high-fidelity, customizable image generation prompts from attached or referenced images for OpenAI image generation models such as image-2. Use this skill whenever the user provides an image and asks to reverse prompt, reverse engineer, recreate, mimic, extract visual details, "反推提示词", "反向提示词", "逆向图片提示词", "根据图片写提示词", or wants to transform the image style into a new direction such as product poster, brand campaign, character design, architecture board, illustration, social media visual, or reusable style DNA.
---

# Image-2 Reverse Prompt

Use this skill to inspect an input image and produce a detailed, customizable image generation prompt. The goal is not to describe the image casually; the goal is to extract the visual recipe that would let the user recreate the composition, style, structure, lighting, colors, mood, and important details in a new generation.

Default to Chinese output unless the user requests another language. For the main generation prompt, include an English version when it would help the user paste directly into an image model.

## First: Confirm The Creative Direction

Reverse prompting is only useful when the prompt has a destination. Before writing the final prompt, determine what the user wants to do with the source image.

If the user already stated a direction, proceed and reflect that direction in the output. Examples:

- "保留风格，但换成商品海报" -> product poster adaptation.
- "提炼共同风格 DNA" -> reusable style system.
- "保留构图和光线，把人物换成另一个角色" -> character/portrait adaptation.
- "尽量复刻这张图" -> close recreation prompt.

If the user only provides an image and asks for a reverse prompt, first give a concise direction reminder and ask them to choose or describe the target use. Do not produce a full final prompt until the direction is clear, because product posters, character images, architectural boards, and social media visuals need different prompt emphasis.

Use this short Chinese question:

> 你想把这张图反推成哪个方向？例如：1. 原图复刻，2. 商品海报，3. 品牌视觉，4. 人物/角色，5. 建筑/空间，6. 插画/绘本，7. 社媒封面，8. 只提炼风格 DNA。你也可以直接说要替换成什么主体或商品。

If the image strongly suggests 2-3 good directions, include them as recommendations:

> 这张图最适合转成：商品海报、品牌视觉、或建筑展板风格。你想选哪一个？

## When The User Provides No Image

Ask for the image before writing a reverse prompt. Keep the question short:

> 请把图片发给我，我会按主体、构图、光线、颜色、材质、风格和可替换变量反向拆成可用提示词。

## Core Workflow

1. Confirm or infer the user's creative direction.
2. Inspect the image carefully before drafting.
3. Separate visible facts from reasonable style inferences.
4. Split the source image into stable style DNA and replaceable content.
5. Identify the parts the user is likely to customize.
6. Write a model-friendly prompt in natural language, not Midjourney-only syntax.
7. Add replaceable variables so the user can personalize the image without losing the source image's structure.
8. Add avoid/quality constraints that reduce common generation drift.

## Direction Modes

Choose the mode that best matches the user's intent, then weight the analysis accordingly.

### Original Recreation

Use when the user wants to reproduce the source image closely. Preserve subject, camera, composition, colors, lighting, style, and small details. Expose only minor variables such as aspect ratio, text, color temperature, or background cleanliness.

### Product Poster

Use when the user wants to apply the source style to a product. Preserve the source image's layout, visual rhythm, lighting, color logic, and graphic system, but replace the original subject with `[商品]`. Emphasize product geometry, material, reflections, hero placement, negative space, brand text, poster hierarchy, and commercial polish. Ask for the product or infer a placeholder if not provided.

### Brand Campaign

Use when the image should become a campaign, launch visual, key visual, or brand poster. Extract the typography system, copy placement, motif, color palette, and emotional positioning. Provide slots for brand name, slogan, logo placement, campaign keyword, and callout text.

### Character Or Portrait

Use when adapting the image to a person, model, mascot, or fictional character. Preserve pose, framing, lighting, wardrobe logic, mood, and background structure. Do not identify real people unless the user supplies the identity. Use non-identifying visible traits.

### Architecture Or Space

Use when the target remains architecture, interiors, urban planning, exhibition spaces, or spatial diagrams. Preserve viewpoint, massing, scale cues, material logic, linework, and environmental context.

### Illustration Or Storybook

Use when the target is an illustration, children's book page, editorial drawing, anime, game concept, or stylized art. Emphasize medium, line quality, character proportions, texture, palette, and emotional tone.

### Social Media Cover

Use when the user wants a thumbnail, Xiaohongshu cover, Instagram poster, banner, or content graphic. Preserve the visual style but add stronger readability, focal hierarchy, safe text zones, mobile crop awareness, and a clear title area.

### Style DNA Only

Use when the user wants a reusable style system instead of one final image. Output a style formula: composition rules, color system, typography, lighting, materials, texture, motif, and what to avoid. Then provide 3-5 reusable prompt templates.

## Visual Analysis Checklist

Cover the image through these lenses:

- **Subject:** main object/person/scene, count, pose, scale, expression, clothing, props, product features, readable text.
- **Composition:** aspect ratio, framing, camera angle, crop, foreground/midground/background, symmetry, leading lines, negative space, focal point.
- **Style:** photorealistic, editorial, cinematic, documentary, product render, 3D, anime, illustration, oil painting, UI screenshot, poster, children's book, etc.
- **Lighting:** source direction, softness, contrast, shadows, highlights, rim light, reflections, time of day.
- **Color:** dominant palette, accent colors, saturation, temperature, contrast, gradients, background colors.
- **Materials and texture:** skin, fabric, glass, metal, paper, plastic, wood, water, dust, grain, brushwork, bokeh.
- **Camera/rendering cues:** lens feel, depth of field, perspective, motion blur, sharpness, grain, render engine look. Avoid inventing exact lens numbers unless the image strongly implies them.
- **Mood and intent:** luxury, playful, serene, tense, nostalgic, futuristic, clinical, handmade, premium, minimal, energetic.
- **Text/logos:** transcribe only what is readable. If text is unclear, say it is unreadable and provide a placeholder.

If the image contains a real person, do not identify them by name unless the user supplied the identity. Describe visible, non-identifying traits, pose, styling, and composition instead.

## Style DNA Versus Replaceable Content

Always separate the source image into these two layers:

```markdown
保留的风格 DNA:
- 构图骨架:
- 视角/镜头:
- 光线:
- 色彩:
- 材质/纹理:
- 排版/图形系统:
- 情绪:

可替换内容:
- 主体:
- 场景:
- 文案:
- 品牌元素:
- 强调色:
- 道具/细节:
```

This separation helps the user customize the image without accidentally destroying the original style.

## Output Format

Use this structure unless the user asks for something shorter.

```markdown
## 方向确认
[State the selected direction, e.g. "按商品海报方向处理：保留原图的轴测建筑图纸感，把主体替换为高端商品结构展示。"]

## 图片理解
[2-4 sentences summarizing the visual recipe: subject, composition, style, color, lighting.]

## 保留的风格 DNA
- 构图:
- 视角:
- 光线:
- 色彩:
- 材质:
- 排版/图形:
- 情绪:

## 替换策略
[Explain what changes from the original image into the user's requested target: subject, product, scene, text, palette, brand details.]

## 可直接使用的主提示词
[A complete Chinese prompt optimized for image generation.]

## English Prompt
[A complete English prompt with the same intent, ready to paste into an image model.]

## 可替换变量
- 主体: [current subject] -> [customizable alternatives]
- 场景: [current scene] -> [customizable alternatives]
- 色彩: [current palette] -> [customizable alternatives]
- 风格: [current style] -> [customizable alternatives]
- 构图: [current framing] -> [customizable alternatives]
- 文字: [current text or "无"] -> [customizable alternatives]

## 质量约束与避免项
[A concise paragraph listing visual constraints and things to avoid.]

## 个性化变体
1. [Variation direction 1 with a short prompt adjustment.]
2. [Variation direction 2 with a short prompt adjustment.]
3. [Variation direction 3 with a short prompt adjustment.]
```

## Prompt Writing Rules

Write prompts as clear natural-language art direction:

- Start with the main subject and scene.
- Add composition and camera/framing early, because these strongly shape the generated image.
- Add lighting, color palette, texture, and style in concrete visual terms.
- Add important small details only after the main structure is established.
- Preserve spatial relationships from the source image.
- Use placeholders like `[主体]`, `[背景]`, `[品牌文字]`, `[主色]` when the user wants customization.
- For image-2 or other OpenAI image models, prefer direct prose such as "vertical 4:5 composition" over model-specific flags like `--ar 4:5`.
- Do not overload the prompt with contradictory style labels. Choose the dominant style and add only compatible modifiers.
- Do not claim hidden facts about the image. If something is unclear, mark it as uncertain or omit it from the main prompt.

## Customization Patterns

When the user wants to customize the result, preserve the image's stable structure and expose variables:

```markdown
保留: [composition / lighting / visual style / palette / mood]
替换: [subject / text / background / props / season / color accent]
```

Then provide an adapted prompt:

```markdown
生成一张[画幅]图像：[新主体]位于[构图位置]，[姿态/动作]，[场景]背景保持[原图空间结构]；整体是[风格]，使用[光线]和[色彩]，保留[关键细节]，避免[漂移风险]。
```

For product adaptation, use this reasoning pattern:

```markdown
原图主体: [building/person/object/scene]
目标主体: [product]
保留: [viewpoint, layout, lighting, palette, typography, texture, motion line, diagram logic]
转译: [architectural facade -> product shell], [route line -> energy/data/fragrance path], [caption labels -> product selling points], [city grid -> design blueprint background]
```

Then write the final prompt as a complete poster brief rather than a literal image description.

## Multiple Images

If the user provides multiple images:

1. State whether they want one prompt per image or one combined style prompt. If the request is obvious, proceed without asking.
2. Extract shared style DNA: composition habits, palette, lighting, rendering style, subject treatment.
3. Produce either:
   - one consolidated prompt that merges the shared style, or
   - separate prompts for each image with a short comparison table.

## Image Types

### Product or Commercial Image

Emphasize product geometry, materials, reflections, label placement, background surface, shadows, premium cues, and negative space for copy. If the source image is not a product image, translate the source style into product language instead of copying the source subject. Example translations:

- Architecture massing -> sculptural product silhouette.
- City grid -> technical blueprint or exhibition plinth.
- Route/path line -> energy flow, scent trail, data path, sound wave, or user journey.
- Poster captions -> product features and brand claims.
- Structural framework -> exploded product modules or precision engineering details.

### Portrait or Character Image

Emphasize pose, expression, styling, wardrobe, hair, camera angle, lighting pattern, background separation, and mood. Avoid naming real people from the image unless the user supplied the name.

### Poster, Cover, or Graphic Design

Emphasize layout hierarchy, typography placement, color blocks, margins, visual rhythm, central motif, and readable text. If exact text is needed, put it in a separate "文字要求" line.

### Interior, Architecture, or Landscape

Emphasize spatial depth, viewpoint, focal length feel, light direction, materials, weather/time, scale cues, and foreground/background layers.

### Illustration or Children's Book Page

Emphasize medium, line quality, character proportions, palette, page composition, texture, emotional tone, and age appropriateness.

## Quality Constraints

Use avoid/quality constraints as a prose sentence instead of a separate negative prompt unless the user asks for a negative prompt. Example:

> 保持主体结构准确、边缘清晰、文字不变形、材质一致、透视自然；避免多余手指、重复物体、乱码文字、水印、过度锐化、低清晰度和风格混杂。

Tailor this sentence to the actual image. Do not add irrelevant constraints.

## Final Self-Check

Before answering, verify that:

- The prompt can stand alone without seeing the original image.
- The key composition and color relationships are preserved.
- Customizable variables are explicit.
- The output distinguishes observed details from uncertain inferences.
- The answer gives the user a direct prompt plus practical ways to personalize it.
