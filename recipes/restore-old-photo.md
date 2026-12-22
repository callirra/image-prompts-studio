[All templates](../README.md) · [全部模板](../README-zh.md) · [Callirra](https://callirra.com/image-prompts-studio/restore-old-photo)

# Restore Old Photo · 老照片修复

![Restore Old Photo](../images/restore-old-photo.webp)

Repair scans without losing the person: remove scratches, dust and creases, fix fading and light damage, and keep the original grain so it still looks like an old photo.

修复扫描件但不改变本人：去掉划痕、灰尘与折痕，修褪色与漏光，同时保留原有颗粒，让它还是一张老照片。

## 1 · Cover example / 封面同款

GPT Image 2.6 Flare · text-to-image · 16:9 · 1K

```text
A horizontal side-by-side archival photo restoration demonstration, two equal halves with the identical composition. A fictional 1930s mustached Chinese railway conductor standing in his dark uniform and cap in front of an old steam locomotive. On the left yellowed sepia, faded emulsion, abrasion, fold line and several white scratches. Right is the exact same photograph cleaned, neutral grayscale with crisp realistic period detail and expressive wrinkles, identical pose and background. No lettering or added labels.
```

[Use this prompt in Callirra](https://callirra.com/image-prompts-studio?template=restore-old-photo&set=Cover%20example#studio-generator)

## 2 · Light Cleanup Scan / 轻度清理

Nano Banana 2 · image-to-image · 1:1 · 2K

One scan of an old photo. Check the problem first: use this entry only when there is dust and a slight colour cast, because it changes the least and has the lowest failure rate.

1 张老照片扫描件。先看清问题：只有灰尘与轻偏色才用这档，改动最小、失败率最低。

```text
Restore the old photo in the reference image with minimal intervention. Rules, in order: do not alter facial features, proportions, expression or identity of the people in the photo; only repair damage, never redraw the subjects; keep the exact original framing, crop and border of the scan. Repair tasks: remove dust specks, fine scratches, hairline cracks and fingerprint smudges; even out the mottled discolouration across the background; reduce the yellow cast toward neutral while keeping a slight warm vintage tone; recover some shadow detail without lifting the blacks into grey. Preservation: keep the original grain, the slightly soft focus, the original tonal curve and the paper fibre texture so the result still reads as an old photograph, not a modern digital file. Tone: gentle contrast with details visible in both faces and clothing, no clipped highlights, no crushed shadows, no added digital sharpness and no upscaling artefacts. Do not add any new objects, do not remove any people, do not change the background layout unless the background is damaged. Output the same aspect ratio as the input scan, no added border, no watermark.
```

[Use this prompt in Callirra](https://callirra.com/image-prompts-studio?template=restore-old-photo&set=Light%20Cleanup%20Scan#studio-generator)

## 3 · Heavy Damage Repair / 重度修复

GPT Image 2.5 Flare · image-to-image · 3:4 · 2K

The first principle of restoration is to not change the person: repair only the damage and never redraw the facial features. Those two sentences have to go at the very front of the prompt.

修复类的第一原则是不改变本人：只修损伤，不重画五官。提示词里这两句要放在最前面。

```text
Repair a badly damaged family photograph from the reference image while keeping everything about the people unchanged. Absolute rules: do not alter facial features, eye shape, expression, proportions or identity; only repair damage, never redraw the subjects; keep the original framing and crop. Damage to repair: fill the vertical crease running through the middle with matching tone and grain, remove the water stain across one corner, reconstruct the missing corner area using the surrounding pattern, remove tape residue, erase pen marks and dust, and close the crack lines so no patch shape remains visible. Continuity: every repaired area must continue the surrounding grain, tonal value and colour balance seamlessly, so that no boundary between repaired and original areas can be seen. Preservation: keep the original film grain, the slight softness of the focus and the aged paper texture; keep the tonal character of the era, with mild fading at the edges and slightly yellowed highlights. Do not add digital sharpness, do not smooth skin, do not change the light direction, do not add or remove people or objects. Output the same composition as the original scan with no added border, no colour grading beyond neutralisation of the stains, no watermark.
```

[Use this prompt in Callirra](https://callirra.com/image-prompts-studio?template=restore-old-photo&set=Heavy%20Damage%20Repair#studio-generator)

## 4 · Memory Portrait Restore / 情感修复

GPT Image 2.5 Flare · image-to-image · 2:3 · 2K

Preserve the original grain and framing. Only repair damage to the print.

保留颗粒与原构图，只修复相纸损伤。

```text
Carefully restore a single-person portrait from the reference image, treating the subject's identity and expression as untouchable. Rules: do not alter facial features, eye shape, eyebrows, mouth, hairstyle, expression, proportions or identity in any way; only repair damage and improve legibility, never redraw or idealise the person; keep the original pose, framing and crop. Repair: remove scratches, dust and speckles; reduce the haze and yellow cast; recover the detail in the eyes, hair and clothing edges; even out the faded areas so the face reads clearly while the edges stay slightly lighter; remove any stains without introducing new marks. Preservation: keep the original film grain, the shallow depth of field, the tonal curve of the era and the paper texture; the result must still look like a well-kept old photograph rather than a modern portrait. Do not beautify, do not reshape the face, do not add catchlights that were not there, do not change the background beyond cleaning it. Output the same composition and aspect ratio as the scan, with no added border and no watermark.
```

[Use this prompt in Callirra](https://callirra.com/image-prompts-studio?template=restore-old-photo&set=Memory%20Portrait%20Restore#studio-generator)

## 5 · Text-Only Restore Sample / 纯文字样例

Nano Banana 2 Lite · text-to-image · 1:1 · 1K

```text
A restored vintage black-and-white portrait of a generic adult leaning slightly toward the camera against a plain studio backdrop, presented as an example of careful photo restoration. The image shows the character of a well-kept old print: fine original film grain, slightly soft focus, gentle contrast with open shadows, a faint warm tone in the highlights, and a subtle paper texture across the frame. The subject's hair, clothing and backdrop are all rendered in soft midtones with clean edges and no digital artifacts. Lighting comes from one soft source at the upper left as in a period studio portrait, with no added catchlights and no modern retouching. Present it as an honest restoration: no sharpening halos, no smoothing, no invented detail, no added border, no colour grading beyond a neutral black and white with a slight vintage warmth, no text and no watermark.
```

[Use this prompt in Callirra](https://callirra.com/image-prompts-studio?template=restore-old-photo&set=Text-Only%20Restore%20Sample#studio-generator)

## Tips · 小技巧

**The person no longer looks like themselves because the AI redrew the face** Lock it down: 'do not alter facial features, proportions, expression or identity', and add 'only repair damage, never redraw the subject'.

**The result looks like a modern high-resolution photo and the period feel is gone** State what to preserve: 'keep the original grain, the slightly soft focus, the original tonal curve and the paper texture', and make it explicit: 'do not add digital sharpness'.

**人变得不像本人（AI 重画了脸）** 明确要求：do not alter facial features, proportions, expression or identity；并加 only repair damage, never redraw the subject。

**修完像现代高清照，年代感没了** 写保留项：keep the original grain, the slightly soft focus, the original tonal curve and the paper texture；并明确 do not add digital sharpness。
