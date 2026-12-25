# FPVTrace support site plan

Build a single static page for pilots setting up FPVTrace on iPhone. The page should help them connect over Backpack Wi‑Fi, get live telemetry, and diagnose a missing stream. Use the app as the source of truth for colors, screenshots, and settings labels.

## Page layout

1. **Header and overview.** Use the FPVTrace wordmark, with anchors for Setup and Troubleshooting. Lead with “FPV telemetry on your iPhone” and include **Set up Backpack Wi‑Fi**. Use Apple’s official App Store download badge and link it once the product page URL is available.
2. **Backpack Wi‑Fi setup.** Show the signal path, required hardware, exact setup steps, and what success looks like in Live. Include **Try Demo** for people without hardware.
3. **Screenshots.** Lead with the 3D flight curtain in **Follow** mode, then show Live, Charts, and Radar. Use short captions and descriptive alt text and export responsive images.
4. **Troubleshooting and support.** Provide short expandable answers for “No Backpack found” and “GPS missing.” Link to the app repository. Ask for app version, iOS version, radio and Backpack firmware, selected source, and the displayed status. Keep WebSocket simulator setup in the development docs.

Use these iPhone Demo captures on the page.

| Screenshot | Suggested alt text |
| --- | --- |
| [3D Follow hero](assets/fpvtrace-3d-follow.webp) | A translucent 3D flight trail changes color with altitude above the map in Follow mode. |
| [Live summary](assets/fpvtrace-live.webp) | Live battery voltage, current, radio link quality, and altitude readings. |
| [Radio charts](assets/fpvtrace-radio-charts.webp) | A 30-second chart of radio signal strength and link quality with a selected sample. |
| [Offline Radar](assets/fpvtrace-radar.webp) | A radar plot showing the aircraft’s trail, direction, and distance from Home. |

## Connection guide

### Backpack Wi‑Fi

**Signal path** Aircraft → ExpressLRS radio → TX Backpack → Wi‑Fi / UDP → FPVTrace

1. Start with a telemetry-enabled ExpressLRS radio and a compatible TX Backpack. The Wi‑Fi menu option arrived in ExpressLRS 3.5.0, and CRSF forwarding over UDP requires TX Backpack firmware 1.5.6 or newer. In the radio’s ExpressLRS Lua menu, choose **Backpack → Telemetry → WiFi**. [ExpressLRS Lua guide](https://www.expresslrs.org/quick-start/transmitters/lua-howto/#backpack)
2. Join the Backpack’s Wi‑Fi from the iPhone or connect both devices to the same Wi‑Fi network. In the iOS build, open **Settings → Connection**, set **Source** to **Backpack Wi-Fi**, and match the app’s **UDP port** to the Backpack’s configured **MAVLink Send Port**, which defaults to `14550`.
3. Allow **Local Network** access, tap **Listen for Backpack**, and choose the sender when it appears. Open **Live** and look for **Receiving telemetry**. If no sender appears, check permission, network, port, firmware, and whether the radio is receiving telemetry from the aircraft.

The checked-in iOS configuration lacks the multicast networking entitlement used for UDP broadcast reception. Describe Wi‑Fi as pending verification until a signed build on a physical iPhone receives telemetry from a real Backpack. Test the Backpack access point and shared-network setups before listing both as supported. [Apple local network privacy guide](https://developer.apple.com/documentation/technotes/tn3179-understanding-local-network-privacy#Multicast-operations)

Backpack Wi‑Fi requires a native iOS build. **Try Demo** on the Live screen runs on the phone without radio hardware. GPS views depend on GPS data from the aircraft when a hardware source is active.

## Visual direction

Use a compact masthead, faint square grid, thin panel borders, and monospace styling for telemetry paths and firmware values. Make the hero wide enough for text and a phone capture on desktop. Stack the image and content on narrow screens. Use system fonts and follow the visitor’s light or dark appearance preference.

| Role | Light | Dark |
| --- | --- | --- |
| Page background | `#f2f2f7` | `#000000` |
| Panels | `#ffffff` | `#1c1c1e` |
| Primary text | `#151719` | `#ffffff` |
| Secondary text | `#50535a` | `#aeaeb2` |
| Green accent | `#176344` | `#82e7ad` |
| Green tint | `#e4f5eb` | `#18382a` |
| Warning | `#925000` | `#ffb34e` |

These colors come from `../fpvtrace/src/theme-palette.ts`. Pair status colors with text, verify contrast in both themes, and use visible focus indicators and native expandable sections.

## Implementation and deployment

1. Build `index.html`, `style.css`, and `assets/` with semantic HTML and CSS. Use relative paths for site assets so the page works under a GitHub Pages project path. Provide a descriptive page title and description.
2. Create the GitHub repository and publish the default branch from its root using **Settings → Pages → Deploy from a branch**, with a `.nojekyll` file for the static site. Assuming `jettify/fpvtrace-web`, the expected address is `https://jettify.github.io/fpvtrace-web/`. [GitHub Pages publishing setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
3. Verify that the published page loads under `/fpvtrace-web/`, every asset and link resolves, the screenshots and guide read well in mobile Safari and desktop browsers, and the setup sections work by keyboard. Publish the Wi‑Fi guide with its verification status until the iOS broadcast test passes.

## Items to verify before launch

- Public App Store or TestFlight destination, if available, and the public support channel.
- Native iOS broadcast reception using actual TX Backpack hardware and the signed build.
