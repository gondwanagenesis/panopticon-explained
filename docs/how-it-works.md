# How Panopticon works

[Front page](../README.md) · [Results and limits](results.md)

## The space everything lives in

The eyes are **DINOv3**, Meta's vision transformer: 24 layers and about 300 million parameters, learned from 1.7 billion photos with no labels. We do not change it.

Below, a model's size is its number of **parameters**: the adjustable values inside it that training sets. They are not counts of neurons.

It cuts a photo into small squares and turns each one into a list of 1,024 numbers, which is a point in a 1,024-dimensional space. Squares that look alike point the same way. A square holding something new points somewhere else, and the angle between them measures how strange it is.

![Strangeness as an angle between two points](../figures/space.svg)

This is why Panopticon does not need to be taught what each animal looks like. A camera that never moves gives every spot its own history, and that history is the reference.

Sunlight, shadows and night also move the points. So day and night photos have separate memories, and a trained judge has the last word on whether a change is an animal.

## First look: The Vector Sieve (the old way)

Every photo is read once and given a first score. Used on its own, this is the old way. Six kinds of small reader look at it, some at the photo as it is, others with the camera's usual view taken out.

| Reader | What it looks at | Parameters in each copy |
|---|---|---|
| **Whole-photo reader** | one summary of the entire picture | 2,049 |
| **Patch reader** | 64 regions and windows of them; keeps the three most animal-like, so one small animal in a corner is enough | 262,780 |
| **Background reader A** | each region with the camera's usual view taken out | 262,402 |
| **Background reader B** | the same question, judged from the whole picture | 131,330 |
| **Background reader C** | the same question, a third way | 262,402 |
| **Time reader** | a small transformer over the photo and up to four frames before and after it: leaves stay, animals arrive and leave | 528,129 |

We train three copies of each reader, each from different random starting values. Each copy scores the photo on its own, and the three scores are averaged. One training run can pick up quirks by chance; the average is steadier.

## Second look: Double Take

**Memory.** The photo is divided into 3,200 places. Each is compared with the same place, and its near surroundings, in up to 64 other photos from the same camera, taken at least ten minutes away and drawn from its quietest half. A place that matches something seen before is familiar. A place that matches nothing stands out. Nothing is trained here.

**Close look.** The four places that stand out most are cut out and enlarged, each beside the same place at another time. DINOv3 reads both, and the **close-look judge** (1,051,137 parameters in each of three copies, their scores averaged) scores the difference.

**One score.** The Vector Sieve's score and the close look are put on a common scale, then added: half the Vector Sieve's score plus the close look.

![A photo followed through the second look](../figures/example.jpg)

## For the person

- **Grouping by minute.** Photos taken within a minute are stacked, with the likeliest on top. The person opens that one and sees the rest beside it.
- **Re-sorting.** After every ten answers the pile sorts itself again: a confirmed animal lifts its neighbours in time, and an empty one lowers its look-alikes.
- **One slider.** As it moves, it shows the estimated animal visits on the card, the visits likely to be missed, blank photos per animal, and how much there is to look at.

The estimates come from two very small curves that turn a score into a chance. On the test cameras the visit estimate for a card was typically about 9% off. The curves were fitted on those same cameras, so expect more error at new places.

## Every model we trained

![The small models, each with its size](../figures/models.svg)

All of them are small layers on top of DINOv3's vectors: 21 networks, about 7.5 million parameters in all, a fortieth of the size of the eyes.

## Where it came from

The first step was to ask whether the whole approach was right. Twelve AI planners, Claude and GPT Astra, each got the problem alone, with no sight of one another's work. All twelve started from the same principle: compare each photo with its own place. When a later result looked too good, the AIs traced it to a leak and struck it out.
