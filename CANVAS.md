# CANVAS.md — Brnos Aires Generator

The product canvas of the Brnos Aires Generator, in lean canvas form. The product manager owns this file. Every change goes through a pull request. Read this file and [ROADMAP.md](ROADMAP.md) before a product decision.

## Problem

1. A poster or a social post for a Brnos Aires event takes hours of manual work in a design tool.
2. Manual graphics drift from the Brnos Aires typeface. Each poster looks a little different.
3. The same event needs many formats: print poster, Instagram, Facebook, the website. Each format is a new manual layout.

## Existing alternatives

- Manual layout in InDesign, Illustrator or Figma. Each format needs its own layout.
- Template tools such as Canva. Their shapes do not come from the typeface.

## Customer segments

- The author of the typeface. He is the only user today.
- The organisers of Brnos Aires events. They need posters and posts for the marathon, the milongas and the series.
- The build of brnosaires.com. It can generate event previews, backgrounds and decorations. This use is a goal, not a feature yet.

## Unique value proposition

Graphics made from the same shapes as the Brnos Aires typeface, on a grid, in every format. The same settings and the same seed give the same picture every time.

## Solution

- A core in JavaScript with zero dependencies. It computes the shapes as parametric geometry.
- A browser UI at https://generator.brnosaires.com for a person.
- A command-line interface for an agent and for the website build.
- Templates: Schedule Poster, Instagram square, Facebook post.
- Media presets for print and social formats, with bleed and crop marks for print.

## Channels

- The web UI at https://generator.brnosaires.com.
- The posters and posts themselves, at events and on social networks.

## Key metrics

- Time to make one event poster. Not measured yet. Open item.
- Number of event graphics made with the generator. Not measured yet. Open item.

## Cost structure

GitHub Pages and GitHub Actions cost nothing. The main cost is the time of the author and of the agents.

## Revenue streams

None. The generator supports the Brnos Aires events. The events earn the money.

## Unfair advantage

The generator owns the geometry of the Brnos Aires typeface. Nobody else has these shapes.

## Risks

- One user and one author. The documents in the repository reduce this risk: `AGENTS.md`, `ARCHITECTURE.md`, `docs/GENERATOR.md`.
- The website build does not use the generator yet. The value for the website is a plan, not a fact.

## Open questions

1. Who uses the generator besides the author, and when?
2. Does the website build generate event previews with the generator?
