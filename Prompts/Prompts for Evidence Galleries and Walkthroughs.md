---
description: Polished prompts for the create-screenshot-gallery and record-video-walkthrough skills, and the fixes that made the gallery usable.
created: 2026-12-09T17:18:00-06:00
modified: 2026-12-09T17:19:51-06:00
type: reference
---

# Prompts for Evidence Galleries and Walkthroughs

Run on 8 and 9 December in the "Screenshot Gallery" session and again when the first project was reviewed. Related: [[Prompts for Delivery and Review Skills]].

## Define the two skills

```text
Let's create two new skills.

1. create-screenshot-gallery. Use Playwright to walk through every important flow and UI
   piece for a given ticket, and take annotated screenshots of the important changes in the
   PR. Save them in the Obsidian vault under a screenshots directory, prefixed with the
   Linear ticket they address.
2. record-video-walkthrough. Does the same, but records the Playwright tests executing.
   Save the videos in the same screenshots folder, prefixed with the ticket they cover.
```

## See it before there's a UI

```text
Create an example of how the gallery will look once we have a UI, so I can see it.
```

```text
Are there screens in this example? They can be fake. I want to see all of the screens.
```

```text
Add three things to the gallery: a button that opens the image in CleanShot X using its
URL scheme, a button that shows the file in Finder, and a button that copies the image.
That's enough.
```

Then: `Get this into origin/main. I want each commit to have a decent message explaining what the issue is.`

When the first sample failed, the reports were as direct as these:

```text
I don't see any screenshots.
```

```text
I don't see the ability to open in CleanShot X with its URL scheme, to copy the image, or
to show it in Finder.
```

## Use it on a finished project

```text
Update the Profile mockup artboards, pick one video, and use ElevenLabs to add a narration
to it.
```

```text
Record a video walkthrough with ElevenLabs narration that covers all of the major
features. Also create a screenshot gallery.
```

```text
Pull in main. Show me the local server for screenshots.
```

## Clean up the duplicates

Two galleries ended up in the repository, one of them annotatable.

```text
It feels like I now have two different screenshot galleries. Keep the one I can annotate.
Also make sure CleanShot X works, and move the screenshot and recording changes into their
own PR.
```

Polish requests for the gallery itself:

```text
Retake them in the new style, and I want to be able to open them in CleanShot X.
```

```text
Make Escape unzoom an image.
```

```text
How do I do that from the gallery?
```

Then: `Yes, add both.`
