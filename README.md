# Recovering a custom Shopify page after a Horizon update

This is a recorded end-to-end demo of **Manager for Shopify** reproducing, diagnosing, and fixing a realistic theme-update regression on a development store.

[![Watch the Manager for Shopify demo](assets/demo-poster.png)](manager-for-shopify-horizon-template-recovery.mp4)

**[Watch or download the 3 minute 25 second demo](manager-for-shopify-horizon-template-recovery.mp4)**  
1440×900 · H.264 · 12 MB

## The merchant problem

A Podcast page looked correct before a Horizon theme update. In the updated theme, the page was still assigned to its `podcast-demo` template, but Shopify rendered the plain default page instead.

Manager compared a working unpublished Source theme with the broken unpublished Updated theme and found that two files had disappeared:

- `templates/page.podcast-demo.json`
- `sections/podcast-feature-page.liquid`

With the custom template missing, Shopify silently fell back to the default page layout.

| Broken Updated-theme preview | Restored Updated-theme preview |
| --- | --- |
| ![Plain page fallback before the fix](assets/before-preview.png) | ![Custom podcast page after the fix](assets/after-preview.png) |

Shopify's preview bar identifies both screenshots as the unpublished **Demo Updated - Missing Template** draft theme.

## What the demo shows

- **00:05** — A first Manager thread safely reproduces the regression using two unpublished themes.
- **00:25** — The working custom Source preview is compared with the Updated theme's plain fallback.
- **00:53** — A fresh thread receives a short, human merchant prompt instead of implementation instructions.
- **01:20** — Manager traces the page assignment, compares the themes, identifies the two missing files, shows the proposed change, and pauses.
- **02:00** — The user approves a push scoped to the unpublished Updated theme only.
- **02:24** — Manager reports its remote pull-back verification and the fixed Updated-theme preview is shown inside the app.
- **03:18** — Final result: restored draft theme, live Horizon theme untouched.

## Prompts used in the recording

### Reproduce the problem

> Can you help me recreate a theme update problem in this test store? The Podcast page should have a polished custom layout in the unpublished Source theme, but the unpublished Updated theme should look like the update lost that page template and fall back to the plain page. Please keep the live theme alone and show me both previews when you're done.

### Diagnose and solve it in a fresh thread

> Our Podcast page looked right before the Horizon update, but the Updated theme preview now shows the plain default page even though the page is still assigned to the podcast template. Can you find what went missing and fix only the unpublished Updated theme? Show me the change before you apply it, and leave the live theme alone.

### Human confirmation after reviewing the proposed change

> That matches what I'm seeing. Go ahead and restore those two files to the unpublished Updated theme, validate it, and show me the fixed preview. Please keep the live theme untouched.

## Trust and safety checks visible in the demo

- The live Horizon theme is listed, but never selected as a push target.
- Both reproduction themes remain unpublished drafts.
- Manager shows the exact missing template and section before applying them.
- The store-changing action requires an explicit approval.
- The approval card names the unpublished Updated theme and preserves remote-only files.
- The Liquid validator and Shopify Theme Check run before the upload.
- Manager deletes the two local restored copies and pulls them back from Shopify to verify that the remote draft really contains the fix.
- The final page is shown with Shopify's own Updated-theme preview bar.

The store content in this repository is synthetic and the recording contains no customer data or credentials.

## About Manager for Shopify

Manager for Shopify is a desktop app that connects AI coding agents to one or more Shopify stores through Shopify CLI. It is designed for workflows involving products, collections, themes, analytics, and other regular store operations.

Join the waitlist at [manager.vikasmaur.com](https://manager.vikasmaur.com/).

The exact technical workflow is documented in [WORKFLOW.md](WORKFLOW.md).
