VELOCITY X - standalone HTML5/WebGL build
Public HTTPS build: https://phemanth790-oss.github.io/velocity-x/

RUN
1. Extract velocity-x.zip.
2. Open index.html in a current desktop or mobile browser with WebGL 2 support.
   The game is bundled in this HTML file; no separate asset folder is required.
3. Choose Drive for free roam or Aurelia Street Sprint for the featured event.

CONTROLS
Keyboard:
  Accelerate / brake: W / S or Up / Down
  Steer: A / D or Left / Right
  Handbrake: Space
  Boost: Shift
  Camera: C     Reset car: R
  Map: M        Enter event: E
  Pause: Esc

Touch:
  From the menu open Settings > Touch controls > On, then Drive.
  Use the on-screen steering slider, GAS, BRAKE, DRIFT and BOOST buttons.
  Camera and Reset are also available on screen.

PLATFORMS AND TEST STATUS
Requires a browser with WebGL 2 and a working graphics driver. Tested in
Chromium 150 on Windows with WebGL 2 on Intel UHD Graphics:
keyboard driving, car reset, Low graphics, event restart, and simultaneous
touch steering/throttle in 390 x 844 touch emulation all worked.
Touch testing used desktop hardware with mobile emulation; no physical phone
or tablet has been tested. Firefox, Safari, and other hardware have not been
independently validated. Gameplay approval remains pending.

GRAPHICS / STARTUP
Settings > Graphics > Low is the built-in reduced-graphics option (the game
labels it best for phones and older laptops). Select it after the game loads
and before driving on a constrained device.
WebGL 2 is required; Low graphics cannot help when the browser cannot create
a WebGL 2 context. The export does not automatically retry a failed startup
at lower quality. If the startup warning appears, enable browser hardware
acceleration, update the browser/graphics driver, or try a WebGL 2-capable
device. This package has not been validated on a GPU-less browser.

ASSET AND SOURCE LICENCES
See LICENSES.txt. The game's own Settings screen provides asset credits, but
the export does not identify every model file or state a licence for its
original game code. The publisher has confirmed authorization for this public
release; some per-asset provenance/licence details remain unverified. This
does not grant a general reuse licence; see LICENSES.txt.

ORIGIN
This is the standalone HTML export identified by the original README as
https://01a2ab56-17a0-739a-9acb-57748d0aca33.arena.site/
The Arena preview wrapper and badge are not included.
