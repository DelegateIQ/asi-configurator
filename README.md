# ASI cart configurator concept

Interactive endodontic cart configurator prototype created for an ASI sales demo. Built with vanilla JavaScript and Three.js; all runtime assets are included. No backend, analytics, API keys or build step is required.

Demo: https://asi-configurator.vercel.app

Source: https://github.com/jakobkjerstad/asi-configurator

## Preview

From this directory run:

```sh
python3 -m http.server 4173 --bind 127.0.0.1 --directory dist
```

Open http://127.0.0.1:4173. Serve over HTTP; ES modules do not work by double-clicking index.html.

## Included

- Interactive Three.js 3D cart, full rotation, drag orbit, zoom, front/back and auto rotation
- Classic / Designer concept chassis, four finishes, equipment modules, monitor, storage and side tray
- Animated running estimate and itemized downloadable text summary
- Responsive layout and keyboard rotation / zoom controls

## Demo boundaries

All prices are invented demonstration figures. The procedural model is illustrative, not ASI CAD; finishes, compatibility and equipment packages are not confirmed. This is not a quote, order submission or clinical configuration tool. Selections last for the current page session. No client or prospect communications are sent.

Public reference: https://asidental.com/products/advanced-delivery-systems/

Before production: obtain approved ASI CAD/GLB assets, brand files, pricing, configuration rules and quoting requirements. Choose hosting and disclose provider pricing, recurring/usage fees and limits before activation. The existing demo is hosted on Vercel. This repository does not configure automatic deployments or paid services.

## Verification

`node verify.cjs` checks pricing transitions and summary generation with a minimal DOM stub. This does not verify visual rendering. `node --check dist/app.js` validates JS syntax.

Three.js r170 is vendored under its MIT license.

## ASI brand update

The interface uses ASI's official website logo, downloaded unchanged from https://asidental.com/wp-content/uploads/2021/11/asiweblogonew.jpg. Brand teal #006a6e and deep teal #00484c were verified in the site's public theme stylesheet on 2026-10-19. The dark 3D workspace and white control panel are a proposed configurator design, not an existing ASI product. Asset use is for this requested ASI pitch concept.

## Interactive upgrade

Equipment additions and removals animate in 3D. Selecting equipment or storage guides the camera; dragging or using view controls takes over immediately. Drawer fronts can be clicked to slide individual drawers open; equivalent labeled buttons support keyboard access. Clicking an installed instrument focuses its configuration card. Build review closes drawers and displays a slow rotating preview with a pause control. The PNG export includes the configured cart, official logo, itemized estimate and demo limitations. Reduced-motion preference disables automatic reveal rotation and guided animation; explicit rotation controls remain available.

An isolated headless Chrome check now verifies actual WebGL rendering, drawer state, instrument add/remove, pricing, final reveal, PNG download, mobile overflow and absence of JavaScript errors. Desktop/mobile screenshots and the generated export were visually inspected. For optional browser checks, install Playwright locally with `npm install --no-save --package-lock=false playwright`, have Google Chrome installed, start the preview server above, then run `node browser-check.cjs`. Screenshots and the PNG export are written to the operating system temporary directory.

## Source layout and rights

`dist/` contains the editable source, despite its directory name: `app.js` implements the configuration and procedural 3D model, `style.css` styles the interface, and `index.html` provides the page. `dist/vendor/` contains Three.js and its MIT license.

ASI names and logo belong to their respective owners and are included as references for this demonstration. No license to those brand assets is granted. No general open-source license has been assigned to the original demo code.
