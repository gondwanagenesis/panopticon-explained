# Results and limits

[Front page](../README.md) · [How it works](how-it-works.md)

## The test

- 22 cameras held out from training, whole memory cards: 325,602 photos and 1,668 animal visits. Nine of them had also been used, on other memory cards, to choose how photos are grouped.
- A visit is a run of photos from one camera no more than a minute apart. One by one, it counts as found when one of its photos is opened. Grouped, it counts as found when its group is opened, even if the animal is only in a photo beside the top one.
- Rules, cut-offs and samples were fixed before the run, and a second program recounted every visit.
- Three visits filed as animals turned out blank when a person checked, and are counted as empty. Only missed visits were checked, so recall may be slightly flattered.

With the cut-off fixed beforehand, 8.8% of empties are opened. **1,663 of 1,668 visits (99.7%)** are in opened groups. For **1,626 (97.5%)** the top photo alone holds the animal. So the true figure is between 97.5% and 99.7%, depending on what the person spots beside the top photo.

## Old against new, one by one and grouped

**The Vector Sieve** is the old way: one score for each photo. **Grouped** means photos taken within a minute are put together with the likeliest on top.

Compare one by one with one by one, and grouped with grouped. They are not the same effort: a group counts as one thing opened, but shows all its photos.

![Visits found by The Vector Sieve and Double Take, one by one and grouped](../figures/results.svg)

Grouped Double Take also counts the Sieve score at half and re-sorts after every ten answers. The test assumes the person always answers correctly. FP:TP is the number of blank photos opened for each animal photo opened.

| Empties opened | Visits found: The Vector Sieve (old) | The Vector Sieve, grouped | Double Take | Double Take, grouped | FP:TP: Vector Sieve / Double Take / Double Take grouped |
|---|---|---|---|---|---|
| 1% | 91.5% | 95.8% | 95.0% | **98.1%** | 0.24 / 0.27 / 1.8 |
| 2% | 93.8% | 96.9% | 96.5% | **98.9%** | 0.51 / 0.53 / 3.5 |
| 5% | 96.0% | 97.7% | 98.4% | **99.4%** | 1.3 / 1.3 / 8.8 |
| 8.8% | 96.9% | not measured | 99.0% | **99.7%** | 2.3 / 2.3 / 15.4 |
| 10% | 97.1% | 98.9% | 99.0% | **99.8%** | 2.6 / 2.6 / 17.5 |
| 14.5% | 97.2% | not measured | 99.2% | **99.94%** | 3.7 / 3.8 / 25.3 |

The ratio after grouping looks worse because grouping turns a visit's many photos into one, so there are fewer animal photos to divide by.

| To find about 99% of visits | Openings, from 325,602 photos | Empty photos that come into view |
|---|---|---|
| Double Take, one by one | about 42,700 | 8.8% |
| Double Take, grouped by minute | about 7,400 to 8,300 | about 10 to 14% |

**Grouping saves openings, not looking.** There are about five times fewer things to open, but each group shows all its photos, so slightly more empty photos come into view than one by one. They arrive side by side with the likeliest photo, which may be quicker to judge. Nobody has timed it.

## By kind of animal

At the fixed cut-off. "Grouped" counts an animal anywhere in an opened group, even if it is only beside the top photo.

| Kind | Visits | The Vector Sieve (old) | Double Take | Double Take, grouped |
|---|---|---|---|---|
| Small litter animals: frogs, toads, skinks, salamanders | 168 | 121 | 153 | **163** |
| Mammals | 1,182 | 1,180 | 1,180 | 1,182 |
| Snakes | 77 | 77 | 77 | 77 |
| Turtles | 52 | 52 | 52 | 52 |
| Wall lizards | 19 | 17 | 19 | 19 |
| Other | 170 | 169 | 170 | 170 |

## A second test, opened once

On 19 other cameras, sealed away until the method was fixed and then run a single time (383 visits), The Vector Sieve found **89.8%** of visits and Double Take **96.6%**, at equal effort.

## The running service

The second look on the server was checked against the research code on a real camera card: the scores matched with a correlation of 0.9998.

## Naming the animal

A separate study, not part of anything above, names what it finds. At new buckets in places it knows, it gets the class right for 94% of visits and the species for 82%. At entirely new places it is much weaker.

## Limits

- It does not find everything. The visits still missed are mostly small frogs, toads and skinks seen in only one to three photos.
- Only 7 test visits were salamanders. The Vector Sieve, Double Take and grouped Double Take all found all 7, so this test says little about them.
- 1,648 of the 1,668 visits come from one survey project's cameras. New kinds of places may do worse.
- These 22 cameras had been used once before, to test the second look.
- At the fixed cut-off, 37 visits were found only through photos beside the top one. Nobody has yet measured whether a person always spots the animal there.
- A person still makes every call.
- The method should suit any camera that watches one scene, but it has only been tested on camera traps.
