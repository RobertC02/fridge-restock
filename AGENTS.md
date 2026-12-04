# Bottling Up: handoff for Codex

This is a phone app for the end-of-night job at a pub. Staff call the job "bottling up" or "bottles close". Before close, the bar's bottle fridges are restocked from the stockroom.

The owner uses it on an iPhone, saved to the home screen, while doing the job. **Your main task is to make the screens easier to use.** The owner thinks the layout and controls could be much better. They specifically said the **grab mode controls are bad**.

## How to find it

| What | Where |
|---|---|
| Live app (open on a phone) | https://robertc02.github.io/fridge-restock/ |
| Code | GitHub `RobertC02/fridge-restock`, branch `main`. Local copy is `X:\FridgeRestock` |
| Screenshots of every screen (375×812, dark mode) | `handoff/` in this repo |

The owner's iPhone has the app saved to its home screen, where the icon is still labelled "Restock". When it has signal it loads the newest version. A service worker keeps a saved copy so the app still opens offline. Signal in the pub is patchy.

## How the job works (what the app is for)

1. **Count** (`handoff/1-count.jpg`): go fridge by fridge and shelf by shelf. For each row of bottles, tap how many are missing.
   - Every row starts as "Full" (0 needed), so the user only touches the rows that are short.
   - Rows holding 12 bottles or fewer get a grid of number buttons. Bigger rows get a − / + / +N / Full stepper.
   - Several rows of the same product on one shelf share one card.
   - The sticky header holds a row of fridge buttons and a row of shelf buttons (jump to a shelf), so both stay on screen while scrolling.
2. **Pick list** (`handoff/2-pick-list.jpg`): everything short, added up and sorted in the order you walk through the stockroom.
   - The buttons at the top choose which fridges the list covers (all of them, or any mix).
   - A switch sorts the list in stockroom order or biggest amounts first. Grab mode follows the same order.
   - Tap an item to tick it when it's in the crate. Tap its number to record a part amount, for when the crate is full.
   - "Out of stock" hides an item until it's marked back in stock.
   - Ticks are stored per fridge, so they carry across when the fridge choice changes.
3. **Grab mode** (`handoff/3-grab-mode.jpg`): a full-screen overlay that shows one item at a time and reads it aloud. It shows a bottle picture, name, a big quantity and which fridge it's for.
   - Tapping anywhere marks the item grabbed and moves to the next.
   - The bottom bar has Back, Repeat, Mute, Skip and Stop.
   - AirPods presses step through the list. That only works while the page loops a silent audio clip, and the loop pauses the user's music. Mute turns off the voice and the loop.
4. **Setup** (`handoff/4-setup.jpg`, `handoff/5-setup-fridge-open.jpg`) contains:
   - the fridge plans (shelves, rows, the product in each row, bottles per row)
   - the stockroom walking order, with optional case sizes
   - the voice choice and speed
   - "Get latest fridges", which pulls `docs/fridges.json`
   - copy/paste backup

The header on every screen has Undo, plus a "N to grab" pill that opens the pick list. The bottom tabs are Count, Pick list and Setup, placed for thumb reach.

## What the owner wants from you

- **Grab mode controls.** The owner didn't say exactly what's wrong, so ask them, or propose a design and check it with them. Here's what I can see:
  - The five bottom buttons are small (44px), grey and all the same weight. Mute sits among the navigation buttons, and Stop sits right next to Skip.
  - The main action, "tap anywhere when it's in your crate", is only explained by small grey text.
  - There's no way to record a part amount in grab mode (crate full). The user has to stop and use the pick list.
  - Back quietly un-ticks the previous item.
  - It's used one-handed, walking, in a dim stockroom, often with a crate in the other arm.
- **General UI/UX polish** across Count, Pick list and Setup. It must stay fast to use one-handed in a dark bar at closing time: big tap targets, few taps, nothing that can wipe a half-done list by accident.
- **Open question:** the header pill counts bottles left ("21 to grab"), while the Pick list tab badge counts products left ("2"). They may want those to match.

