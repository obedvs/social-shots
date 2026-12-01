# /social-shots

Turn your mobile app (Expo / React Native first) into a ready-to-post set of social media
images: real screenshots in phone mockups, on-brand headlines, and captions. In one
language, several languages, or bilingual with translation subtitles. Like
[/brag](https://github.com/latent-spaces/brag), but for images.

![preview](examples/preview.jpg)

## Install

### Claude Code (plugin)

```
/plugin install social-shots --marketplace obedvs/social-shots
```

Or in two steps (any Claude Code version with plugins):

```
/plugin marketplace add obedvs/social-shots
/plugin install social-shots@social-shots
```

Update later with `/plugin marketplace update social-shots`. As a plugin the skill runs
as `/social-shots:social-shots`; you can also just ask for "social images for my app".

### Any agent (Claude Code, Cursor, Codex, Gemini CLI, opencode…)

Use the open-source [skills CLI](https://github.com/vercel-labs/skills) and give it this
repository's URL, `https://github.com/obedvs/social-shots`. Its README has the install
command and the options for installing into one project or globally.

Installing into a project (its `.claude/skills/social-shots/` folder) and committing it is
the way to use the skill in cloud sessions too (e.g. Claude Code on the web): it travels
with the repo, so any session that opens the project has it.

### Manual

Copy this repository into your agent's skills folder, for example
`.claude/skills/social-shots/` inside your project. The skill installs its npm
dependencies the first time it runs. Requires Node 18+.

## Use

From your app's root, ask your agent:

```
/social-shots
/social-shots --tone "indie hacker build in public" --lang es --formats x,ig-portrait,story
/social-shots --multi es,en          # one set per language: out/es/, out/en/
/social-shots --bilingual es,en      # Spanish headline + English subtitle: out/es+en/
```

You'll get `social-shots/` in your project with the images in `out/`, the plan in
`shots.json`, and captions for each language. Re-run it any time; edit `shots.json` and
re-render to tweak copy or colors.

## Languages

| mode | output | text |
|------|--------|------|
| `single` | `out/*.png` | one language |
| `multi` | `out/<lang>/*.png` | same set, one folder per language |
| `bilingual` | `out/es+en/*.png` | primary headline + translation as a subtitle line |

Any text field can be a string or `{ "es": "...", "en": "..." }`. Screenshot paths may use
`{lang}` (`screens/{lang}/1.png`) and fall back to the primary language or `screens/1.png`.

## Templates and formats

Templates: `hero` (1 phone), `duo` (2 tilted phones), `trio` (3 phones), `statement` (icon + text).

| format | size | use |
|--------|------|-----|
| `x` | 1200×675 | X / Bluesky / Threads |
| `linkedin` | 1200×627 | LinkedIn |
| `og` | 1200×630 | link preview (`og:image`) |
| `ig-square` | 1080×1080 | Instagram / Facebook feed |
| `ig-portrait` | 1080×1350 | Instagram feed (4:5) |
| `story` | 1080×1920 | Stories, Reels / TikTok cover |
| `ph` | 1270×760 | Product Hunt gallery |

See [SKILL.md](SKILL.md) for the full `shots.json` schema.

## Render manually

After installing the dependencies from `package-lock.json`:

```bash
npm run render -- examples/shots.json --out out
npm run render -- examples/shots.json --mode bilingual --langs es,en --out out
```

## How it works

TypeScript + [Satori](https://github.com/vercel/satori) (layout → SVG) +
[resvg](https://github.com/yisibl/resvg-js) (SVG → PNG). No API keys, no network at render
time, fully deterministic: the agent writes copy and colors into `shots.json` and iterates.

## What this plugin runs

Everything runs locally on your machine. Nothing is sent anywhere, and the plugin never
reads tokens, keys or other credentials.

- **Rendering**: `scripts/render.ts` reads files from your project
  (`social-shots/shots.json`, your screenshots, app icon and fonts) and writes PNGs to
  `social-shots/out/`. It makes no network requests, collects no telemetry and needs no
  API keys.
- **Dependencies**: the npm packages pinned in `package-lock.json` (`satori`,
  `@resvg/resvg-js`, `@fontsource/inter`, `image-size`, `tsx`) are installed from the npm
  registry, by Claude Code when the plugin is installed or by the skill on first use.
- **Screenshots (optional, only when you ask)**: the skill can capture screens from a
  simulator or emulator that you already have running, with `xcrun simctl` (iOS), `adb`
  (Android) or Maestro, and open app screens by deep link with `uri-scheme` 2.3.2.
- **Reading your project**: to write copy and choose colors, the agent reads files such
  as `app.json`, theme files, screens and locale files. It doesn't change your app's code.
- **Images and fonts**: the PNG, JPEG and SVG files in this repository are example
  screenshots, the plugin icon and the README preview. The renderer only reads image and
  font files as data to draw them; it never executes them.
- **Evals**: the `evals/` folder holds test cases for measuring the skill's output. They
  aren't used when the skill runs.

## License

MIT
