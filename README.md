# @ovelii — oilandrust.github.io

Personal LeFolio site using the **treasure** template.

## Setup

```bash
npm install
npm run sync-content
npm run dev
```

Site URL: [https://oilandrust.github.io/](https://oilandrust.github.io/) (`basePath: ""`).

## Content

| Path | Role |
|------|------|
| `Content/Home.md` | Home (handle shown by template) |
| `Content/About.md` | About — linked from right-aligned nav |
| `Content/Interests/Software/` | Interest card (+ `image.jpg`) |
| `Content/Interests/Music/` | Interest card (+ `image.jpg`) |
| `Content/Interests/Transformation/` | Interest card (+ `image.jpg`) |

Home layout: Software + Music on the first row; Transformation centered on the second.

Drop your photos as `image.jpg` (or change `thumbnail:` in each interest note).

## Template

`template: treasure` — white background, black type (`pearl-light`).
