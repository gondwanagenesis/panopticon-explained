![Panopticon: finds small animals by noticing what is out of place](.github/banner.svg)

**Panopticon finds small animals in camera-trap photos.** It was built for cameras that look down into buckets along drift fences, where frogs, lizards, snakes and salamanders fall in, and where nearly every photo is an empty bucket.

Its idea fits in one line:

> **Don't only ask "is there an animal?" Ask "what is different from how this place normally looks?"**

A frog a few dozen pixels wide in wet leaves is easy to miss. It is much harder to hide from a camera's own memory of those leaves.

## What it measured

On 22 cameras held out from training (325,602 photos, 1,668 animal visits), with the rules fixed before the run:

- **1,663 of 1,668 animal visits found (99.7%).**
- To find about 99% of visits, a person opens **about 8,000 photos out of 325,602**, each with its neighbours beside it.

Visits found of 1,668, when all three open the same share of the empty photos:

| Empty photos opened | The Vector Sieve (old) | Double Take | Double Take, grouped by minute |
|---|---|---|---|
| 2% | 93.8% | 96.5% | **98.9%** |
| 5% | 96.0% | 98.4% | **99.4%** |
| 8.8% | 96.9% | 99.0% | **99.7%** |

![Animal visits missed, three versions compared](figures/results.svg)

[All the results, and the limits](docs/results.md)

## How it works

![The whole flow, from a card of photos to a person](figures/flow.svg)

1. **The Vector Sieve.** This is the old way, and still the first step: small readers of our own give each photo a score.
2. **A memory of the place.** Every spot is compared with the same spot in the camera's other photos.
3. **A close look.** The strangest spots are enlarged beside how they looked another time.
4. **A short pile.** Photos are ranked, those taken within a minute are grouped with the likeliest on top, and the pile re-sorts as a person answers.

[How each part works](docs/how-it-works.md)

## One photo, followed through

![A frog that The Vector Sieve ranked near the bottom](figures/example.jpg)

The frog is small and dark, and a moving streak of sunlight is far louder. The Vector Sieve put this photo near the bottom of the pile. The memory noticed a spot that had changed, and the close look moved the photo up.

This is one photo, picked to show the mechanism. It comes from a public dataset from California, not from the test cameras.

## What is here

Built with DINOv3. Example photos: California Department of Fish and Wildlife, Cannabis and Sentinel Site Projects, via [LILA BC](https://lila.science/datasets/california-small-animals/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); boxes and colour added.
