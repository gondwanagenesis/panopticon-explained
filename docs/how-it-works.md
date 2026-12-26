# How Panopticon works

[Front page](../README.md) · [Results and limits](results.md)

**On this page:** [Turning photos into points](#turning-photos-into-points) · [First look](#first-look-the-vector-sieve-the-old-way) · [Second look](#second-look-double-take) · [The pile](#the-pile-a-person-sees) · [Model sizes](#how-big-the-models-are)

In every figure, **amber** is the first look, **blue** is the second look, and **green** is the animal. A filled circle is one trained copy of a model.

## Turning photos into points

The eyes are **DINOv3**, Meta's vision model. It learned from 1.7 billion photos with no labels, and we do not change it.

It cuts a photo into small squares and turns each one into a vector: a list of 1,024 numbers. Think of each vector as an arrow. Squares that look alike point the same way. A square holding something new points somewhere else.

![The angle between a place in this photo and the same place at other times measures how strange it is](../figures/strange.svg)

So the camera's own history is the reference. The memory does not need to be taught what each animal looks like.

Sunlight, shadows and night also move the arrows. That is why day and night photos are compared apart, and why a trained judge has the last word on whether a change is an animal.

## First look: The Vector Sieve (the old way)

Six small models read every photo and give it a first score. Used on its own, this is the old way.

![Six models, three copies of each, and the averages that lead to one Sieve score](../figures/vector-sieve.svg)

**Why three copies?** Each copy has the same design but starts training from different random values. One training run can pick up quirks by chance. Averaging three is steadier.

<details>
<summary><b>What each model looks at</b></summary>

| Model | What it looks at | Parameters in each copy |
|---|---|---|
| **Whole-photo reader** | one summary of the entire picture | 2,049 |
| **Patch reader** | 64 regions and windows of them; keeps the three most animal-like, so one small animal in a corner is enough | 262,780 |
| **Time reader** | the photo with up to four frames before and after it: leaves stay, animals arrive and leave | 528,129 |
| **Background reader A** | each region with the camera's usual view taken out | 262,402 |
| **Background reader B** | the same question, judged from the whole picture | 131,330 |
| **Background reader C** | the same question, a third way | 262,402 |

</details>

## Second look: Double Take

The second look asks what is out of place for this one camera.

![Compare every place with its past, cut out the 4 strangest places, and let three copies of a judge score them](../figures/second-look.svg)

- **Compare.** The photo is divided into 3,200 places. Each is compared with the same place, and its near surroundings, in up to 64 other photos taken at least ten minutes away. A place that matches something seen before is familiar. A place that matches nothing stands out. Nothing is trained here.
- **Cut out.** The four places that stand out most are enlarged, each beside the same place at another time.
- **Judge.** DINOv3 reads both pictures of each pair, and the close-look judge scores the difference.

[See this happen on a real photo](../README.md#one-real-photo)

## The pile a person sees

![Add the two looks, group by minute, open the top photo, and choose how much to look at](../figures/pile.svg)

- **Grouped by minute.** The likeliest photo is on top. The person opens that one and can see the rest beside it.
- **Re-sorting.** After every ten answers the pile sorts itself again. A confirmed animal lifts its neighbours in time, and an empty photo lowers its look-alikes.
- **One slider.** As it moves, it shows the estimated animal visits on the card, the visits likely to be missed, blank photos per animal, and how much there is to look at.

The estimates come from two very small curves of 2 parameters each, one for a photo and one for a visit. They turn a score into a chance. On the test cameras the visit estimate for a card was typically about 9% off. The curves were fitted on those same cameras, so expect more error at new places.

## How big the models are

A model's size is its number of **parameters**: the adjustable values inside it that training sets. They are not neurons.

![DINOv3 has about 300 million parameters. Our 21 networks have about 7.5 million in all](../figures/parameters.svg)

There are seven models of ours, six in the first look and one in the second. Three copies of each makes 21 networks.

## Where it came from

The first step was to ask whether the whole approach was right. Twelve AI planners, Claude and GPT Astra, each got the problem alone, with no sight of one another's work. All twelve started from the same principle: compare each photo with its own place. When a later result looked too good, the AIs traced it to a leak and struck it out.
