# Test case generation rules

The table shows 58 test case generation rules across nine WCAG success criteria.

| SC | # | rule.text |
|---|---:|---|
| 1.1.1 | 1 | Information conveyed exclusively by a CSS background-image (no img element, no DOM text equivalent) |
| 1.1.1 | 2 | A genuinely informative/functional image marked decorative (alt="" / role=presentation) so AT cannot reach it |
| 1.1.1 | 3 | Non-empty alt that is not actually an alternative: filename, placeholder, or auto-generated label (F30) |
| 1.1.1 | 4 | Alt literally describes the image but is wrong for the image's purpose-in-context (link target or control function) |
| 1.1.1 | 5 | Complex image (chart/diagram/map) has a plausible alt/long description that drops information the image conveys (F67) |
| 1.1.1 | 6 | Image of meaningful text whose alt does not reproduce the same text |
| 1.1.1 | 7 | Text look-alike (homoglyph / Unicode confusable) glyphs representing text with no text alternative (F71) |
| 1.4.1 | 8 | Inline links distinguished from body text by hue alone (no underline/weight/lightness), incl. hover/focus-only cues that don't rescue |
| 1.4.1 | 9 | Required form fields indicated by color alone, with self-referential or absent text instruction |
| 1.4.1 | 10 | Error / validation feedback conveyed by color alone (red border or red text only) in the post-submit state |
| 1.4.1 | 11 | Informational image/chart HAS a text alternative, but the alt restates the color RULE instead of resolving the color-encoded fact |
| 1.4.1 | 12 | Color-coded charts, maps, diagrams and game pieces distinguished by color with no pattern, icon, or in-graphic label (G111) |
| 1.4.1 | 13 | UI buttons, controls, and color-coded categories signalling action/status by color with no text or character cue (G14) |
| 1.4.1 | 14 | Scoping boundary cases: 3:1-lightness pass, pure-color reliance fails regardless of contrast, non-applicability, and visited-link exemption |
| 1.4.13 | 15 | F95 — author hover content is not itself hoverable (pop-up vanishes on the cursor path from trigger to content) |
| 1.4.13 | 16 | Applicability gate — author-controlled tooltip vs. user-agent title= tooltip (and modal-dialog carve-out) |
| 1.4.13 | 17 | Dismissible Method 2 — no/broken keyboard dismiss (cannot clear content without moving hover or focus) |
| 1.4.13 | 18 | Dismissible Method 1 — pop-up obscures meaningful content (beyond the white-space / decorative exception) |
| 1.4.13 | 19 | Persistent — auto-dismiss on timeout / closing for a disallowed reason vs. legitimate info-invalidation |
| 1.4.13 | 20 | Perceive-on-focus — hover-triggered content with NO keyboard-focus path to reveal it |
| 2.1.2 | 21 | F10 cross-format / embedded-application trap (iframe, object, embed, plug-in, shadow-DOM widget) — the SC's central and only mapped failure technique |
| 2.1.2 | 22 | Modal-dialog / popover focus restriction: legitimate containment vs. an undismissable trap (the Understanding carve-out) |
| 2.1.2 | 23 | Esc and other platform 'standard exit methods' as the untrap mechanism — and whether they actually fire |
| 2.1.2 | 24 | Arrow-key / roving-tabindex composite-widget traps (menu, grid, listbox, radiogroup, tablist, slider) |
| 2.1.2 | 25 | Multi-element region loop: G21 mechanism #1 (Tab must exit the subset after the final location) where no advice is owed |
| 2.1.2 | 26 | Required-input / sequential-gate exception: a section that demands interaction before focus progresses is NOT a failure |
| 2.1.2 | 27 | Documented custom-exit advice that is unreachable or inaccurate beyond the corpus's Ctrl+M-before-trap pattern |
| 2.4.3 | 28 | CSS-reordered visual layout makes DOM/tab order contradict the meaningful order (no tabindex, no script) |
| 2.4.3 | 29 | Focus order interleaves between two semantically distinct sections/groups (the canonical Understanding form failure) |
| 2.4.3 | 30 | Revealed non-modal dialog/menu is not next in the navigation order (F85, open branch) |
| 2.4.3 | 31 | Focus not returned (or returned illogically) after a dialog/menu is dismissed (F85, close branch + modal return) |
| 2.4.3 | 32 | Modal dialog focus is not contained — forward Tab or backward Shift+Tab escapes behind the inert backdrop |
| 2.4.3 | 33 | Multiple valid orders — row-wise vs column-wise grid/table traversal must NOT be flagged |
| 2.4.3 | 34 | Confusing/illogical focus stops from nested focusable wrappers or focusable static content |
| 2.4.3 | 35 | Positive tabindex creates a tab order that does not preserve meaning (F44), with the meaning-judgment a human must make |
| 2.4.4 | 36 | Generic/boilerplate link text with a non-empty name but no purpose, and no context that rescues it (G91/H30 substantive failure) |
| 2.4.4 | 37 | Purpose visible on the page but located OUTSIDE the programmatic link context (F63 — wrong container, including context that follows the link) |
| 2.4.4 | 38 | Image/icon/SVG-only links with a non-empty name that misdescribes or fails to convey the rendered glyph's purpose (F89 semantic-mismatch variant) |
| 2.4.4 | 39 | Identical accessible name AND identical context, but the links resolve to genuinely different purposes (fd3a94 equivalence judgment) |
| 2.4.4 | 40 | Sufficiency of preceding-heading / list-grouping context as the purpose carrier (H80 judgment, including when the heading is NOT the link's context) |
| 2.4.4 | 41 | A specific, well-formed link name that contradicts its actual on-page destination (deceptive but descriptive name) |
| 2.4.7 | 42 | Visible keyboard focus persists on each enabled control until focus moves to another control |
| 2.4.7 | 43 | A script removes focus as soon as the control receives it (F55) |
| 2.4.7 | 44 | Styling removes the focus indicator or makes it indistinguishable from the unfocused state (F78) |
| 2.4.7 | 45 | Clipping, masking, or overlapping content hides the focus indicator while the control retains focus |
| 3.3.1 | 46 | Error text is fluent and field-identifying but factually wrong for the value entered / constraint violated (boilerplate mismatch) |
| 3.3.1 | 47 | Post-submit page suppresses the error: form silently re-displayed (or shows a neutral/success banner) after a real validation failure — trigger-and-observe failure of NO indicator |
| 3.3.1 | 48 | Inline error message is visually placed next to the WRONG field, with no programmatic association to check |
| 3.3.1 | 49 | Top-of-form error summary lists fields/causes/counts that do not correspond to the page's actually-flagged fields (summary-vs-state incoherence) |
| 3.3.1 | 50 | Error is signalled ONLY by visual styling (red border / colour / icon glyph) with no error meaning in text anywhere on the page |
| 3.3.1 | 51 | Error is conveyed via an icon/image that HAS a text alternative, but the alt/name misstates, genericises, or mislocates the error |
| 4.1.3 | 52 | Live-region politeness is semantically wrong for the message's urgency and update frequency |
| 4.1.3 | 53 | Partial update without aria-atomic announces only the changed fragment, losing meaning |
| 4.1.3 | 54 | Role/aria-live added together with (or after) the content, instead of pre-existing empty |
| 4.1.3 | 55 | Announced text lacks the visual context that makes it meaningful (no offscreen text for AT) |
| 4.1.3 | 56 | Removal/absence of status text conveys meaning, but nothing is announced when it disappears |
| 4.1.3 | 57 | Non-textual status (icon/sound) given a status role but no usable text alternative |
| 4.1.3 | 58 | Mis-scoping the status-message boundary: change-of-context exceptions vs. genuine in-scope status |
