# 🌮 Butter Chicken Chalupa Countdown

An unofficial fan page counting down to the debut of the **Butter Chicken Chalupa** on **December 10, 2026**. When the clock hits zero, confetti fires.

**Live site:** https://bejewelled-treacle-f0206b.netlify.app

## Why this exists

Butter chicken in a chalupa shell is worth a countdown clock and some confetti. This site is just for fun.

## What it does

- **Counts down** in days, hours, minutes and seconds to midnight on December 10, in each visitor's local time zone.
- **Fires confetti** in Taco Bell purple, magenta, pink, orange and yellow when the countdown hits zero.
- **Fires confetti on every visit after launch.**
- **Has a 🎉 Celebrate button** that fires confetti whenever you click it, before or after launch.
- **Takes its look from tacobell.com:** deep purple, magenta accents, a black top bar, bold condensed uppercase headings and rounded buttons.

## Try the launched state early

Add `?live` to the URL to preview the post-launch page with confetti:

https://bejewelled-treacle-f0206b.netlify.app/?live

## How it's built

It's a single static page with no framework and no build step:

| File | What it is |
| --- | --- |
| `index.html` | The whole page: markup, CSS and a little JavaScript |
| `images/` | The Butter Chicken Chalupa product photo |
| `netlify.toml` | Netlify config: publishes the folder as-is |

The confetti is a small hand-written canvas animation with no libraries. It doesn't run for visitors whose device is set to reduce motion.

## Run it locally

```sh
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

```sh
npx netlify-cli deploy --prod --dir .
```

## Disclaimer

This is an unofficial fan project. It is not affiliated with, endorsed by or sponsored by Taco Bell. The product photo is © Taco Bell. Availability and launch timing may vary by location.
