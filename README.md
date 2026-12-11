# Earth 3D Explorer

**Orbit, walk and fly over a 3D globe in your browser. One HTML file, no API keys, works on desktop and mobile.**

### [▶ Open the live demo](https://mark-yuken.github.io/earth-3d-explorer/)

<a href="https://mark-yuken.github.io/earth-3d-explorer/"><img src="docs/demo.webp" alt="Flying over Taipei and Manhattan in Earth 3D Explorer" width="800"></a>

<sub>Shown in the optional Google photorealistic mode (needs a free Cesium ion token). The default open-data mode needs no keys at all.</sub>

[中文說明](#中文說明)

## Features

- **Three ways to move**: orbit like a map, walk at street level (WASD, Shift to run, Space to jump), or fly with altitude-aware speed.
- **Buildings everywhere**: footprints from OpenStreetMap and Overture Maps (including AI-detected buildings), extruded to their heights, on real terrain.
- **Two ground styles**: a clean "model" look with blocks, parks and rivers, or Sentinel-2 satellite imagery.
- **Search any place** (OpenStreetMap Nominatim) and **pin your own places**, saved in the browser.
- **Touch support**: on-screen joystick for walking and flying on phones and tablets.
- **Quality presets** from battery-saving to 60 fps with anti-aliasing. Nothing redraws while the view is still.
- **Optional Google Photorealistic 3D Tiles**: bring your own free Cesium ion token, stored only in your browser.
- **English and Chinese UI**, picked from your browser language (`?lang=en` or `?lang=zh` to override).

<img src="docs/screenshot.jpg" alt="Taipei in the default model style" width="809">

## Controls

| | Orbit | Walk | Fly |
|---|---|---|---|
| Keyboard | WASD pan, Q/E rotate, R/F tilt, Z/X zoom | WASD walk, arrows look, Shift run, Space jump | WASD move, E/Q up/down, arrows look, Shift boost |
| Trackpad / mouse | drag to pan, scroll to zoom, Ctrl + drag to rotate | click the view, then move to look (Esc releases) | same as walk |
| Touch | one finger pans, two fingers zoom / rotate / tilt | joystick + drag to look | joystick + ▲▼ |

Press **1 / 2 / 3** to switch modes and **H** to reset the view.

## Run it yourself

It is a single static file. Open `index.html` in Chrome or Safari, or serve the folder with any static server:

```bash
git clone https://github.com/mark-yuken/earth-3d-explorer.git
cd earth-3d-explorer
python3 -m http.server 8000   # then open http://localhost:8000
```

## Data and credits

- 3D engine: [CesiumJS](https://cesium.com/platform/cesiumjs/) (Apache 2.0)
- Buildings: [Overture Maps](https://overturemaps.org) (ODbL), including OpenStreetMap
- Ground, roads, parks, rivers: [OpenFreeMap](https://openfreemap.org) / © OpenMapTiles / © OpenStreetMap contributors
- Terrain: AWS Terrain Tiles (Mapzen; SRTM, GMTED2010, ETOPO1 – USGS, NOAA)
- Satellite imagery: Sentinel-2 cloudless by EOX IT Services GmbH (CC BY-NC-SA 4.0, **non-commercial use only**)
- Search: OpenStreetMap Nominatim

## License

The code is [MIT](LICENSE). The map data keeps its own licences listed above; in particular the satellite layer may not be used commercially.

---

## 中文說明

地球漫遊：一個在瀏覽器裡就能自由俯瞰、走路、飛行的 3D 地球地圖，電腦、手機、平板都能用，不用任何金鑰。

**[▶ 線上試玩](https://mark-yuken.github.io/earth-3d-explorer/)**

- 三種模式：俯瞰、走路（WASD、Shift 跑、空白鍵跳）、飛行（速度隨高度調整）。
- 全球建築：OpenStreetMap 與 Overture Maps（含 AI 辨識的建築輪廓）拉高成 3D，搭配真實地形。
- 地面樣式：模型風（街區、公園、河流）或 Sentinel-2 衛星照片。
- 地點搜尋、自訂標記（存在瀏覽器裡）、手機搖桿操作、三段畫質。
- 選用 Google 真實感 3D 圖磚（需自己的 Cesium ion token，只存在瀏覽器）。
- 介面依瀏覽器語言自動切換中英文，可用 `?lang=zh` 或 `?lang=en` 指定。

程式碼採 MIT 授權；地圖資料各有授權（見上方 Data and credits），衛星圖層僅限非商業用途。
