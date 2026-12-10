# Privacy policy — openmontage-shorts

Last updated: 2026-12-10

`openmontage-shorts` is a private tool that runs on its owner's computer. It has one
user: the owner of the YouTube channel it uploads to.

## What it accesses

- The YouTube Data API `videos.insert` scope, to upload video files that the owner
  selects. It cannot read the channel's private data, comments or analytics.
- The video file, title, description, tags and privacy value that the owner provides.

## What it stores

- An OAuth token in `shorts/state/token.json` on the owner's computer.
- A local job list in `shorts/state/jobs.json`.
- Nothing is sent to any server except Google's YouTube upload endpoint.

## What it does not do

- It does not read, collect or share personal data.
- It does not use analytics, ads or third-party services.
- It does not send data to the tool's author.

## Removing access

The owner can revoke access at any time at
<https://myaccount.google.com/permissions>, and delete `shorts/state/token.json`.

## Contact

Open an issue at <https://github.com/Sylq1/openmontage-shorts/issues>.
