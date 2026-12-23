# Fjordwide — Website & interactive demo

**Fill your ultrawide display without stretching the picture.**

[Try the interactive demo](https://tbsolli.github.io/fjordwide/) · [Add to Chrome](https://chromewebstore.google.com/detail/fjordwide-ultrawide-for-y/cdjlmcpjjpecnjgpfeknbcgaohplaole) · [Privacy notice](https://tbsolli.github.io/fjordwide/privacy.html) · [All projects](https://tbsolli.github.io/)

Install directly from the [Chrome Web Store](https://chromewebstore.google.com/detail/fjordwide-ultrawide-for-y/cdjlmcpjjpecnjgpfeknbcgaohplaole), or [install from source](https://github.com/tbsolli/fjordwide-extension#install-from-source) for development.

This repository hosts the public website for Fjordwide, a Chrome extension for fullscreen YouTube playback. Compare original framing with Auto, then experiment with custom zoom and vertical offset in the demo.

![Norwegian fjord at sunset](fjord.png)

## Repositories

| Repository | Purpose |
| --- | --- |
| [fjordwide](https://github.com/tbsolli/fjordwide) | Website, interactive framing demo and privacy notice |
| [fjordwide-extension](https://github.com/tbsolli/fjordwide-extension) | Extension source, installation instructions, changelog and license |

## Run the website locally

```sh
python3 -m http.server 8000
```

Open http://localhost:8000/. The website uses static HTML, CSS and JavaScript and has no build step.

Fjordwide is independent and unaffiliated with YouTube or Google.
