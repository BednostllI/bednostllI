# README Visual Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers-subagent-driven-development (recommended) or superpowers-executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Refresh the profile README with natural Russian and English copy and a black-dominant, purple-neon atmospheric anime-inspired banner that may feature an anime character, preserving existing claims, badges, stats, structure, and all other assets.

**Architecture:** This is a static-content-only change. Edit `README.md` in place while preserving its existing bilingual Markdown layout and integrations, and replace only `assets/banner.png` with a 1500×400 atmospheric anime-inspired artwork, with or without an anime character, containing the identity text; do not touch the social preview or repository code/configuration.

**Tech Stack:** GitHub-flavored Markdown; PNG image asset; Python 3.12 standard library for image-dimension and byte-hash checks; Git.

---

## File map

- `README.md` — revise natural Russian and English prose, including the banner's descriptive alt text, without changing headings/order, claims, badges, stats URLs or locale, or closing line.
- `assets/banner.png` — replace with the approved 1500×400 black/purple atmospheric anime-inspired graphic, which may feature any anime character, with `Kriptosha — Python · TypeScript · automation` set as readable integrated artwork typography. A specific character, franchise, or recognizable licensed character is not required or prescribed.
- `assets/social-preview.png` — explicitly unchanged; verify its bytes against baseline SHA-256 `E290E44D3BE4D45CDDF1912A2A80A8379C38378E405A9E804B005ED7AC81B713`.

## Task 1: Record immutable integration and asset baselines

**Files:**
- Read: `README.md`
- Read: `assets/social-preview.png`
- No files modified

- [x] **Step 1: Verify the current social-preview hash**

Run in PowerShell from the repository root:

```powershell
(Get-FileHash assets/social-preview.png -Algorithm SHA256).Hash
```

Expected: `E290E44D3BE4D45CDDF1912A2A80A8379C38378E405A9E804B005ED7AC81B713`. If the checked-out baseline differs, stop and investigate rather than silently accepting a new baseline.

- [x] **Step 2: Record README invariants before editing**

Run:

```powershell
Select-String -Path README.md -Pattern '^## ','assets/banner.png','img.shields.io/badge/','github-readme-stats.vercel.app','locale=ru','<picture>','Статистика GitHub / GitHub stats','Спасибо, что заглянули · Thanks for stopping by'
```

Expected: headings `## Обо мне / About`, `## Стек / Stack`, `## Подход / Approach`, `## GitHub`; banner path; eight shield badge URLs; dark and default stats URLs both ending in `locale=ru`; picture/alt text; and closing bilingual line are present. Keep these integration elements intact in subsequent edits.

## Task 2: Rewrite bilingual README prose without changing its claims

**Files:**
- Modify: `README.md`

- [ ] **Step 1: Replace the exact existing prose strings with natural equivalents**

In `README.md`, apply the following exact substitutions, retaining all surrounding Markdown, image markup, headings, badge URLs, stats markup/URLs, whitespace structure, and footer:

1. Replace the banner image element:
   - Old: `  <img src="assets/banner.png" alt="Kriptosha — Python · TypeScript · automation" width="100%">`
   - New: `  <img src="assets/banner.png" alt="Атмосферная ночная городская сцена в чёрных и фиолетовых тонах с неоновым свечением и надписью Kriptosha — Python · TypeScript · automation / Atmospheric nighttime city scene in black and purple with neon glow and the text Kriptosha — Python · TypeScript · automation" width="100%">`
2. Replace the Russian biography:
   - Old: `Учусь кодить, вайбкодю и делаю разное — ботов, сайты, скрипты и всё, что покажется интересным. Берусь и за коммерческие заказы. В профиле — мои проекты и эксперименты.`
   - New: `Учусь программировать, экспериментирую с вайб-кодингом и делаю разное: ботов, сайты, скрипты и всё, что кажется интересным. Берусь и за коммерческие заказы. В профиле делюсь своими проектами и экспериментами.`
