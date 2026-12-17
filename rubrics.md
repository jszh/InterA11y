# InterA11y Rubrics

InterA11y includes 35 rubrics. 11 were adapted from GenA11y and 24 were additions. Each G label includes the WCAG success criterion number (e.g., G-1.1.1) and links to the original GenA11y prompt. IA marks a rule added by InterA11y.

## [1.1.1 Non-text Content](runtime/intera11y/rubrics/1.1.1.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | [G-1.1.1](adapters/native/gena11y/a11y_detector.py#L328) | Image buttons must have a non-empty accessible name. | — |
| 2 | [G-1.1.1](adapters/native/gena11y/a11y_detector.py#L328) | Images must have non-empty accessible names unless decorative (alt="", role="presentation", aria-hidden="true"). | `request_hi_res_crop`, `query_ax_node` |
| 3 | [G-1.1.1](adapters/native/gena11y/a11y_detector.py#L328) | Accessible names must be meaningful, not just filenames or "image". | `request_hi_res_crop` |
| 4 | [G-1.1.1](adapters/native/gena11y/a11y_detector.py#L328) | Object elements must have accessible names. | `request_hi_res_crop` |
| 5 | [G-1.1.1](adapters/native/gena11y/a11y_detector.py#L328) | SVG elements with explicit roles must have accessible names. | — |
| 6 | IA | Text alternatives must serve the equivalent purpose of the non-text content in its context (the text shown in an image of text, the key facts of a chart, the destination or action of an image inside a link or button). | `request_hi_res_crop`, `compare_named_regions`, `query_ax_node` |
| 7 | IA | Images hidden from assistive technology (empty alt, role="presentation"/"none", aria-hidden, CSS background images) must not withhold information or functionality unavailable through accessible content. | `request_hi_res_crop`, `query_ax_node` |
| 8 | IA | Video and audio must have a text alternative that at least provides descriptive identification of the content. | `request_hi_res_crop` |
| 9 | IA | Characters used as pictures — look-alike letters from other scripts, ASCII art, emoticons — must have a text alternative. | — |

## [1.4.1 Use of Color](runtime/intera11y/rubrics/1.4.1.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | [G-1.4.1](adapters/native/gena11y/a11y_detector.py#L489) | Links distinguished only by color must also have another visual indicator (underline, bold, different lightness, etc.). | `compute_contrast_ratio`, `render_with_overrides` |
| 2 | [G-1.4.1](adapters/native/gena11y/a11y_detector.py#L489) | Required or error form fields identified only by color must have an additional non-color indicator (asterisk, label text, icon, etc.). | `render_with_overrides`, `set_state_and_capture` |
| 3 | IA | The selected, current or active item among peers (tabs, navigation, pagination, filter chips, segmented buttons) must be marked by more than color. | `render_with_overrides`, `compute_contrast_ratio`, `resolve_part_color` |
| 4 | IA | Charts, maps, diagrams and status icons must not convey information by color alone. | `request_hi_res_crop`, `render_with_overrides` |

## [1.4.13 Content on Hover or Focus](runtime/intera11y/rubrics/1.4.13.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | IA | Additional content that appears on pointer hover or keyboard focus must be dismissible without moving pointer hover or keyboard focus, unless it communicates an input error or does not obscure or replace other content. | `interact_and_observe`, `measure_geometry_live` |
| 2 | IA | If pointer hover can trigger the additional content, the pointer must be able to move over that content without it disappearing. | `interact_and_observe`, `measure_geometry_live` |
| 3 | IA | The additional content must remain visible until the hover or focus trigger is removed, the user dismisses it, or its information is no longer valid. | `interact_and_observe` |

## [2.1.1 Keyboard](runtime/intera11y/rubrics/2.1.1.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | IA | Every control that can be operated with a pointer must be reachable with the keyboard and operable with Enter, Space or the keys its role implies. | `interact_and_observe`, `observe_state_after_activation` |
| 2 | IA | A control must not remove keyboard focus from itself when it receives it. | `interact_and_observe` |
| 3 | IA | Content and controls that appear on pointer hover must also be reachable with the keyboard. | `interact_and_observe` |
| 4 | IA | Scrollable regions must be reachable with sequential keyboard navigation, and iframes containing visible, sequentially focusable functionality must not be removed from the Tab order. | `interact_and_observe` |
| 5 | IA | Keyboard operation must not require specific timings for individual keystrokes. | `interact_and_observe` |

## [2.1.2 No Keyboard Trap](runtime/intera11y/rubrics/2.1.2.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | IA | If keyboard focus can be moved to a component, focus must be able to be moved away from it using only the keyboard. | `interact_and_observe`, `observe_state_after_activation` |
| 2 | IA | If moving focus away requires more than unmodified arrow or Tab keys or other standard exit methods, the user must be advised of the method, and the method must work. | `interact_and_observe` |

## [2.4.3 Focus Order](runtime/intera11y/rubrics/2.4.3.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | IA | Focusable elements must receive focus in an order that preserves meaning and operability (positive tabindex, CSS reordering, and DOM order that differs from the visual order are the usual causes). | `capture_full_page`, `interact_and_observe` |
| 2 | IA | Content opened by a control (menu, dialog, disclosure) must come next in the focus order, and a modal dialog must keep focus inside while open. | `interact_and_observe`, `observe_state_after_activation` |

## [2.4.4 Link Purpose (In Context)](runtime/intera11y/rubrics/2.4.4.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | [G-2.4.4](adapters/native/gena11y/a11y_detector.py#L369) | The link must have a non-empty accessible name. | — |
| 2 | [G-2.4.4](adapters/native/gena11y/a11y_detector.py#L369) | The link in context must be descriptive (not just "click here", "read more", etc. unless context clarifies the destination). | `resolve_destination` |
| 3 | [G-2.4.4](adapters/native/gena11y/a11y_detector.py#L369) | Links with identical names in the same context must serve an equivalent purpose. | `resolve_destination` |
| 4 | IA | Elements that act as links (activating them navigates) without being marked up as links must also have a purpose that can be determined from their text or context. | `resolve_destination` |

## [2.4.7 Focus Visible](runtime/intera11y/rubrics/2.4.7.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | IA | Every element that can receive keyboard focus must show a visible focus indicator when focused. | `set_state_and_capture`, `interact_and_observe`, `measure_geometry_live` |
| 2 | IA | Focus moving within a composite widget (menu, listbox, grid, tab list, tree) must be visible. | `interact_and_observe`, `set_state_and_capture` |

## [3.3.1 Error Identification](runtime/intera11y/rubrics/3.3.1.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | [G-3.3.1](adapters/native/gena11y/a11y_detector.py#L493) | If an input error is automatically detected, the item in error must be identified and the error described to the user in text. | `interact_and_observe`, `observe_state_after_activation`, `probe_screen_reader_after_action` |

## [4.1.3 Status Messages](runtime/intera11y/rubrics/4.1.3.js)

| No. | Origin | Test rule | Tool hints |
|---|---|---|---|
| 1 | IA | Status messages must be programmatically determinable through role or properties, so assistive technology can present them without the message receiving focus. | `probe_screen_reader_after_action`, `observe_state_after_activation` |
| 2 | IA | The live region must exist before the status message is inserted into it. | `probe_screen_reader_after_action`, `observe_state_after_activation` |
| 3 | IA | A status conveyed by an image, icon or colour change must have a text alternative that is presented as a status message. | `probe_screen_reader_after_action` |
