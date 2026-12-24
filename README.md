# Badge Designer

Upload a photo, place it on the back of a 3D-printed badge holder, erase the background,
add a name, and send the design to the shop. Photos stay on the customer's device until
they tap **Send my design**.

- `app.js`, `index.html` are the page. `badgecore.js` turns the photo into four print colors and flat inlays.
- `order/config.js` holds the shop name and the order inbox address. While `orderUrl` is empty the page
  shows the owner's Save buttons. Add `?preview` to see the customer version, or `?owner` for the tools.
- `server/Code.gs` is the order inbox (Google Apps Script). It checks each order, builds the 3MF, saves it
  in Drive under "Badge Orders" and emails the owner. It also serves the separate keychain shop.
- The holder shapes (`holders.json`, `badge-private.json`) are private and never in this repo. The page
  only carries the outline of the badge back.

Credits: fonts from Fontsource (SIL OFL); three.js, opentype.js, fflate, ONNX Runtime Web (MIT);
earcut (ISC); Clipper (Boost); U2-Net (Apache 2.0).
