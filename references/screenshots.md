# Store screenshots

## Build a story from the actual app

1. Confirm the store, device families, locales, and target audience. Compare how
   the first few images read at the size seen in search and on the product page.
2. Pick one visible benefit per screen. Lead with the clearest payoff, show the
   action that produces it, then use distinct features or results to support the
   story. For a budgeting app, a sequence could show a spending breakdown, a
   budget adjustment, and the resulting progress. Use features that exist.
3. Put short, concrete headlines next to the UI that proves them. Keep treatments
   consistent across the set. Use device frames where they help orientation and
   verify that important UI remains readable at thumbnail size. Use the correct
   device family's captures for each store and placement.
4. Start with the primary locale. Localize captions and capture localized app UI
   where it affects understanding. Inspect text expansion, right-to-left
   direction, line breaks, currency, and the match between translated copy and
   visible controls. Report missing locale captures explicitly.
5. Check the required dimensions, file types, and count per target before final
   export. Apple's screenshots should show the app in use and can include
   explanatory overlays. For Google Play, use Android captures that reflect the
   experience on each target device. [Apple screenshot guidance](https://developer.apple.com/help/app-review/guideline-reference/2-3-3-screenshots/),
   [App Store Connect specs](https://developer.apple.com/help/app-store-connect/reference/app-information/screenshot-specifications/),
   [Google Play preview asset specs](https://support.google.com/googleplay/android-developer/answer/9866151?hl=en).

## Produce in AppLaunchFlow

- **New set.** Resolve the project and use `list_source_screenshots` to pick 3–7
  project-relative source paths in story order for the personalized catalog.
  When only one or two captures are available, make the requested design
  directly in the editor or capture additional distinct screens for a full set.
  Call `prepare_screenshot_styles` once when the catalog inputs are ready. Display the returned picker, or call
  `browse_templates` immediately with the returned `generationId`, `catalogKey`,
  and matching `deviceType` when the host needs a separate display step.
  Reopen that catalog for more review. The user's choice in the picker creates
  the variant. Use `apply_screenshot_style` when the user supplies an explicit
  template choice outside the picker. Verify the generated screen order and
  source assignments against the planned story. The catalog can sort source
  files for caching. Use the editor or a fresh layout read/save to reorder
  slides if needed.
- **Edit.** Read `get_editing_reference` for `screenshots` and `get_layout` for the
  exact variant and language. Use `transform_layout` with its fresh read receipt
  for scoped changes. Use `save_layout` when the edit requires full layouts and
  preserve the other device families and per-size overrides. Resolve the actual
  screen and node IDs before editing. User screen numbers usually start at 1.
- **Localize.** Check `list_translations` and pass the chosen `variantId` to
  `translate_layouts` for new locales. Use a scoped edit for a correction to
  existing translated copy. Retranslation can replace format-specific edits.
  For localized app UI, use `apply_locale_screenshots` on the intended
  variant, languages, device, and platform. Match each translated frame to
  the corresponding app screen, then preview using those per-language paths
  or the matching locale folders. If the live schema exposes
  `frameAssignments`, pass its previewed variant, language, layout hash, and
  exact frame map for each locale. Use `null` for a frame that should keep its image. Preview again if the
  layout changes. Use a scoped frame edit or the dashboard when the guarded
  apply flow is unavailable.
- **Review and deliver.** Inspect `preview_screenshots` for the changed
  languages and actual display formats. For final files, check
  `list_export_formats` and plan access, request `render_screenshots` with explicit
  formats and languages, and poll `get_release_render` to completion. Deliver
  the completed artifact and check its format, dimensions, and screen order.
