![Preview](assets/preview.png)

![Banner](assets/banner.jpg)

# The Furnishing Verdict

**Live:** https://thebullbrew.github.io/furnishing-verdict/

Furnish it, go mid-term, or stay bare? A landlord judge that prices all three roads honestly over your hold.

## What it does

- Compares bare rent vs furnished long-term vs mid-term (30+ day) on rent actually collected — each path minus its own vacancy days
- Prices the full furniture bill: upfront + setup + annual refresh/breakage + extra insurance, credited back salvage value at the end
- Prices the hidden mid-term bleed: gaps between stays and far higher cleaning/turnover
- Seals: **FURNISH IT / GO MID-TERM / STAY BARE / CLOSE CALL**
- Break-even long-term premium solver (binary search), furniture payback in months, money-anatomy bar, premium sensitivity sweep, 4 presets, saveable cases, copy summary

## The method

Every path collects rent for the same years, minus its own vacancy. Furnished paths pay the furniture bill once, refresh every year, extra cleaning and turnover, and extra insurance — then get credited salvage. The break-even premium is the monthly premium that makes furnishing exactly pay for itself; if your market won't pay it, the furniture is a hobby, not an investment.

## Design

Dark aesthetic variation 17 — Midnight Cartographer: navy-black `#0A0E18`, map-gold `#C8A951`, chart-line slate, compass ✦ motifs and cartographic hairlines.

## Run it

Open `docs/index.html` in any browser, or visit the live link above. Everything is client-side; cases save to localStorage. PWA shell included for offline use.
