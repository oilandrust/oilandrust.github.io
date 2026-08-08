# @overlii — oilandrust.github.io

Personal LeFolio site using the **treasure** template. Runtime is [`@lefolio/engine`](https://www.npmjs.com/package/@lefolio/engine).

## Setup

```bash
npm install
npm run dev
```

Site: [https://oilandrust.github.io/](https://oilandrust.github.io/) (`basePath: ""`).

## How it works

```text
oilandrust.github.io/
├── Content/              # vault (config.yaml + markdown + assets)
├── package.json          # depends on @lefolio/engine
└── .github/workflows/    # GitHub Pages → out/
```

`npm run dev` / `npm run build` call the `lefolio` CLI from the engine package.

### Engine version

```json
"@lefolio/engine": "^0.1.3"
```

Local engine checkout: `"@lefolio/engine": "file:../lefolio.md"` then `npm install`.

## Content

| Path | Role |
|------|------|
| `Content/Home.md` | Home (handle shown by template) |
| `Content/About.md` | About — linked from right-aligned nav |
| `Content/Interests/Software/` | Interest card (+ `image.jpg`) |
| `Content/Interests/Music/` | Interest card (+ `image.jpg`) |
| `Content/Interests/Transformation/` | Interest card (+ `image.jpg`) |

## Template

```yaml
template: treasure
theme:
  preset: pearl
  mode: light
```

## Scripts

| Command | Description |
|---------|-------------|
| `npm run sync` | Scan content, write manifest |
| `npm run dev` | Sync + watch + Next.js dev server |
| `npm run build` | Sync + static export → `./out/` |
