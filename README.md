![Panopticon: finds small animals by noticing what is out of place](.github/banner.svg)

**Panopticon finds small animals in camera-trap photos.** It was built for cameras that look down into buckets along drift fences, where frogs, lizards, snakes and salamanders fall in. Nearly every photo is an empty bucket.

Its idea fits in one line:

> **Don't only ask "is there an animal?" Ask "what is different from how this place normally looks?"**

A frog a few dozen pixels wide in wet leaves is easy to miss. It is much harder to hide from a camera's own memory of those leaves.

## How it works

![Four steps: one camera's card, a first look by The Vector Sieve, a second look at what changed, and a short pile for a person](figures/journey.svg)

In every figure, **amber** is the first look, **blue** is the second look, and **green** is the animal.

[Step inside each part](docs/how-it-works.md): the six models, their copies, and how the scores come together.

## One real photo

![A photo ranked 320th of 328 after the first look, and 99th with the second look](figures/one-photo.jpg)

The frog is small and dark, and a moving streak of sunlight is far louder. The Vector Sieve put this photo near the bottom of the pile. The second look noticed a place that had changed, and moved the photo up.

This is one photo, picked to show the mechanism. It comes from a California dataset, not from the test cameras.

## What it measured

On 22 cameras held out from training (325,602 photos, 1,668 animal visits), with the rules fixed before the run:

- **Between 97.5% and 99.7% of visits found.** 1,663 of 1,668 visits (99.7%) are in the groups a person opens. For 1,626 of them (97.5%) the top photo alone holds the animal. The rest depend on what the person spots beside it.
- **About 8,000 openings out of 325,602 photos** reach about 99% of visits. Each opening shows a whole group, so about 1 empty photo in 10 still comes into view. Grouping saves openings, not looking.

Nine of the 22 cameras had also been used, on other memory cards, to choose how photos are grouped.

Visits found, old against new:

| Empties opened | The Vector Sieve (old) | The Vector Sieve, grouped | Double Take | Double Take, grouped |
|---|---|---|---|---|
| 1% | 91.5% | 95.8% | 95.0% | **98.1%** |
| 2% | 93.8% | 96.9% | 96.5% | **98.9%** |
| 5% | 96.0% | 97.7% | 98.4% | **99.4%** |
| 10% | 97.1% | 98.9% | 99.0% | **99.8%** |

Compare one by one with one by one, and grouped with grouped. A group counts as one thing opened but shows all its photos, and its visit counts as found even if the animal is only beside the top photo.

![Share of animal visits found by The Vector Sieve and Double Take, each one by one and grouped by minute](figures/results.svg)

The gain is largest for the animals that are hardest to see.

![Of 168 visits by small litter animals, The Vector Sieve found 121, Double Take 153, and Double Take grouped by minute 163, counting an animal anywhere in an opened group](figures/small-animals.svg)

[All the results, and the limits](docs/results.md)

## Credits

Built with DINOv3. Example photos: California Department of Fish and Wildlife, Cannabis and Sentinel Site Projects, via [LILA BC](https://lila.science/datasets/california-small-animals/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); boxes and colour added.
