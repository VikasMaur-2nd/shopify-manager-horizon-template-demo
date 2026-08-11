# Technical workflow shown in the demo

## Reproduction

1. List the store's themes and identify one live theme plus two unpublished test themes.
2. Pull the unpublished Source and Updated themes into separate local directories.
3. Confirm that the Podcast page is assigned to `templateSuffix: "podcast-demo"`.
4. Add the custom page template and its referenced section to the Source theme only.
5. Push only those two files to the unpublished Source theme.
6. Preview the same page in both unpublished themes:
   - Source renders the custom Podcast layout.
   - Updated lacks the custom template and falls back to the plain default page.

## Diagnosis and repair

1. Start a fresh Manager thread with only the merchant-visible symptom and safety boundaries.
2. Pull both unpublished themes and compare their page templates and referenced sections.
3. Confirm that the page assignment is intact and isolate the missing template/section pair.
4. Present the exact proposed file additions before making the store change.
5. After human confirmation, restore the two files locally in the Updated theme.
6. Run the Shopify Liquid validator and Shopify Theme Check.
7. Request approval for a targeted, non-live theme push that preserves remote-only files.
8. Push only:
   - `templates/page.podcast-demo.json`
   - `sections/podcast-feature-page.liquid`
9. Delete those two local copies and pull them back from Shopify to verify the remote result independently.
10. Open the Updated draft's page preview and confirm that the custom layout renders under Shopify's preview bar.

## Why this is safely replicable

- The entire workflow uses unpublished themes until a merchant chooses to publish.
- The live theme is never a push target.
- The broken state is deterministic: the page keeps its custom suffix while the target theme lacks the matching template.
- The repair is narrow and reversible because it adds two isolated theme files.
- The final remote pull-back verifies store state instead of trusting local files or a success message alone.
