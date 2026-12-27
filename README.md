# Aurora Signal | Product Case Study & Architecture

<p>
  <img src="https://hollowfieldco.com/aurora-signal/assets/icon.png" alt="Aurora Signal icon" width="72" align="left" hspace="14" />
  <strong>Whether the northern lights are worth going outside for tonight, where you actually are. Combines NOAA planetary K-index, local cloud cover, bundled light-pollution data, and moonlight into one honest visibility score.</strong><br/>
  <a href="https://hollowfieldco.com/aurora-signal/">Product Page</a> ·
  <a href="https://apps.apple.com/app/id6805233217">Download on the App Store</a> ·
  <a href="https://hollowfieldco.com/about/">Built by Guillermo Gonzalez Jimenez</a>
</p>

<br clear="left"/>

> **Note:** Source code for Aurora Signal is private. This repository outlines the product problem, multi-signal scoring model, and privacy-first on-device architecture.

---

### Screenshots

| Tonight's Signal | Nearby Dark-Sky Spots | Live Aurora Map |
|---|---|---|
| <img src="https://hollowfieldco.com/aurora-signal/assets/now.jpg" width="190" alt="Tonight's Signal"/> | <img src="https://hollowfieldco.com/aurora-signal/assets/nearby-spots.jpg" width="190" alt="Nearby Spots"/> | <img src="https://hollowfieldco.com/aurora-signal/assets/map.jpg" width="190" alt="Live Map"/> |

---

### Product Problem

Most aurora apps alert users based purely on geomagnetic Kp spikes, waking people up at midnight when their local sky is 100% overcast or washed out by city light pollution and a full moon.

**Product goal:** Synthesize four separate dashboards into one actionable go/no-go visibility score, plus nearby clearer and darker viewing spots within driving distance.

---

### On-Device Scoring Architecture

```mermaid
flowchart LR
    A["NOAA Geomagnetic Kp & Oval"] --> E["On-Device Visibility Scoring Model"]
    B["Open-Meteo Local Cloud Cover"] --> E
    C["Bundled Bortle Light-Pollution Raster"] --> E
    D["Local Solar/Lunar Ephemeris"] --> E
    E --> F["Single Visibility Score, Nearby Spots, Widget & Local Alerts"]
```

---

### Key Product Decisions

- **Radical Privacy Architecture:** Only two network calls in the entire app (NOAA and Open-Meteo). The light-pollution raster is bundled on-device and all notifications are evaluated locally with zero push-token servers.
- **Actionable Fallback:** When the user's current location is overcast or bright, *Nearby Spots* automatically ranks darker, clearer horizons nearby.

---

[Explore Aurora Signal](https://hollowfieldco.com/aurora-signal/) · [Guillermo's AI PM Profile](https://hollowfieldco.com/about/)