3. Replace the English biography:
   - Old: `I’m learning to code, vibe-coding, and making all kinds of things — bots, websites, scripts, and whatever else seems interesting. I take on paid projects too. This profile is where I share my projects and experiments.`
   - New: `I’m learning to code, experimenting with vibe coding, and building all kinds of things: bots, websites, scripts, and whatever else catches my interest. I also take on paid projects. Here I share my projects and experiments.`
4. Replace approach bullet 1 with these exact two lines:
   - Old: `- **Конкретика вместо общих слов.** Если что-то не проверено или не работает — так и написано.  ` followed by `  **Straightforward, not vague.** If something hasn’t been tested or doesn’t work, I say so.`
   - New: `- **По делу, без общих слов.** Если что-то не проверено или не работает, я так и пишу.  ` followed by `  **Clear and specific.** If something hasn’t been tested or doesn’t work, I say so.`
5. Replace approach bullet 2 with these exact two lines:
   - Old: `- **Сначала рабочая версия, потом улучшения.** Без преждевременной архитектуры.  ` followed by `  **Working version first, improvements later.** No overengineering before it’s needed.`
   - New: `- **Сначала рабочая версия, потом доработки.** Без архитектуры ради архитектуры.  ` followed by `  **Working version first, refinements later.** No architecture for its own sake.`
6. Replace approach bullet 3 with these exact two lines:
   - Old: `- **Ограничения видны.** В README, а не только в голове автора.  ` followed by `  **Limitations are out in the open.** In the README, not just in my head.`
   - New: `- **Ограничения не скрываю.** Описываю их в README, а не держу в голове.  ` followed by `  **I don’t hide limitations.** I describe them in the README instead of keeping them to myself.`

The new wording preserves the original claims: learning and vibe coding; making bots, websites, scripts and other interesting things; taking paid projects; sharing projects and experiments; stating when things are untested or broken; working version before improvements without premature architecture; and documenting limitations in the README. Do not add biography, technologies, project claims, or availability claims. The bilingual alt text describes the new atmospheric anime-inspired art and its exact identity text. If the artwork includes a character, update the alt text to describe the visible character accurately without asserting an unapproved identity.

- [ ] **Step 2: Verify preserved README integrations and language pairing**

Run:

```powershell
Select-String -Path README.md -Pattern '^## ','assets/banner.png','img.shields.io/badge/','github-readme-stats.vercel.app','locale=ru','<picture>','Статистика GitHub / GitHub stats','Спасибо, что заглянули · Thanks for stopping by'; (Select-String -Path README.md -Pattern 'img.shields.io/badge/').Count
```

Expected: four original bilingual headings and banner, picture, bilingual stats alt, and footer are present; both stats URL lines still contain `locale=ru`; badge count prints `8`. Inspect Russian and English prose side by side and confirm each claim listed in Step 1 is represented without adding claims.

## Task 3: Replace the existing banner artwork

**Files:**
- Modify: `assets/banner.png`

- [ ] **Step 1: Generate and save the final artwork at the existing path**

Use the available image-generation workflow to create and export one finished PNG directly as `assets/banner.png`, replacing the prior image. Use this exact generation brief:

> Create a wide 1500×400 profile README banner, cinematic and atmospheric, with an anime-inspired nighttime city setting. An anime character may be included; any anime character is allowed, with no requirement to depict a specific character, franchise, or recognizable licensed character. Black and near-black dominate; use restrained vivid purple/magenta neon signage, soft glow bloom, rain or haze, rim-lit architecture, and layered city depth. Integrate the exact legible text `Kriptosha — Python · TypeScript · automation` as stylish high-contrast display typography. Keep all lettering inside generous safe margins, uncropped, with clean spelling and strong contrast against a quiet dark area. Convey the anime-inspired atmosphere through visual style, lighting, setting, and optionally a character. Do not add other words, logos, claims, or borders. Export as PNG at exactly 1500×400.

