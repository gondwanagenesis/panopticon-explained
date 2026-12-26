![Panopticon: finds small animals by noticing what is out of place](.github/banner.svg)

**Panopticon finds small animals in camera-trap photos.** It was built for cameras that look down into buckets along drift fences, where frogs, lizards, snakes and salamanders fall in, and where nearly every photo is an empty bucket.

Its idea fits in one line:

> **Don't only ask "is there an animal?" Ask "what is different from how this place normally looks?"**

A frog a few dozen pixels wide in wet leaves is easy to miss. It is much harder to hide from a camera's own memory of those leaves.

## What it measured

On 22 cameras held out from training (325,602 photos, 1,668 animal visits), with the rules fixed before the run:

- **1,663 of 1,668 animal visits found (99.7%).**
- To find about 99% of visits, a person opens **about 8,000 photos out of 325,602**, each with its neighbours beside it.

![Animal visits missed, three versions compared](figures/results.svg)

[All the results, and the limits](docs/results.md)

## How it works

![The whole flow, from a card of photos to a person](figures/flow.svg)

1. **A first score.** Small readers of our own judge each photo.
2. **A memory of the place.** Every spot is compared with the same spot in the camera's other photos.
3. **A close look.** The strangest spots are enlarged beside how they looked another time.
4. **A short pile.** Photos are ranked, a minute of one animal folds into one strip, and the pile re-sorts as a person answers.

[How each part works](docs/how-it-works.md)

## One photo, followed through

![A frog that the first score ranked near the bottom](figures/example.jpg)

The frog is small and dark, and a moving streak of sunlight is far louder. The first score put this photo near the bottom of the pile. The memory noticed a spot that had changed, and the close look moved the photo up.

This is one photo, picked to show the mechanism. It comes from a public dataset from California, not from the test cameras.

## What is here

This is the explanation of Panopticon. The code, the trained models and the test photos are not public.

Built with DINOv3. Example photos: California Department of Fish and Wildlife, Cannabis and Sentinel Site Projects, via [LILA BC](https://lila.science/datasets/california-small-animals/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); boxes and colour added.
