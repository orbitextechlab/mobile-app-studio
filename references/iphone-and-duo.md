# iPhone and iPhone Duo

An iPhone app now ships on two kinds of phone: the regular one, and the folding iPhone Duo, which is a short phone when folded and a small tablet when open. Audit both. A layout that is right on one is usually wrong on the other, and supporting the Duo can break the regular iPhone.

**The Duo needs its own layout, not the phone layout made bigger or smaller.** Stretched cards, one long column across the open screen and shrunken controls on the folded one are findings, even when nothing is clipped.

The checks apply to any stack. The code is SwiftUI.

## Contents

- [Screens to check](#screens-to-check)
- [Order of work](#order-of-work)
- [Regular iPhone](#regular-iphone)
- [Duo, folded](#duo-folded)
- [Duo, open](#duo-open)
- [Folding in the middle of a task](#folding-in-the-middle-of-a-task)
- [Fixes that work](#fixes-that-work)

## Screens to check

| Screen | Window (pt) | What takes space |
|---|---|---|
| Smallest supported iPhone (for example SE) | 375 × 667 | Status bar on top. Short, so keypads and buttons compete for height. |
| Regular iPhone (18 Pro) | 402 × 874 | Dynamic Island on top, home indicator below. |
| Duo, folded | 466 × 678 | Camera and clock in the **top right corner**. The safe area gives up 84 pt down the whole right side, although the corner itself is only about 84 × 174. |
| Duo, open, landscape | 951 × 669 | The same corner, about 84 × 124. The fold runs down the middle. |
| Duo, open, portrait | 669 × 951 | About 82 pt on top, nothing at the side. |

The Duo figures were measured on an iOS 27.3 simulator. Use them to know what to expect, and read the real values at run time. Never hard-code them.

## Order of work

1. Audit and fix on the **regular iPhone**.
2. Walk every screen, sheet, tour step and full-screen cover on the **folded** Duo.
3. Walk them again **open**, in landscape and in portrait.
4. Fold and unfold with a form half filled in.
5. **Go back to the regular iPhone** and open every page again. Code written for the Duo runs there too.

Keep one row per screen and one column per device state in the report, so that a gap is visible. When a defect turns up on one window, look for it on every window built the same way (all sheets, all chip rows, all pages with a toolbar) before closing it. Fixing only the screen in the screenshot brings the same complaint back about the next one.

## Regular iPhone

- **Margins match.** Measure the left and right margins of each page and sheet. If they differ, one row is wider than the window and is pushing everything sideways.
- **Every row fits at 375 pt** with the longest label, the largest amount and the longest translation.
- **The keypad and the main button are both whole.** The last row of keys is not behind the button, and nothing at the top of the sheet is cut in half to make room.
- **The whole card takes the tap,** visibly reacts to it, and covers no neighbour.
- **Header buttons still work** after decoration, large numbers or a new card were added near them. Tap them; do not judge by looking.
- **Pages open without a freeze** after layout code changed. Watch the CPU on the first push of each page.

## Duo, folded

- **Sheets fill all four edges.** iOS floats a sheet a few points inside the folded screen, which leaves a grey frame around it. Check every sheet, and those with a navigation stack inside separately, because they need the fix on the stack itself.
- **Nothing sits under the camera and clock:** titles, close buttons, chips, cards, camera previews, photo viewers, tour cards, toasts. Check at rest and scrolled.
- **No empty band down the right side.** Obeying the safe area wastes 84 pt on every row. Rows beside the corner are narrower, and rows below it use the full width.
- **Close and Done can be tapped.** iOS stacks toolbar buttons in a column under the clock, where full-width content can cover them. Tap each one.
- **Chip rows stop at the edge of their column** and fade out there. On a regular iPhone they may bleed to the screen edge; here they would run under the clock.
- **The title shares a row with the close button.** A row holding only an X costs too much of a short screen.
- **The field stays visible while typing.** On a short window the main button rides up with the keyboard and covers it.
- **Half-height sheets are treated as below the corner,** not beside it.
- **Intro pages do not leak.** A pager whose page is narrower than the window shows the next page's text at the right edge.

## Duo, open

- **Two columns with the gap on the fold,** each scrolling on its own. No text, button or number crosses the fold.
- **Tabs stand at the side in landscape.** The window is wide but only 669 pt tall, so a bottom bar takes height the content needs. Portrait keeps the bottom bar.
- **The page is used.** A third of the screen left blank, or small art in a large empty area, is a finding. Let lists and illustrations fill the height.
- **Columns are narrow.** Inside its margins each one is about 300 pt in portrait and 360 to 445 pt in landscape. Amounts wrap and labels truncate here first.
- **Forms still show every keypad row.** An open Duo in landscape is as short as an iPhone SE.
- **The page behind a window stays put.** Opening a card or picker must not lay the page out again, narrower or off-centre.
- **Side tabs stay put while typing.** The keyboard must not push them up.

## Folding in the middle of a task

- What was typed, the selected tab and the scroll position survive folding and unfolding.
- Two columns become one. If they stay, the layout is measuring content that spills over the edge instead of the window.
- An open sheet stays open and takes the shape that suits the new size. Open one while the phone is open, then fold: it must fill all four edges, not only when it is opened on the folded phone.

## Fixes that work

**Decide by size, never by device model.** Measure an empty view that takes exactly the space it is given, once, at the root.

```swift
import SwiftUI

struct WindowLayout: Equatable {
    /// Too short for full-size keypads and art.
    var isShort = false
    /// Tabs at the side instead of the bottom.
    var showsRail = false
    /// Where the two columns meet, or nil for one column.
    var fold: CGFloat?
    /// A folded Duo: sheets should take the whole screen.
    var isFolded = false

    init() {}

    init(_ proxy: GeometryProxy) {
        let width = proxy.size.width, insets = proxy.safeAreaInsets
        // The keyboard counts as an inset, so typing does not change this.
        isShort = proxy.size.height + insets.top + insets.bottom < 720
        isFolded = width < 600 && insets.cornerSide > 0
        guard width >= 600 else { return }
        showsRail = width >= 840
        // The insets differ from side to side, so half the width is not the fold.
        fold = (width + insets.leading + insets.trailing) / 2 - insets.leading
    }
}

extension EdgeInsets {
    /// What the camera and clock take off the side.
    var cornerSide: CGFloat {
        let side = max(leading, trailing)
        return side > 1 ? side : 0
    }
}
```

**Compare insets with 1, not with 0.** While a page slides in, a regular iPhone can report a side inset of 0.00000000000003. Code that tests `> 0` then hides the navigation bar, which resets the inset, which shows the bar again, forever. The app freezes at 100 % CPU on a phone that has no corner at all.

**Flow around the corner instead of obeying the full-height inset.** Take the width back, then narrow only the rows beside the corner.

```swift
struct AroundCorner<Content: View>: View {
    @ViewBuilder let content: (CGSize) -> Content
    @State private var corner = CGSize.zero

    var body: some View {
        content(corner)
            .ignoresSafeArea(.container, edges: corner == .zero ? [] : .trailing)
            .background {
                Color.clear.onGeometryChange(for: CGSize.self) { proxy in
                    let insets = proxy.safeAreaInsets
                    guard #available(iOS 26.0, *), insets.cornerSide > 0 else { return .zero }
                    // In right-to-left languages the camera is on the leading side.
                    let taken = proxy.containerCornerInsets.topTrailing
                    return CGSize(width: taken.width, height: max(taken.height - insets.top, 0))
                } action: { corner = $0 }
            }
    }
}
```

Lay a patch in the page colour behind the camera and clock, so rows scrolling past do not run through the time. A large card that starts beside the corner can keep its full width if its own corner steps around the clock. Draw the page's bar yourself beside the clock, with the title, the actions and the close button on one row, and keep the system bar everywhere else.

**Fill all four edges when folded.** Apply this to the root of every sheet, including the outside of a `NavigationStack`. The background is required: a full-screen cover is see-through without one.

```swift
extension View {
    func fillsFoldedScreen(_ layout: WindowLayout) -> some View {
        // Also set while the phone is open, where it changes nothing yet: a
        // sheet that learns it only after folding keeps its grey frame.
        let fills = layout.isFolded || layout.fold != nil
        return presentationCompactAdaptation(horizontal: fills ? .fullScreenCover : .automatic, vertical: .automatic)
            .presentationBackground(Color(.systemBackground))
    }
}
```

It is still the same presentation, so folding the phone keeps what was typed.

**Tours.** Scroll the control into view with `safeAreaPadding(.top, …)` on the scroll view, so that it lands below the corner. Extra padding inside the content is ignored by `scrollTo`. Then photograph every step in every device state.