## Hard rules (please keep these)

- **Don't lose the user's data.** Everything lives in `localStorage` under the key `fridge-restock-v2`, in one state object `S`. They may be halfway through a list when an update arrives.
  - Never rename the key.
  - Never drop or reshape fields without a migration. There's an example migration (old `picked`/`part` ticks) just before the final `render()` call.
  - Fields:
    - `products`, `fridges` (ids `fridge-1`…`fridge-4` must stay)
    - `counts` {rowId: bottles present}
    - `got` {productId: {fridgeId: n}}
    - `oos`, `scope`, `tab`, `fridge`, `mute`, `sort` ('big' = biggest amounts first on the pick list), `voice`, `rate`
- **Never tell the user to delete and re-add the home-screen app.** iOS deletes its storage when you do.
- **No build tools, frameworks or paid services.**
  - The owner has no Mac and won't pay for anything.
  - It's one hand-written HTML file with inline CSS and JS. Keep it that way.
  - Google Fonts (Barlow, Barlow Condensed) is the only external resource.
- **Must work offline** and on iOS Safari as a home-screen app. Respect the safe-area insets, which are already handled in `.top`, `.tabs` and `.grab`.
- Light and dark themes come from CSS tokens on `:root`. Dark is the one actually used. Keep both working.
- Keep the wording plain and the work's own words: "bottling up", "pick list", "grab".

## Code map

- `app.html` is **the only source file to edit.**
  - CSS sits at the top.
  - Then the markup: header, `main#main`, `nav.tabs`, `div#grab`.
  - Then one script containing:
    - state `S`, `save()`, the `ui` object for screen-only state
    - helpers (`pickList()`, `need()`, `grabbed()`, `setGrabbed()`)
    - render functions: `renderCount`, `card`, `renderPick`, `pickItem`, `renderSetup`, `renderGrab`
    - `render()`
- Taps go through one click handler on `document`. A button with `data-act="name"` runs `acts.name(button)`, wrapped in `apply()`.
  - `apply()` saves, pushes an undo snapshot if the data changed, and re-renders.
  - Returning `false` from an act means nothing changed.
- Inputs use `data-ch` the same way, through the `changes` handlers on the `change` event.
- Two-tap confirm for destructive buttons: `armBtn()` / `armed()`.
- Drag to reorder in Setup is pointer-event code near the end of the script (`.handle`, `dragPlace`, `dragEnd`).
- `build.ps1` writes `docs/index.html`, which is the `<head>` meta tags plus `app.html`.
  - Run `powershell -File build.ps1` after every change. **Don't edit `docs/index.html` by hand.**
- `docs/sw.js` is the service worker.
  - The page is network-first with a 3-second fallback to the saved copy.
  - `fridges.json` always comes from the network.
  - Images and fonts come from cache, refreshed in the background.
- `docs/fridges.json` holds the real fridge plans and stockroom order. Edit it directly.
- `docs/img/<productId>.jpg` holds the bottle pictures.

## Test and ship

1. Serve `docs/`:
   ```powershell
   npx http-server X:/FridgeRestock/docs -p 8643
   ```
   Open http://127.0.0.1:8643/ at 375×812. Use 127.0.0.1, not localhost.
   - Empty storage loads a half-done example night, so every screen has content.
   - The service worker won't register locally. Test offline on the live site.
2. Check every screen in dark and light mode, and check the long fridge names fit.
3. **Before every push**, tag the version that's live now so it can be restored:
   ```bash
   git fetch && t=backup-$(date +%Y-%m-%d-%H%M) && git tag $t origin/main && git push origin $t
   ```
4. Commit `app.html` and `docs/index.html` together, then push to `main`. GitHub Pages publishes `docs/` in about a minute. The phone picks it up the next time the app opens with signal.
