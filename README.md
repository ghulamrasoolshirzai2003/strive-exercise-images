# STRIVE exercise images

A mirror of the exercise demonstration photographs from
[yuhonas/free-exercise-db](https://github.com/yuhonas/free-exercise-db),
served to the STRIVE app through jsDelivr.

**1,746 images · 873 exercises · two frames each (`0.jpg` start, `1.jpg` movement).**

Resized to 500px wide at q80 (46MB total). jsDelivr refuses to serve any
package over 50MB that it has not already cached, and the app draws these at
60px in a list, so the full-size 750x500 originals cost every user twice the
pixels they could see and broke a quarter of the requests.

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
https://cdn.jsdelivr.net/gh/ghulamrasoolshirzai2003/strive-exercise-images@v2/exercises
```

Pinned to a tag, not a branch. A moving branch means a change here can empty
the app's images without a release; a pin means the app shows what it was built
against until someone deliberately changes that line.

## Updating

Add or replace files, commit, then cut a **new tag** and point `IMG_BASE` at
it. Never force-move an existing tag: jsDelivr caches per ref, including its
verdict on whether the package is under the 50MB serving limit, so a moved tag
keeps the old verdict and can keep serving 403s after the cause is fixed. A new
tag is a new URL and a clean resolution.

Keep the package under 50MB. `v1` was 94MB and jsDelivr refused roughly a
quarter of its files.