Do not edit `assets/social-preview.png`. If the image-generation workflow cannot export those exact dimensions, resize or crop the generated artwork while preserving complete text and safe margins, then save the resulting PNG to the required existing path.

- [ ] **Step 2: Confirm the replacement is a readable 1500×400 PNG**

Run this exact Python command in PowerShell:

```powershell
python -c "import struct; p='assets/banner.png'; d=open(p,'rb').read(); assert d[:8]==b'\x89PNG\r\n\x1a\n', 'not PNG'; w,h=struct.unpack('>II',d[16:24]); print(f'{p}: {w}x{h}, {len(d)} bytes'); assert (w,h)==(1500,400), f'expected 1500x400, got {w}x{h}'"
```

Expected: `assets/banner.png: 1500x400, <positive byte count> bytes` and exit code 0. Open the image at 1500×400 and approximately 750×200. Confirm text is legible, correctly spelled, uncropped, and separated from the background; black dominates with purple neon; and the artwork has an atmospheric anime-inspired style. If a character appears, confirm it fits the scene and the README alt text accurately describes the visible artwork. Do not reject an otherwise compliant image merely because it includes an anime character.

## Task 4: Validate the complete static deliverable

**Files:**
- Verify: `README.md`
- Verify: `assets/banner.png`
- Verify unchanged: `assets/social-preview.png`

- [ ] **Step 1: Run a deterministic README invariant check**

Run:

```powershell
python -c "from pathlib import Path; import re; s=Path('README.md').read_text(encoding='utf-8'); assert s.count('## ')==4, 'expected four original headings'; assert s.count('img.shields.io/badge/')==8, 'expected eight badges'; urls=re.findall(r'https://github-readme-stats\.vercel\.app/api\?[^\s\"<>]+',s); assert len(urls)==2 and all('locale=ru' in u for u in urls), f'expected two stats URLs with locale=ru: {urls}'; assert '<picture>' in s and '</picture>' in s; assert 'Статистика GitHub / GitHub stats' in s; assert 'Спасибо, что заглянули · Thanks for stopping by' in s; assert 'assets/banner.png' in s; assert 'Атмосферная ночная городская сцена' in s and 'Atmospheric nighttime city scene' in s; print('README invariants: PASS (4 headings, 8 badges, 2 locale=ru stats URLs, bilingual alt text, footer)')"
```

Expected: `README invariants: PASS (4 headings, 8 badges, 2 locale=ru stats URLs, bilingual alt text, footer)` and exit code 0.

- [ ] **Step 2: Confirm the social preview stayed byte-identical**

Run:

```powershell
(Get-FileHash assets/social-preview.png -Algorithm SHA256).Hash
```

Expected: `E290E44D3BE4D45CDDF1912A2A80A8379C38378E405A9E804B005ED7AC81B713`, exactly matching Task 1.

- [ ] **Step 3: Review the rendered README at desktop and narrow widths in both themes**

Preview the updated README using GitHub-flavored Markdown at desktop and narrow viewport widths under both light and dark color schemes. Confirm the banner scales without layout breakage; headings remain ordered and legible; badges wrap without clipping; stats render and preserve `locale=ru`; bilingual prose remains readable; and no styling beyond the existing Markdown/image/badge markup was added. Verify `assets/banner.png` resolves in the repository preview. If GitHub displays the old image from cache despite the committed path's new bytes, verify the local asset directly and allow cache refresh; do not rename the asset path.

- [ ] **Step 4: Review final scope and diff**

Run:

```powershell
git status --short; git diff --check; git diff -- README.md; git diff --stat; git diff -- assets/social-preview.png
```

Expected: `git diff --check` produces no output and exits 0; only `README.md` and `assets/banner.png` are product changes; social-preview diff is empty. Image binary diffs may not display as text, so confirm the banner with `git status --short` and the dimension/visual checks above. The approved spec file may already be untracked in the working tree; do not stage or alter it as part of this feature. Confirm no code, configuration, metadata, or other asset changes were made.
