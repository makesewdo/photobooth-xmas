# Christmas photo booth

A phone-based party photo booth for "Merry Christmas from the EI team". It prints strips on Bluetooth thermal printers (C9 / MXW01 / C19, 384 dots wide). It's a separate copy of the Halloween booth (`makesewdo/photobooth`), which is unchanged.

- Booth: https://makesewdo.github.io/photobooth-xmas/ (Chrome on the OnePlus 8T)
- Phone remote: https://makesewdo.github.io/photobooth-xmas/remote.html (Safari on the iPhone SE)
- Photo wall: https://makesewdo.github.io/photobooth-xmas/wall.html (any browser on a big screen)

## What's new compared with the Halloween booth

- **Virtual backdrops.** People are cut out of the live camera picture and placed in front of a Christmas scene that the code draws. There are seven styles: Snowy night, Fairy lights, Cosy lounge, Candy cane, Northern lights, Kiwi summer (pōhutukawa beach) and Baubles. Each one is drawn from a random seed, so every strip can get a fresh version.
  - Setup screen → **3 · Backdrop**: pick **Random** (a different scene for each photo by default, or one per strip), a fixed style, or **Real background**.
  - The **Backdrop** button on the booth screen lets guests choose a scene for their own strip. It goes back to the standing choice afterwards.
  - **Fade the backdrop on the print** (default 40%) keeps faces readable on thermal paper. The saved colour photos keep the full backdrop.
  - The person cut-out is MediaPipe Selfie Segmentation (Apache-2.0). It's served from `vendor/selfie_segmentation/`, so it doesn't rely on another website. If it fails to load, the booth falls back to the real background.
- **Strip:** two photos by default, "Merry Christmas" / "from the EI team" / "Christmas 2026", a tree, a gift, snowflakes and stars in the header, holly on the photo corners, and a candy-cane border.
- **Separate from the Halloween booth:** the remote peer prefix is `eixmas-booth-`, and the settings, printer memory, remote code and photo store (`xmas-booth-photos`) use their own names. Both pages live on makesewdo.github.io, so they would otherwise share them. Photos save as `xmas-booth-<UTC time>-N.jpg`.
- **Strip copies:** every strip is also kept as `xmas-strip-<UTC time>-N-colour.jpg` (full colour, 4× size) and `-print.png` (the exact thermal print, enlarged 4×). Setup → Strip text → **Copies of each strip** turns this off or keeps colour only. Strips are saved even when printing is off.

Everything else (printer protocols, print queue with timeouts and resume, IndexedDB photo store and auto-save, wake lock, hold-to-exit, wave-to-start) is carried over from the Halloween booth.

## Photo wall (wall.html)

A snowy night scene for a TV or projector, headed with the strip's own text ("Merry Christmas / FROM THE EI TEAM"). It connects to the booth with the same 4-digit code as the phone remote. Each new colour strip appears big in the middle ("Just taken!") for a few seconds, then gets taped on somewhere across the scene at a random angle, in the emptiest spot it can find. Strips overlap a little once the board fills up, and shrink in steps as more arrive.

- The booth sends strips at 640 px wide. A wall that connects late, or reconnects, is sent every kept strip it doesn't have yet.
- The wall keeps its own copy of the strips in its browser, so a reload keeps them. **Clear the wall…** starts afresh, and cleared strips never come back, even if the booth still holds them.
- **Show** limits the wall to the latest 40, 24 or 12 strips if it gets crowded.
- The controls and cursor hide after 5 seconds without mouse movement, and the screen is kept awake.

## Lettering

Playfair Display (italic) for headings, Montserrat for everything else, from Google Fonts.

## Two printers

The setup screen has a card for **Printer 1** and **Printer 2**, each with its own Connect, Test print, Disconnect and Darkness. Strips go into one shared queue, and each strip goes to whichever printer is free, so two printers roughly halve the wait. If a printer fails mid-strip, that strip goes back to the front of the queue and the other printer prints it; the failed printer is marked as needing attention until it's reconnected. **Clear print queue** stops both at once. One printer on its own works exactly as before.
