# 🌍 HOMO CONTRADICTUS

> *A definitive scientific report on the species that knows better and does worse.*

An interactive 3D globe that exposes humanity's greatest talent: contradicting itself at scale, with confidence, across all nations, simultaneously.

No backend. No framework. No excuses. Just a single HTML file and 7.9 billion people caught in the act.

---

## What Is This

A rotating globe of human shame. Drag it. Hover the glowing dots. Watch a nation's deepest contradiction surface. Click to permanently mark it as *exposed*.

32 countries. 32 contradictions. One species.

**Features:**
- Handbuilt 3D globe renderer — pure Canvas 2D, no WebGL, no Three.js, no mercy
- 32 geolocated contradiction points with hover tooltips
- Live stupidity ticker scrolling across the bottom at all times
- Collective IQ meter that drifts downward (directionally accurate)
- Glitch-animated title because the subject matter demands it
- Click-to-expose system that tracks how many nations you've indicted
- Auto-rotation, drag to spin, touch support
- CRT scanline overlay, grain texture, blood-red atmosphere glow
- Zero dependencies. Zero npm install. Zero suffering (yours, not humanity's)

---

## Usage

```bash
git clone https://github.com/yourusername/homo-contradictus
cd homo-contradictus
open index.html   # that's it. seriously.
```

Or just drag `index.html` into a browser. Works offline. The contradictions are timeless.

---

## Controls

| Action | Result |
|---|---|
| **Drag** | Spin the globe of shame |
| **Hover a dot** | Expose a nation's contradiction |
| **Click a dot** | Mark it permanently. It turns red. |
| **Stare at the ticker** | Question all of your choices |

---

## Selected Highlights

| Country | The Contradiction |
|---|---|
| 🇺🇸 United States | Invented the internet. Also invented anti-vaxxers. |
| 🇬🇧 United Kingdom | Left the EU to reclaim sovereignty. Now needs EU permission for most things. |
| 🇯🇵 Japan | Uses fax machines in 2024. Robotics superpower. |
| 🇳🇴 Norway | World's largest sovereign wealth fund built on oil revenue. Biggest ESG investor. Does not see the irony. |
| 🇫🇮 Finland | Best education system. No homework. Teachers paid like doctors. Rest of world: continues ignoring this data. |
| 🇶🇦 Qatar | Hosted a football World Cup. Banned alcohol. At a football World Cup. |
| 🇨🇭 Switzerland | Famously neutral. Also the world's largest offshore wealth hiding location. Coincidence. |

*...and 25 more where those came from.*

---

## Tech Stack

| Thing | Detail |
|---|---|
| Renderer | HTML5 Canvas 2D |
| Dependencies | 0 |
| Frameworks | 0 |
| Build step | Lol |
| Bundle size | ~12KB |
| Nations roasted | 32 |
| Collective IQ | ~68 (drifting) |

The entire globe — rotation math, projection, wireframe, point rendering, tooltip system — is hand-rolled in vanilla JS. The 3D is fake in the most honest way possible: two rotation matrices and some trig. Like all great illusions.

---

## Adding Contradictions

Each data point lives in the `CONTRADICTIONS` array:

```js
{
  lat: 60.1,
  lon: 24.9,
  country: "Finland",
  short: "Silent Excellence",
  contradiction: "Best education system. No homework. Teachers paid like doctors. Still ranked happiest. Rest of world: continues ignoring this data.",
  tag: "REFUSED EVIDENCE"
}
```

Add a country, give it coordinates, write the contradiction, tag the failure mode. That's the whole API.

---

## Contributing

Found a contradiction we missed? There are approximately 195 countries and an infinite supply of material.

Open a PR. Include:
- Country name and coordinates
- The contradiction (be specific, be brutal, be accurate)
- A tag (e.g. `IRONY OVERDOSE`, `COGNITIVE DISSONANCE`, `SELECTIVE MEMORY`)

We will not be adding anything that punches down. We're laughing at power structures, not people.

---

## License

MIT. Do whatever you want. Humanity already does.

---

*Built with spite, affection, and a deep belief that the first step to being less stupid is admitting we are.*
