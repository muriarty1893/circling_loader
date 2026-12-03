# Circling Text Loader

[![License: MIT](https://img.shields.io/badge/license-MIT-2e7d4f.svg)](LICENSE)
![three.js r128](https://img.shields.io/badge/three.js-r128-000000?logo=threedotjs)
![No build step](https://img.shields.io/badge/build-none-555)

A page loader made of two rings of text spinning around an invisible sphere, built with three.js. It shows a
percentage counter while the page loads, then fades out. It is the loader on
[my portfolio](https://github.com/muriarty1893/personal-portfolio).

<p align="center">
  <img src="./screenshot.png" alt="Two rings of text circling in 3D above a loading percentage" width="720">
</p>

## Try it

It's a single HTML file with no build step. Serve the folder and open `demo.html`:

```bash
git clone https://github.com/muriarty1893/circling_loader.git
cd circling_loader
python3 -m http.server 8000   # then open http://localhost:8000/demo.html
```

## Customise

Everything is set in the `CONFIG` object at the top of the script in `demo.html`:

| Setting | What it does |
|---|---|
| `globe1Text`, `globe2Text` | the words on the outer and inner ring |
| `globe1Font`, `globe2Font`, `…Weight`, `…HeightScale` | the font of each ring (Google Fonts are loaded in the `<head>`) |
| `textColor`, `bgColor` | colours |
| `radius`, `tilt`, `parallax`, `globe1Speed`, `globe2Speed` | the shape and motion of the rings |
| `minDuration`, `fadeDuration`, `maxProgressBeforeLoad` | how long the loader stays and how it fades |
| `showOncePerSession` | show it only on the first page view of a browser session |

To use it on your own site, copy the `#loader` markup, the styles and the script into your page.

## Credits

Started from [ThreeBoilerplate](https://github.com/muriarty1893/ThreeBoilerplate), a fork of
[WaelYasmina/ThreeBoilerplate](https://github.com/WaelYasmina/ThreeBoilerplate). three.js is loaded from cdnjs.

## License

[MIT](LICENSE)
