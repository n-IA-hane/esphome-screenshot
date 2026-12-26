# ESPHome Screenshot

![A ghost escapes an ESP32 display. The screenshot on the laptop catches it red-handed.](docs/images/screenshot-overview.png)

**The bug disappeared the moment you walked over. This time you have a picture.**

Take a screenshot of your ESPHome display on demand. Open the latest JPEG
in a browser or [show it in Home Assistant](#optional-home-assistant-capture-and-view-with-one-click). The image stays
available until the next successful capture.

**Stable release [2026.12.1](CHANGELOG.md#2026121)** requires ESPHome 2026.12.0
or newer, ESP-IDF and a network connection. For ESPHome 2026.12.0, use
Python 3.12 through 3.15. The default configuration uses PSRAM. For small
screens you can also choose internal memory.

## Control the screen from Home Assistant

[ESP Remote Desktop](https://github.com/n-IA-hane/esphome-lvgl-touch#quick-start)
pairs this component with **ESPHome LVGL Touch**. You see the ESP's own screen
in a dashboard card. Watch the assistant, swipe to Contacts and hold a name to
choose a number. The ESP runs the widget callbacks and sends back the result.

<p align="center">
  <a href="https://github.com/n-IA-hane/esphome-lvgl-touch">
    <img src="https://raw.githubusercontent.com/n-IA-hane/esphome-lvgl-touch/dev/docs/images/ws3-remote.gif" width="370" alt="ESP Remote Desktop showing the WS3 assistant, a swipe and the number picker">
  </a>
</p>

*The assistant frames come from the physical WS3. The contact list and call
are simulated with fictional numbers.*

Already using the [Template Image helper](#optional-home-assistant-capture-and-view-with-one-click)?
Keep the helper, display and screenshot component. For Live mode use this
repository's **dev** component and package together. Merge the touch package
into the same block.

```yaml
packages:
  screenshot: github://n-IA-hane/esphome-screenshot/packages/screenshot.yaml@dev
  remote_touch: github://n-IA-hane/esphome-lvgl-touch/packages/touch.yaml@dev
```

[Install the card](https://github.com/n-IA-hane/esphome-lvgl-touch#install-the-card)
and select your device and image. Live mode uses
[`take_screenshot_if_changed`](#refresh-only-changed-images) so an unchanged
frame keeps its ID. Input is optional. Only add it to displays you want to
operate remotely. The native API carries gestures and the HTTP endpoint
serves the JPEG. See [access and privacy](https://github.com/n-IA-hane/esphome-lvgl-touch/blob/dev/docs/GUIDE.md#access-and-privacy).

## Why use `lvgl_id` for a framebuffer screenshot?

**`lvgl_id` tells ESPHome which UI you want to capture.** During code generation,
ESPHome checks which displays are attached to that LVGL instance and chooses
how to capture the image based on what their drivers support.

- **Framebuffer readback, for example on a P4 with a compatible MIPI DSI driver.**
  If exactly one attached display advertises public RGB565 readback, the
  screenshot copies the driver's last frame without asking LVGL to redraw.
  This preserves video drawn directly into that frame and works even while
  LVGL is paused.
- **LVGL redraw, for example on the S3 SPI display below.** If no attached
  display offers readback, the screenshot requests a full LVGL refresh.
  It captures the normal, top and system layers and any video shown as an
  LVGL image. Content drawn outside LVGL is absent. Resume LVGL before
  capturing. This method requires partial rendering in `RGB565` or
  `RGB565_SWAPPED` with no display offsets.

### Multiple displays and older P4 configurations

If several displays on the same LVGL instance offer readback, specify the
display ID with `mipi_dsi_id` instead of `lvgl_id`. Use only one selector.
The deprecated `mipi_dsi_id` option also works without LVGL when the selected
display supports readback. Otherwise, exactly one LVGL instance must use it.

For either selector, `rotation` applies only to the JPEG. The default `0`
keeps the screen's logical orientation. Choose `90`, `180` or `270` for an
additional turn, even if the display already has a rotation configured.

## Add to an existing firmware

This [S3 example](examples/lvgl-s3.yaml) uses an LVGL instance named `lvgl_ui`.

```yaml
external_components:
  - source:
      type: git
      url: https://github.com/n-IA-hane/esphome-screenshot
      ref: main
      path: esphome/components
    components: [esp_screenshot]

esp_screenshot:
  id: screen_capture
  lvgl_id: lvgl_ui  # ID of your existing LVGL component
  path: screen
  quality: 85
  max_jpeg_size: 65536  # Bytes per JPEG slot; increase if encoding overflows
  capture_id:
    name: Screenshot ID
  capture_status:
    name: Screenshot status

button:
  - platform: template
    name: Take screenshot
    icon: mdi:monitor-screenshot
    entity_category: diagnostic
    on_press:
      - esp_screenshot.capture:
          id: screen_capture
```

The [P4 example](examples/p4-mipi-dsi.yaml) uses `lvgl_id: ui` and reserves
262144 bytes per JPEG slot. Keep your existing display driver. If it provides
`copy_frame_buffer_rgb565` and advertises readback, no extra setting is needed.

### Capture a large MIPI DSI panel at half size

For a 1280 × 800 display, a full RGB565 snapshot needs 2,048,000 contiguous
bytes before JPEG compression. Reducing the JPEG quality cannot shrink that
snapshot. A driver with half-resolution readback can copy the composed frame
straight into a 640 × 400 buffer, including video drawn outside LVGL.

With the **dev** screenshot component and a compatible MIPI DSI driver, add
these settings to your existing `esp_screenshot` block.

```yaml
esp_screenshot:
  id: screen_capture
  lvgl_id: ui
  capture_scale: 2
  preallocate_buffers: true
  max_jpeg_size: 262144
```

`capture_scale` defaults to `1` for full size. The only other value, `2`,
halves both dimensions. The selected display must advertise
`copy_frame_buffer_rgb565_half` and both dimensions must be even. ESPHome
rejects this option for LVGL redraw and drivers with only full-size readback.
An additional rotation of 90 or 270 degrees produces a 400 × 640 JPEG.
The panel and touch coordinates keep their original resolution. A remote
viewer can read `id(screen_capture).get_capture_scale()` in an ESPHome lambda
to convert image coordinates to logical pixels after undoing any extra rotation.

At this size the default preallocation reserves 1,036,288 bytes at boot
for RGB565 and both JPEG slots. Frequent captures reuse these buffers.
This avoids requesting a large contiguous block after camera or audio use.
Check that other features still have enough room when first activated.

With `preallocate_buffers: false`, on-demand capture needs 512,000 contiguous bytes for RGB565
and 262,144 bytes for the JPEG writer, or 774,144 bytes total. The worker,
encoder and previously published JPEG are additional. A rejected capture
preserves the last image and its ID.

### Trigger a capture

Use the button above or include [the screenshot package](packages/screenshot.yaml).
The package adds **Take screenshot** and the `take_screenshot` native API
action. It defaults to `screen_capture`. Pass `screenshot_id` if your component
uses a different ID. Set the selector, `capture_id` and `capture_status` under
`esp_screenshot` in the main YAML.

A local button or another automation can call `esp_screenshot.capture` directly.
The action requests capture and returns immediately. **The Screenshot ID changes
only after a JPEG is successfully published.** A busy or failed capture preserves
the preceding image and its identifier. The optional Screenshot status sensor
shows `No screenshot` after startup, `Capturing`, `Ready`, `Busy` or `Error:`
followed by the failure reason. Errors are also reported in the ESPHome log.

## Optional Home Assistant, capture and view with one click

The **Take screenshot** button and the two sensors appear through the existing
ESPHome integration. Use Home Assistant's built-in **Template Image** helper
to display the JPEG. This uses the composed capture and leaves the device's
camera available for its normal purpose. No custom Home Assistant integration
or separate image server is required.

1. Open **Settings > Devices & services > Helpers > Create helper > Template >
   Image**. Name it **Screen screenshot** and optionally attach it to the
   existing ESPHome device.
2. Set its **URL** to the following template, replacing the host and sensor
   with your device's values:

   ```jinja
   http://screen.local/esp_screenshot/screen/image.jpg?capture={{ states('sensor.screen_screenshot_id') }}
   ```

3. Under **Additional options**, set **Availability** to:

   ```jinja
   {{ has_value('sensor.screen_screenshot_id') and states('sensor.screen_screenshot_id') != '' }}
   ```

   The helper can be created before taking the first screenshot. Until a JPEG
   exists, it is unavailable and Screenshot status shows `No screenshot`.
4. Add this standard **Picture Glance** card, selecting your actual image,
   button and status entity IDs:

   ```yaml
   type: picture-glance
   title: Screenshot
   image_entity: image.screen_screenshot
   fit_mode: contain
   entities:
     - entity: button.screen_take_screenshot
       icon: mdi:camera
       show_state: false
       tap_action:
         action: perform-action
         perform_action: button.press
         target:
           entity_id: button.screen_take_screenshot
     - entity: sensor.screen_screenshot_status
       show_state: true
   ```

Press the camera icon to take and display a fresh screenshot. The successful
capture changes Screenshot ID, which changes the helper's URL and invalidates
its cached image. The card updates from the image entity's state change.
Repeated reads use the cached JPEG; they do not request another capture. A failed
capture keeps the last successful image visible and shows its error in the
status sensor. After a device restart, take a new screenshot to populate the
device's empty image store.

![A real LVGL screenshot shown in Home Assistant's native Picture Glance card](docs/images/esp-screenshot-home-assistant.png)

_The actual Home Assistant card after pressing the native ESPHome screenshot
button. This JPEG came from a physical S3 device through the LVGL capture
backend, using the public `f_off` assistant artwork. Template Image and Picture
Glance are built-in Home Assistant features; `Ready` is the device's capture
status._

For YAML-managed helpers, the equivalent configuration is:

```yaml
template:
  - image:
      - name: Screen screenshot
        unique_id: screen_screenshot
        availability: >-
          {{ has_value('sensor.screen_screenshot_id') and states('sensor.screen_screenshot_id') != '' }}
        url: >-
          http://screen.local/esp_screenshot/screen/image.jpg?capture={{ states('sensor.screen_screenshot_id') }}
```

The image is fetched by Home Assistant and served to the dashboard through its
image proxy. There is no periodic image capture or image-fetch polling. Use the
image entity directly in the card, as above, so Home Assistant adds its image
state to the browser URL for cache invalidation.

### Refresh only changed images

The optional package also exposes `take_screenshot_if_changed`. Use this
action for a visible remote panel. Each request captures and encodes the
screen locally. The worker compares the JPEG bytes with the current image
before publishing. An identical image keeps its capture ID, so a Template
Image helper can reuse its cached image. The ordinary screenshot action
still forces a fresh ID. Neither action writes an image archive.

For a custom action, set `only_if_changed: true` next to `id` under
`esp_screenshot.capture`. Keep requests sequential and stop when the
viewer closes. Display refresh and software encoding still cost CPU time.

### Authenticated HTTP endpoint

If web server authentication is configured, the screenshot endpoint inherits
it. Template Image has no dedicated HTTP authentication fields. Use the built-in
**Generic Camera** integration for an authenticated endpoint:

1. Press **Take screenshot** once before adding Generic Camera, because its
   setup validates the JPEG.
2. Use the same templated URL above as **Still Image URL**. Leave **Stream
   Source** empty and enter the endpoint's **Username** and **Password** in
   their dedicated fields. Select the matching **Authentication** type under
   advanced options.
3. Enable **Limit refetch to URL change** in the integration's options after
   setup. Use its `camera` entity in a standard picture card alongside the
   same capture button and status sensor.

Generic Camera displays a changed JPEG on the frontend's next image request.
It does not trigger captures. Keep the endpoint's authentication enabled and
keep credentials out of URLs and dashboard configuration.

An explicit expired `capture` identifier receives HTTP 410 instead of a different
image under an old URL. Before the first successful capture the endpoint returns
HTTP 503.

## Resource ownership

With the default `preallocate_buffers: true`, setup reserves one RGB565
snapshot and two bounded JPEG slots. The worker, mutex and encoder workspace
are persistent. The software encoder runs in mono-task mode;
it does not use P4's hardware JPEG peripheral, so screenshot compression does
not take the video codec peripheral away from a call.

The raw snapshot is immutable during encoding. HTTP readers lease a published
JPEG slot until the synchronous response finishes. A later capture cannot
reuse a slot that a reader still owns. When both slots are occupied, another
capture returns busy instead of allocating more memory.

Use the output JPEG dimensions for `width` and `height`. With the default
preallocation, the image payload reservation is approximately

```text
width * height * 2 + 2 * max_jpeg_size bytes
```

LVGL capture additionally uses one coverage bit per pixel. The worker reserves
6144 bytes of PSRAM stack and retains its task control block in internal memory,
in addition to encoder state. PSRAM stacks use IDF's static-task API and must stay
out of cache-disabled routines. Example: a 360x360 screen with two 65536-byte
JPEG slots reserves 390272 bytes for image payloads,
plus 16200 bytes for LVGL coverage. Actual heap use includes the codec and RTOS
objects. JPEG size depends on content; an image exceeding `max_jpeg_size` fails
without replacing the last valid screenshot.

With `preallocate_buffers: false`, setup reserves the worker, mutex and encoder
workspace without allocating raw, coverage or JPEG image buffers. Each capture
first admits its complete temporary storage in the configured memory pool.
Insufficient memory rejects that request while preserving the preceding capture
ID, published JPEG and readers. Placement, resolution, quality and
`max_jpeg_size` remain unchanged; there is no fallback to a different heap.

For an LVGL capture, the additional image admission is
`width * height * 2 + ceil(width * height / 8) + max_jpeg_size` bytes. The largest
single block is `max(width * height * 2, max_jpeg_size)`. The MIPI provider does
not need the LVGL coverage map. Already published or leased JPEGs and persistent
encoder/worker storage remain part of the heap use measured before admission.
The diagnostic refusal reports the required total/largest block, measured
free/largest block and requested memory capabilities; a subsequent allocation
failure identifies its stage. A failed capture leaves the previous image ready
for readers, so use status and a changed capture ID to confirm freshness.

After encoding, raw pixels and LVGL coverage are released. Published or leased
JPEG data stays immutable; retired JPEG data is released after its final reader.
A private writer buffer can shrink before publication, while a failed shrink
keeps its original allocation. Peak image memory depends on the active capture
and retained JPEGs. This policy governs screenshot storage rather than reserving
RAM for future camera, audio or display allocations.

Capture and encoding are on demand. There is no periodic capture task, no
continuous framebuffer mirror and no encoder task created per request. The
LVGL backend requests a full refresh and copies its rectangles in the main
loop; this can briefly delay UI work. Exclude that requested-capture window
from continuous timing baselines. JPEG compression runs in the worker.

Output rotation is part of assembling LVGL's RGB565 rectangles. It uses
the same snapshot buffer and one pixel pass; 90 and 270 degrees swap the JPEG
width and height. With driver readback, the same additional rotation is passed
to the owner's copy API, without applying the panel rotation a second time.
Neither path enables the encoder's rotation option, which does not support
this RGB565 input format.

## Optional execution and memory tuning

The defaults request no core affinity and priority 1. The 6144-byte stack and
component-owned image buffers use PSRAM; the task control block stays in
internal memory. Include overrides only when tuning a measured workload:

```yaml
esp_screenshot:
  id: screen_capture
  lvgl_id: lvgl_ui
  task_core: any           # any, 0 or 1
  task_priority: 1         # FreeRTOS priority, 1 through 24
  task_stack_size: 6144    # Bytes, 4096 through 65536, multiple of 16
  task_stack_in_psram: true
  buffer_in_psram: true
  preallocate_buffers: true  # false admits image buffers only when capture is requested
```

`task_core: any` requests `tskNO_AFFINITY`; FreeRTOS can apply its normal FPU
affinity policy. A numeric value requests that core explicitly.

`buffer_in_psram` controls the raw snapshot, JPEG slots and LVGL coverage map.
It does not change allocations private to the vendor codec. Memory allocation
uses the requested capability explicitly. An unavailable block fails setup in
preallocated mode or rejects capture admission in on-demand mode; it never
silently consumes another memory pool. Choosing
internal image buffers can exhaust the memory needed by audio and display DMA.
`dump_state()` prints an on-demand diagnostic with free and largest blocks for
internal/DMA memory and free PSRAM, together with the configured worker
affinity, priority, stack placement and minimum free stack bytes.

## Local development and complete LVGL example

The component has its own [source history](SOURCE.md). The initial extraction
copied the four component implementation files without byte changes from Intercom commit `03436d6e433c6a4306f095fe4f1b01de389f0c2e`.
The original MIT license and [source hashes](SOURCE.md) are preserved. No Home Assistant Python package is needed
to develop or use this component.

[examples/lvgl-s3.yaml](examples/lvgl-s3.yaml) is a complete compile-only S3 example
with an official GC9A01A SPI display, LVGL, Wi-Fi and the native screenshot package.
Replace its display pins, model, PSRAM settings and Wi-Fi values for your hardware.
Its `local` source resolves `../esphome/components` from the example file, so it
works from a checkout without fetching Intercom.

For an existing local firmware the component source is:

```yaml
external_components:
  - source:
      type: local
      path: /path/to/esphome-screenshot/esphome/components
    components: [esp_screenshot]
```

The optional generic package can be included from the same checkout:

```yaml
packages:
  screenshot: !include
    file: /path/to/esphome-screenshot/packages/screenshot.yaml
    vars:
      screenshot_id: screen_capture
```

The dev package adds a template button and two native API actions for forced
and change-aware capture. Both use the same capture engine.
An ordinary automation can call `esp_screenshot.capture` directly instead.

For a remote checkout, use the Git source with `path: esphome/components` shown
above. The `main` branch tracks stable releases. For VoIP Stack 2026.12.1,
use the screenshot commit listed in its release source manifest.
Standalone projects should pin an appropriate reviewed ref for their deployment.
The native package also supports the standard remote package include:

```yaml
packages:
  screenshot: github://n-IA-hane/esphome-screenshot/packages/screenshot.yaml@main
```

The configured endpoint can be opened directly in a browser after capture:
`http://screen.local/esp_screenshot/screen/image.jpg`. No Home Assistant dashboard
or media service is required. The optional API package uses ESPHome's API; its
normal client requirements apply. Configure API encryption when using that API.

Install development dependencies and run the existing host contracts:

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
python -m ruff check .
python -m esphome config examples/lvgl-s3.yaml
python -m esphome compile examples/lvgl-s3.yaml
```

CI uses ESPHome 2026.12.0 for host checks, the ESP32-S3 SDK build and
the four coordinated MIPI code generation cases. ESPHome 2026.12.0
recommends ESP-IDF 6.1.1.

## Verification

The standalone tests exercise immutable HTTP-reader leases, failed-publication
recovery, overlapping/incomplete LVGL rectangles, resource placement and capture
status. Configuration/code-generation tests cover LVGL and P4 rotation settings.
The P4 synchronized driver-copy tests remain with the Intercom provider.
P4 schema/code-generation success is not a P4 SDK link or physical-panel test.
These checks do not substitute for physical screenshots on the intended device.

References: [ESPHome template button](https://esphome.io/components/button/template/),
[Home Assistant Template Image](https://www.home-assistant.io/integrations/template/#image),
[Home Assistant Picture Glance](https://www.home-assistant.io/dashboards/picture-glance/),
[Home Assistant Generic Camera](https://www.home-assistant.io/integrations/generic/),
[Espressif software JPEG codec](https://components.espressif.com/components/espressif/esp_new_jpeg/versions/1.0.2/readme).
