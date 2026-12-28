**English** · [日本語](SH-XXXX-narrow-bottom-panel.ja.md)

# SH-XXXX — Dock the detail panel below the cards in a narrow window

<!-- SH-METADATA -->
| Field | Value |
|---|---|
| Proposal | SH-XXXX |
| Author | [@0x0c](https://github.com/0x0c) |
| Status | **Implemented** |
| Topic | Dashboard |
| Implementing PR | [#63](https://github.com/0x0c/claude-code-session-hub/pull/63) |
| Related | [SH-0017](../SH-0017-grid-panel-resize/SH-0017-grid-panel-resize.md) |
<!-- /SH-METADATA -->

## Introduction

In a window at most 860 pixels wide, the dashboard's grid layout docks the session detail panel to the
bottom of the window. The session cards stay visible and scrollable above the panel. This proposal
replaces the narrow-window row of [SH-0017](../SH-0017-grid-panel-resize/SH-0017-grid-panel-resize.md),
where the panel covered every card.

## Motivation

The grid layout opens a detail panel when the viewer clicks a session card. A narrow window, such as a
browser pane beside a chat, has no room for the panel beside the cards. The panel therefore took the
full width and hid the sessions, and the viewer had to close it to select another one.

Once the change ships, a viewer in an 800-pixel-wide window can select one card after another while
the panel stays open.

## Detailed design

| Window width | Open panel | Cards |
|---|---|---|
| More than 860 pixels | On the right, as SH-0017 defines | Beside the panel |
| At most 860 pixels | The full width, 55% of the height below the page header | Above the panel |

The narrow panel slides up from the bottom edge. The page adds bottom padding of the panel's height,
so the last card can scroll above the panel. Opening the panel, or switching to the grid with a
session selected, scrolls the selected card into the room between the Sessions title and the panel.
A card taller than that room keeps its top in view.

The fullscreen button still expands the panel over the whole window. The change touches
`session_hub/templates/dashboard.html`.

## Alternatives considered

- **Keep the full overlay.** The overlay gives the timeline more height, but it hides the sessions.
  The fullscreen button already offers that height on demand.
- **Split the width.** At 860 pixels or less, two columns would leave neither cards nor timeline a
  readable width.
- **Put the panel inside the page flow, below the cards.** A viewer would have to scroll past every
  card to read the timeline.

## Progress

- [x] Design approved
- [x] Implementation with tests
- [x] Documentation updated (docs/DESIGN.md)

## References

- [SH-0017](../SH-0017-grid-panel-resize/SH-0017-grid-panel-resize.md) — the panel beside the cards.
- [`session_hub/templates/dashboard.html`](../../session_hub/templates/dashboard.html) — the dashboard.
