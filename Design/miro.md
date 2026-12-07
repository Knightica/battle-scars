# Miro

**Use for:** Boards (plans, flows, workshops) built from Claude through the claude.ai Miro connector, and reading someone else's board as text.
**Status:** Active

## Setup & access

- claude.ai Miro connector. Sign in with `/mcp` > claude.ai Miro, using the account that owns the board.
- Read `canvas_get_canvas_composer_skill` first (step `design` or `edit`, then `dsl`). Boards are written as SVG through `canvas_create_from_svg` and `canvas_update_from_svg`.

## Scars & gotchas

- **Images made with `image_create` cannot be moved into a frame afterwards** - `canvas_update_from_svg` rejects it with "target parent is not the actual parent, consider re-attachment instead". Creating with `?moveToWidget=<frame>` on the board URL did not parent them either: auto-placement shifted the batch off to the side as loose items. What works: upload once (`image_get_upload_url`, PUT, `image_create`), read the `resources/images/<id>` number from the image href in the result, delete the loose image, then build the frame and its images in ONE `canvas_create_from_svg` call with `<image href="resource://<id>">` inside the frame group.

- **`image_create` x/y are the image center, while canvas SVG x/y are the top-left corner** - Don't mix them up when you place images.

- **SVG uploads work** - `image/svg+xml` is accepted, so brand icons can be generated locally and stay sharp at any zoom.

- **Reading someone else's board as text, without an app or connector** - Miro has a read-only accessible outline. Its toggle is a hidden `div[role="button"]` titled "Enhance accessibility support"; a normal click did not turn it on, but focus + click + an Enter keydown from page JavaScript did. Then the container around the "Accessible Board Overview" label holds every object's text in board order (frames, shapes, stickies), without the arrows. The browser-automation JavaScript tool cut each result at about 1,000 characters, so keep the text in a page variable and read it in slices. Installing an app or the Miro connector into someone else's team would be a change to their system; this needs only view rights.

- **An invite sent to an address other than the signed-in account fails silently** - The Accept link just opens your own dashboard, with no prompt to switch account. Check Settings > Profile for the signed-in email and sign in with the invited one.

- **Joining someone else's team shows all of that team's boards in your recents** - Other projects included. Open only the board you were invited to. On the Free plan only 3 boards stay editable; the rest show "View-only" in the list.

## Conclusions / best practices

- For a finished presentation, a polished HTML deck beat Miro. Use Miro for collaborative sketching, not for a finished pitch.
