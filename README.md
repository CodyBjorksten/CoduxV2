# Codux

A static one-page portfolio for Codux, a Discord community manager. HTML, CSS and vanilla JavaScript in one file. No build step, no dependencies.

- Live Discord status, avatar badge and "Listening to" card through [Lanyard](https://github.com/Phineas/lanyard) (WebSocket with REST fallback).
- Soft click sound on navigation and buttons (`click.ogg`, with `click.mp3` as the Safari fallback).
- Sections: About, Experience and Contact.

## Files

Keep every file in the **root** of the repository, next to `index.html`. File names are case sensitive.

```
index.html   kiwibot.webp   ordely.webp   sonarsy.webp   xenex.webp
click.ogg    click.mp3       favicon.svg    vercel.json   .gitignore     LICENSE   README.md
```

The Sypher Family page lives at `/sypher` (`sypher.html`, `sypher-banner.webp`, `sypher-crest.webp`).

## Deploy on Vercel

1. Push the files to a GitHub repository (upload the files, not a zip or a folder).
2. In Vercel choose **Add New > Project** and import the repository.
3. Set **Framework Preset** to `Other`, leave the build settings empty and click **Deploy**.
4. Add your domain under **Settings > Domains**.

## Troubleshooting

| Problem | Fix |
|---|---|
| `404: NOT_FOUND` | `index.html` is not in the repository root. |
| Banner or logos missing | An image is missing or its name does not match exactly. |
| No click sound | Upload both `click.ogg` and `click.mp3`. Browsers only play sound after a click. |
| Status or "Listening to" stays empty | Your Discord account must be in the Lanyard server: https://discord.gg/UrXF2cfJ7F |

## Editing

- **Discord ID:** `var ID='...'` at the top of the Lanyard script in `index.html`.
- **Click volume:** `s.volume=.5` in the last script (0 to 1).

## License

MIT. See `LICENSE`.
