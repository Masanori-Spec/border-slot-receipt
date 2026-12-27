# BorderSlotReceipt 1.0

[配布ZIPをダウンロード](./BorderSlotReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline migration rehearsal for AWT BorderLayout. A relative PAGE_START slot can occupy the same physical region as NORTH while leaving NORTH registered. Replacing NORTH itself can look identical immediately, yet removal of the replacement leaves different state. Changing left-to-right/right-to-left switches LINE_START/LINE_END ownership but not absolute WEST/EAST. A hidden relative component can still suppress an absolute competitor. An unplaced component may remain attached with its old rectangle.

This checker compares permitted synthetic operation sequences, locks specified observation points, cross-checks candidate stages with stock JVM and analytical model, and searches the smallest permitted repair. An independent test oracle uses different state representation and strip arithmetic. Export contains a standalone reproduction of the selected sequence and byte evidence.

## Quick start

Linux, Python 3.12, OpenJDK 21.0.13.1, stock libraries only. No packages/accounts/network. A headless, unrealized synthetic Container; other JVM versions HOLD.

    python3 -B border_slot.py plan examples/01-page-start-shadows-north-migration.json --out receipt.json --export replay
    python3 -B border_slot.py check examples/01-page-start-shadows-north-migration.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir evidence

Use new output paths. The executed walkthrough is under walkthrough. The example starts with registered NORTH/SOUTH/EAST/WEST/CENTER. Old adds component 5 to PAGE_START then layouts; candidate adds it to NORTH instead. Physical NORTH resolves to 5 and its displayed bounds are equal in both scenarios, but old raw NORTH remains component 0 and candidate raw NORTH is 5. The repair restores PAGE_START. Example remove-relative-restores-absolute demonstrates removal of relative owner restores the absolute slot, while remove-replacement-no-old-revival shows same-slot replacement removal leaves it empty.

## Inputs and observation

Version 1 contract: steps, fixtures, views. A fixture has seed (at most nine [component ID,slot] pairs, distinct IDs), size [width,height] each 0..40, insets [top,left,bottom,right] each 0..5, gap [horizontal,vertical] each -3..5, rtl Boolean. Synthetic components IDs 0..8 are preallocated and seed adds in given order. All initially visible, bounds [0,0,0,0], preferred size [2+(ID*3)%9,1+(ID*5)%7], minimum [1+ID%3,1+ID%2]. These are deliberately independent of component bound changes.

Slot encoding, raw_slots and constraints: 0 NORTH, 1 SOUTH, 2 EAST, 3 WEST, 4 CENTER, 5 PAGE_START, 6 PAGE_END, 7 LINE_START, 8 LINE_END. Physical resolved_slots and active_slots have first five positions in that order. Duplicate slot declarations are allowed.

Up to 8 steps, 4 fixtures, 1..5 distinct choices each. Step old is reference, choice 0 proposed. Operation {op,a,b,c}, integral arguments, unused arguments zero:

- add: a=ID0..8, b=slot0..8, c=position -1 append or 0..9 explicit index. Existing child detaches before reattach, so position is checked **after** theoretical removal.
- remove: a=attached ID; stock Container.remove, clear: removeAll.
- visible: a=attached ID, b=0/1; Component.setVisible.
- orient: a=0 LTR or 1 RTL; Container.setComponentOrientation.
- size: a,b width/height each 0..40; gap: a,b horizontal/vertical gaps each -3..5.
- prefer/minimum: a=ID, b,c requested width,height 0..12. Actual setPreferredSize/setMinimumSize; detached synthetic components can be edited.
- layout: Container.doLayout, applying stock BorderLayout now.
- reset: restore fresh seed, dimensions, bounds; noop: observe.

Missing attached ID for remove/visible and invalid position after removal are wrapper guards with unchanged state. These are not claims about unchecked Swing/AWT exceptions. Ready true certifies stage observations, including a guarded operation.

View {id,fixture,stage,metric,target}. Stage0 initial, later operation result. Old target locks reference, candidate target locks choice0, soft contributes to tie-break. At least one hard view, maximum 60. Select state for entire stage.

Public API observations: actual Container order; visibility flags for all nine; last declared slot per ID (including detached); getConstraints(component); raw getLayoutComponent(slot); orientation-sensitive getLayoutComponent(container,absolute); active slots (resolved owner if visible, else null). Current size/insets/gap/orientation, preferred/minimum sizes and resulting layout preferred/minimum, current bounds of all nine components and guard result. Derived registered/unregistered, shadowed absolute, hidden shadowed absolute, visible unplaced, hidden effective, stale unplaced rectangle IDs, negative/zero bounds, state and slot/bound differences, layout eligibility and inactive rectangle retention. Output hex is canonical JSON evidence bytes, size_bytes counts them.

The relative owner takes precedence before visibility filtering in this JVM. A hidden PAGE_START continues to resolve NORTH to that owner, but neither it nor the visible absolute NORTH is active. Removing the relative owner allows registered absolute NORTH again. Old component bounds are not automatically cleared by slot replacement, hiding, removing or switching orientation. “Retained unplaced rectangle” means nonzero recorded bounds for an attached currently ineligible component, not an assertion of screen overlap, actual painting or visibility. The flag is isVisible, not isShowing.

Explicit layout allocates north/south requested preferred height, east/west preferred width, and center remaining width and height in the inset-adjusted content rectangle, with gaps only for participating side components. The public preferred/minimum layout dimensions are separate from rectangle allocation. Minimum sizes contribute to minimumLayoutSize, not this layout's chosen component bounds. Small content size can yield negative dimensions and negative gaps can produce mathematical overlap; observations are signed coordinates on the tested Java runtime, not a statement about rendered pixels. We do not normalize negative or stale rectangles or infer another layout pass.

The objective lexicographically minimizes changed choice sites, changed view values versus proposed (hard/soft), then choice vector. All candidates at the first feasible depth evaluated. Cap 1..10000 (default 10000); incomplete depth, runtime/native discrepancy, invalid reference or infeasibility yields HOLD without export. No arbitrary Java repair. Codes 0 success, 3 HOLD, 2 schema/output/check error.

## Relationship and limits

BorderLayout already provides relative/absolute constraint precedence and standard sizing. This tool adds bounded synthetic migration constraints, independent numerical/structural oracle, replay and exact receipt. GridLayoutReceipt concerns equal grid cells and row/column counts; CardSwitchReceipt name/visibility transitions; ListSelectionReceipt logical selection; this checker concerns BorderLayout effective region ownership and retained rectangle behavior.

One synthetic, unrealized Container with fixed insets and nine inert Components, standard BorderLayout, horizontal LTR/RTL, synchronous operations. No actual UI windows, event dispatch/paint/focus, UI accessibility, custom size depending on actual bounds, custom layout or multiple parents, real application integration, overflow/extreme integer sizes, arbitrary file/network, or other JVM guarantee. Native negative/stale values and priority with mixed constraints are version-specific evidence where not guaranteed by the API. Test production integration separately.

Official references:
- https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/BorderLayout.html
- https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/Container.html
- https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/ComponentOrientation.html
- https://docs.oracle.com/javase/tutorial/uiswing/layout/border.html

See VALIDATION.md for measured totals and reruns; README.ja.md Japanese guide; MIT with retained notices in LICENSE.
