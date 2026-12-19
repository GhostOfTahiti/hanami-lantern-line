# Hanami: The Lantern Line

Ride the express from Hanami’s cherry-lined streets through a mountain gorge. As the valley opens up, the skyline of Aoi Bay comes into view. The whole trip takes about 40 seconds, with no cuts or loading screens.

**Two cities · 34 viewpoints · One offline HTML file**

## Screenshots

[![Hanami at dusk: the pagoda behind a canopy of cherry blossoms, with Mount Fuji in the distance](./docs/images/lantern-line-dusk.png)](./docs/images/lantern-line-dusk.png)

| Aoi Bay | Festival night |
| --- | --- |
| [![Aoi Bay skyline and the railway across the waterfront](./docs/images/aoi-bay.png)](./docs/images/aoi-bay.png) | [![Fireworks and floating lanterns over Hanami’s harbor](./docs/images/festival-night.png)](./docs/images/festival-night.png) |

## Open the city

1. Open [`index.html`](./index.html) on GitHub and click **Download raw file**.
2. Open the downloaded file in Chrome with WebGL 2 enabled.
3. Select **Express** to start the ride.

The file includes the renderer and all scene assets. No installation, local server, or internet connection is needed after download.

## Explore

| Choose | What to look for |
| --- | --- |
| **Atlas → Entire route** | Both cities and the rail line threading through the gorge. |
| **Garden** | The five-tier pagoda above the cherry canopy. Switch from day to dusk to see the lanterns light up. |
| **Festival** | The waterfront at night. |

Drag to orbit, right-drag to pan, and scroll to zoom. Double-click a spot to move closer.

## Under the hood

The default world contains **1,542,340 voxels**. Hanami spans 420 × 420 blocks across 16 quarters, with all 719,787 voxels from the original *Hanami City* scene preserved in place.

The Three.js renderer supports merged and instanced geometry, 4× MSAA on compatible hardware, ACES filmic tone mapping, and sRGB output. Save a PNG of the current view or export the 3D scene as Three.js JSON. The full JSON export is about **89 MB** and can be opened with `THREE.ObjectLoader`.

## Credits

Built on the original *Hanami City — Sakura Pagoda Garden* scene. The railway and festival drew inspiration from the [Kurobe Gorge Railway](https://www.kurotetu.co.jp/en/route_guide/) and [Nagaoka Fireworks Festival](https://nagaokamatsuri.com/).

The bundled Three.js library and add-ons retain their MIT license notice in `index.html`.
