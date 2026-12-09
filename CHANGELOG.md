# Changelog

## v3.2.5 — standard spacing pass

- Spacing aligned to the family standard (Ray, 2026-12-09): the two
  header icon buttons, the saved-list Load/Delete buttons, and the
  sample-class/Clear buttons now sit 12px apart (gap-3, the standard
  for buttons in one group); the save row uses the same 12px control
  gap. Both panels now use one consistent 8px (gap-2) title-to-content
  spacing instead of 6px. The separator above the Sound/Spinning
  switches is now symmetric — 4px of space above and below the line
  (the switches row's extra top padding is gone).
- Class-only changes: no behaviour, storage, or layout-structure
  changes. Verified in the rendered page (bounding boxes) at 1280 and
  1536 widths, with no horizontal overflow.

## v3.2.4 — modals for decisions, toasts for alerts

- Clear list and deleting a saved list now ask first in a shadcn
  AlertDialog (Cancel / Clear list, Cancel / Delete) — Ray's family
  rule for all apps (2026-12-09). Nothing is cleared or deleted until
  the action button is pressed.
- All feedback messages are now Sonner toasts in the bottom-right
  corner that disappear on their own ("List saved.", "List loaded.",
  "Sample class loaded.", "List cleared."); problems (no list name,
  no names, no list chosen) show as warning toasts that stay longer.
  The reserved visible feedback lines are gone; screen-reader
  announcements are unchanged.
- No behaviour or storage changes: same fairness engine, rounds, spin
  animation and sounds, keyboard shortcuts, session-only saved lists,
  and the typed draft and round state still autosave as before.

## v3.2.3 — card title removed

- Removed the title block at the top-left of the card (Ray's request,
  applied to all apps): the app name above the card already says it.
  The how-to and fullscreen buttons stay at the top-right.
- No other changes.

## v3.2.2 — page scrolling fixed

- Removed a leftover `overflow: hidden` on the page body (carried over
  from the ClassTimer+ one-screen template). On shorter windows the
  bottom of the page (class list controls, last waiting tiles, footer)
  could not be reached; the page now scrolls normally, as intended
  since v3.1.0.
- No other changes.

## v3.2.1 — second row redesign: matched panel headers, waiting board

- Design polish of the second row only (Ray's request); the picker
  section on top is unchanged.
- Both panels now share one header pattern: the bold section title on
  the left, a small count badge on the right, the description under
  the title, and the same padding, so the two panels read as a
  matched pair.
- The class list header badge shows the live student count
  ("16 students"). Everything else in the panel is unchanged.
- "Who's still waiting?" is now an ordered board instead of loose
  chips: a header badge with the waiting count ("11 waiting", "All
  done" when nobody is left), a slim progress bar for the round under
  the description, and the names as a uniform grid of tiles (2
  columns, 3 on wide screens), each tile the same height with the
  name centred. Picked names keep their tick and strikethrough.
- With no names, the board shows guidance text instead of a blank
  panel.
- No behaviour or storage changes: same fairness engine, rounds, spin
  animation and sounds, keyboard shortcuts, session-only saved lists,
  and the typed draft and round state still autosave as before.

## v3.2.0 — rows layout: picker on top, two panels below

- Layout rearranged into rows (Ray's request): the picker is now one
  full-width section at the top with everything centred — round badge,
  picked name, progress, Pick/New round and the sound/animation
  switches below the buttons.
- Below it, the class list panel and the "Who's still waiting?" panel
  sit side by side on desktop; on mobile everything stacks in order —
  picker first, class list second, waiting panel third.
- The page scrolls naturally when content needs more room, and the
  card sizes to its content instead of filling the screen height.
- No behaviour or storage changes: same fairness engine, rounds, spin
  animation and sounds, keyboard shortcuts, session-only saved lists,
  and the typed draft and round state still autosave as before.

## Documentation — 2026-11-29

- README.md is now a teacher-facing guide: what FairPick is, the live
  link, a screenshot of the app (docs/screenshot.png) and step-by-step
  how-to instructions written for teachers, not developers.
- The technical build notes moved to docs/DEVELOPMENT.md.
- No app changes; still v3.1.0.

## v3.1.0 — two-column layout, session-only saved lists

- Layout redesigned: on desktop the class list is now a full-height
  panel on the left and the picker (round badge, picked name, progress,
  Pick/New round, who's-still-waiting, sound/animation switches) sits
  in a column on the right. The class list box gets the full panel
  height with a generous minimum, so it can no longer be squeezed down
  to one line. On mobile the picker stacks above the class list.
- The page is no longer locked to one screen: it grows and scrolls
  naturally when content needs more room, on mobile and desktop alike,
  so nothing overlaps at phone width.
- Saved lists are no longer permanent (Ray's instruction): they are
  kept in memory only and are erased when the page is reloaded. Lists
  stored by older versions in `localStorage` (`fairpick_lists`) are
  removed automatically when the app loads.
- The typed class list draft (`fairpick_draft`) and the round state
  (`fairpick_state`) still autosave in the browser, unchanged.
- No other behaviour changes: same fairness engine, rounds, spin
  animation and sounds, keyboard shortcuts and tab title.

## v3.0.3 — class list panel fixed

- The sample/clear buttons and the panel feedback now share one
  row, freeing a full row of height for the class list box.
- Panel fields and buttons are taller (h-10), panel gaps tighter,
  and the picked-name box is slightly shorter — the class list is
  properly editable again on shorter screens.
- No behaviour changes.

## v3.0.2 — class list box fills its space

- The class list textarea now stretches to fill the panel height
  (the shadcn Textarea's content-sizing was keeping it collapsed to
  one line; it is switched to fixed sizing in the app).
- No behaviour changes.

## v3.0.1 — wider layout, congestion fixed

- The app now uses 90% of the window width instead of the old
  max-w-4xl cap, so the two panels have room to breathe.
- Smaller picked-name display box, tighter panel padding, and the
  panel descriptions hide on short screens — the class-list panel no
  longer squeezes the textarea or spills over the switches row.
- No behaviour changes.

## v3.0.0 — shadcn/ui rebuild (ClassTimer+ design)

- Full rebuild from the single-file vanilla app to React + Vite +
  TypeScript with shadcn/ui components only, following the design of
  ClassTimer+ v2.1.5 — the first app and Ray's settled design reference
  for the Teacher Tools family.
- Design: neutral shadcn theme with Geist; one fixed screen (no page
  scrolling) with the card filling the viewport height; "Teacher Tools"
  badge, app title and one-line description header (descriptions hide on
  short screens); bold section titles; fixed-width action buttons;
  feedback in reserved-height lines so state changes never move the
  layout; the name chips scroll inside their own panel.
- The burgundy/gold glassmorphism of v2.0.0 is gone. The favicon is now
  the black & white Teacher Tools `shuffle` icon (`public/icon.svg`);
  there is no brand mark on the page.
- Behaviour is unchanged from v2.0.0: same fairness engine (no repeats
  until everyone has had a turn, automatic new round, New round resets
  to Round 1), same name parsing (trim, drop blanks, case-insensitive
  de-duplication), same spin timings and landing chime (659.25 / 880 Hz),
  same feedback-instead-of-silence messages with focus moves, same
  keyboard shortcuts (Space / N / F with the same guards), same
  screen-reader announcement scope, same tab-title behaviour.
- Data is unchanged: the same localStorage keys with the same shapes —
  `fairpick_draft` (raw list text), `fairpick_state`
  (`{ picked, round }`), `fairpick_lists` (map of list name to list
  text) — so lists and state saved by v1/v2 carry over untouched.
- The saved-lists chooser is now the shadcn Select instead of a native
  `<select>`; the how-to panel is now a Dialog instead of a popover
  panel. Everything else maps one-to-one.

## [2.0.0] — 2026-11-01

Full rebuild to the Teacher Tools family standard (UAES-001 Level 1 revision; design language shared with ClassTimer+):

- **Glass family design:** frosted-glass stage card and panels over soft gold/teal/wine glows, Outfit + Inter type, wine/gold tokens, tactile press-down controls — replacing the original flat styling and system font.
- **Layout:** "Teacher Tools" eyebrow header; ⓘ how-to panel in the stage card's top-left corner and icon-only Fullscreen top-right (mirroring ClassTimer+); round pill above the picked name; settings toggles and keyboard shortcuts share the footer row; formal copyright line at the bottom-right.
- **Accessibility (WCAG 2.2 AA pass):** screen-reader announcements on picks, round changes and list actions only (never during the spin); visible focus rings; 44px touch targets; picked names are marked with a tick and strikethrough, not colour alone; the spin animation is skipped under `prefers-reduced-motion`.
- **Audio reliability:** the AudioContext is created/resumed inside the Pick gesture, so the chime and spin ticks sound reliably in every browser.
- **Feedback instead of silence:** invalid actions now explain themselves in reserved feedback lines (picking with no names, saving without a list name, loading/deleting with no list chosen) and move focus to the field that needs attention — no layout shift, the slots are always reserved.
- **Keyboard shortcuts:** Space picks a student, N starts a new round, F toggles fullscreen (never while typing in a field, and Space never double-fires from a focused button).
- **Tab title:** shows the picked student's name ("FairPick | Amara") after a pick.
- Features and data are unchanged: same fairness engine, same localStorage keys (`fairpick_draft`, `fairpick_state`, `fairpick_lists`), so lists saved in v1 carry over.

## [1.0.0] — 2026-11-01

- Initial release: no-repeat fairness engine with automatic rounds, name-spin reveal with sound, waiting/picked class board with progress bar, paste-a-list editor with case-insensitive de-duplication, named saved lists, sample class, fullscreen mode. Single self-contained `index.html`, data in browser localStorage only.
