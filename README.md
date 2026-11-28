# STRIVE exercise images

A mirror of the exercise demonstration photographs from
[yuhonas/free-exercise-db](https://github.com/yuhonas/free-exercise-db),
served to the STRIVE app through jsDelivr.

**1,746 images · 869 exercises · two frames each (`0.jpg` start, `1.jpg` movement).**

## Why this repo exists

The app originally served these from its Supabase Storage bucket. They are
static photographs that never change, and object storage bills egress, so the
project eventually hit `exceed_egress_quota` and the bucket began answering
**HTTP 402** to every request. Every exercise in the app fell back to a generic
dumbbell icon overnight.

jsDelivr serves public GitHub repositories free and unmetered, which is the
right shape for files that are identical for every user and never change.

The app pointed at the upstream repository first, pinned to a commit. That
survives a file being renamed, but not the repository being deleted or made
private — and an app whose images can be removed by someone else is not really
in control of them. Hence this mirror: the same public-domain photographs,
under an account that owns the app.

## Licence

Unlicense — public domain. See [LICENSE.md](LICENSE.md). Copying and
redistributing is explicitly permitted; no attribution is required, though
crediting the original collection is the decent thing to do.

## Layout

Unchanged from upstream, so the app's URL construction needed no edit beyond
the base:

```
exercises/<Exercise_Image_Id>/0.jpg
exercises/<Exercise_Image_Id>/1.jpg
```

## How the app consumes it

`IMG_BASE` in `src/data/exercises.ts`:

```
https://cdn.jsdelivr.net/gh/ghulamrasoolshirzai2003/strive-exercise-images@<commit-sha>/exercises
```

Pinned to a commit, not a branch. A moving branch means a change here can empty
the app's images without a release; a pin means the app shows what it was built
against until someone deliberately moves it.

## Updating

Add or replace files, commit, then update the pinned SHA in the app. jsDelivr
caches aggressively per-SHA, which is the point — a new SHA is a new URL and a
cold cache, an existing SHA is immutable.
