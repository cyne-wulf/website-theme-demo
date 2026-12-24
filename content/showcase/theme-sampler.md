---
title: Field Guide to the Night Sky
description: A sample article that puts every heading level, text style, callout, and image embed on one themed page.
tags:
  - demo
  - theme
  - images
---

A clear night, a warm coat, and twenty minutes of patience are all you need. This sample article is written like a **real note** so the theme can be judged in context: _italics_, **_bold italics_**, ==highlights==, ~~strikethrough~~, `inline code`, [external links](https://quartz.jzhao.xyz/), and [[showcase/markdown-playground|internal links]] all appear in running text.

![[night-sky.png|An observatory on a ridge beneath the Milky Way at dusk]]
_A full-width PNG with a caption. Illustration made for this demo._

# Before You Go Out

Your eyes are the first instrument. They need **20 to 30 minutes** in the dark to reach full sensitivity, and one glance at a white screen starts the clock again.[^adaptation]

> The sky rewards the people who wait for it.
>
> > Nested quotes keep their own frame, so a **reply** still reads as a reply.

## Pack a Small Kit

- [x] Red flashlight
- [x] Star chart, printed
- [ ] Binoculars, `7x50` or `10x50`
- [ ] Thermos of something hot

### Choose a Site

1. Get away from direct lights.
2. Look for an open southern horizon.
   - A field beats a forest clearing.
   - A hill beats a field.
3. Check the Moon before you check the weather.

#### Read the Moon

A full Moon washes out faint stars, so plan around the **new Moon**.

![The eight phases of the Moon, from new to waning crescent](moon-phases.svg)
_A wide SVG using standard Markdown image syntax._

##### Moonlight and Contrast

The ground is easier to see under a bright Moon, but the Milky Way is not.

###### A Note on Timing

Moonrise shifts later by roughly 50 minutes each day.

---

# Finding Your Way

## Start With the Big Dipper

![[big-dipper.svg|Star chart of the Big Dipper with its seven stars labelled|420]]
_The same embed syntax, resized to 420 pixels wide._

Follow the line from **Merak** through **Dubhe** for about five times the distance between them. The next bright star is _Polaris_, and it marks north.

> [!tip] Look slightly to one side
> Averted vision puts faint light on the most sensitive part of your retina.

> [!warning] Never point optics at the Sun
> Binoculars and telescopes need a certified solar filter for **any** daytime use.

> [!example] Images work inside callouts
> ![[big-dipper.svg|A small star chart inside a callout|240]]

> [!success]- Collapsed by default
> This callout opens when you click it.

## Compare Brightness

| Object  | Magnitude | Visible from a city? |
| :------ | --------: | :------------------: |
| Sirius  |     -1.46 |         Yes          |
| Vega    |      0.03 |         Yes          |
| Polaris |      1.98 |       Usually        |
| Uranus  |       5.7 |          No          |

Lower numbers are brighter. The ratio between two objects is $F_1 / F_2 = 10^{0.4(m_2 - m_1)}$, which comes from:

$$
m_1 - m_2 = -2.5 \log_{10}\left(\frac{F_1}{F_2}\right)
$$

```ts title="brightness.ts" {2}
export function brightnessRatio(m1: number, m2: number): number {
  return 10 ** (0.4 * (m2 - m1))
}

brightnessRatio(-1.46, 1.98) // Sirius looks about 24 times brighter than Polaris
```

## Plan the Evening

```mermaid
flowchart LR
    A["Check Moon"] --> B{"Dark enough?"}
    B -->|Yes| C["Adapt eyes"]
    B -->|No| D["Try another night"]
    C --> E["Find Polaris"]
```

<details>
  <summary>Keyboard shortcut for this site</summary>
  <p>Press <kbd>Ctrl</kbd> + <kbd>K</kbd> to search every note.</p>
</details>

An embedded block from another note keeps its own frame:

![[showcase/markdown-playground#^playground-block]]

[^adaptation]: Red light affects night vision far less than white light, which is why the kit includes a red flashlight.
