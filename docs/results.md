# Results and limits

[Front page](../README.md) · [How it works](how-it-works.md)

## The test

- 22 cameras held out from training, whole memory cards: 325,602 photos and 1,668 animal visits.
- A visit is a run of photos from one camera no more than a minute apart. It counts as found when a person opens it.
- Rules, cut-offs and samples were fixed before the run, and a second program recounted every visit.
- Three visits filed as animals turned out blank when a person checked, and are counted as empty. Only missed visits were checked, so recall may be slightly flattered.

With the cut-off fixed beforehand, **1,663 of 1,668 visits were found (99.7%)**, opening 8.8% of the empty photos.

## The same effort, three versions

Each row lets all three open the same share of the empty photos. **The Vector Sieve** is the old way: one score for each photo. **Grouped by minute** means photos taken within a minute are stacked, a person opens the best one, and the pile re-sorts as they answer. FP:TP is the number of blank photos opened for each animal photo opened.

| Empty photos opened | Visits found: The Vector Sieve (old) | Double Take | Double Take, grouped by minute | FP:TP: Vector Sieve / Double Take / grouped |
|---|---|---|---|---|
| 1% | 91.5% | 95.0% | **98.1%** | 0.24 / 0.27 / 1.8 |
| 2% | 93.8% | 96.5% | **98.9%** | 0.51 / 0.53 / 3.5 |
| 5% | 96.0% | 98.4% | **99.4%** | 1.3 / 1.3 / 8.8 |
| 8.8% | 96.9% | 99.0% | **99.7%** | 2.3 / 2.3 / 15.4 |
| 10% | 97.1% | 99.0% | **99.8%** | 2.6 / 2.6 / 17.5 |
| 14.5% | 97.2% | 99.2% | **99.94%** | 3.7 / 3.8 / 25.3 |

The ratio after grouping looks worse although the work is far less: grouping turns a visit's many photos into one, so there are fewer animal photos to divide by. Counting the work itself:

| To find about 99% of visits | Photos to open, of 325,602 |
|---|---|
| Double Take, one by one | about 42,700 |
| Double Take, grouped by minute | about 7,400 to 8,300 |

Grouping is the largest part of that saving.

## By kind of animal

At the fixed cut-off's effort:

| Kind | Visits | The Vector Sieve (old) | Double Take | Grouped by minute |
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
- Only 7 test visits were salamanders. All three versions found all 7, so this test says little about them.
- 1,648 of the 1,668 visits come from one survey project's cameras. New kinds of places may do worse.
- These 22 cameras had been used once before, to test the second look.
- Some visits were found through the other photos in a group rather than the opened one. Nobody has yet measured whether a person always spots the animal there.
- A person still makes every call.
- The method should suit any camera that watches one scene, but it has only been tested on camera traps.
