# Camera Hub 2.3.0 (7295) — what the plugin is based on

Source artifact: `CameraHub_2.3.0.7295.pkg` (xar, macOS installer).
App: `Camera Hub.app`, `CFBundleIdentifier` `com.elgato.CameraHub`,
`CFBundleShortVersionString` `2.3.0`, `CFBundleVersion` `7295`.
Qt 6.9.3. Copyright in the bundle: Corsair Memory, Inc.

This note records what was read out of that package. It is not an Elgato
document, and this repo does not ship their binary, firmware, LUTs, or UI assets.

REA opened the universal Mach-O
(`sha256 89ae4bc9c30c506890484d493e0e5b86d631d0c6f46ef6197020c9d8538c40f9`,
selected architecture `x86_64`). No decompiler was available on this machine
(Ghidra, Hopper, IDA, and Kuna are not configured), so the control map below
comes from the symbol table, debug strings, and a disassembly of the x86_64
slice. Where a byte layout was not recovered, it is marked unknown. This
plugin does not send firmware, and it does not write vendor HID or extension-unit
reports.

## Devices

Vendor id `4057` (`0x0fd9`) from `ElgatoDeviceCapabilities.json` in the app.
Product ids below are the ones that file names. USB 2.0 fallback ids are a
second product id, not a different product.

| Product | PID | USB 2.0 PID | Codename in the binary | Talks over |
|---|---:|---:|---|---|
| Facecam | 120 | — | Penna | HID + UVC extension unit |
| Facecam Pro | 121 | — | Cyclops | HID + UVC extension unit |
| Facecam Neo | 129 | — | — | same family as the other Facecams |
| Facecam 4K | 146 | 145 | Capra | same family |
| Facecam MK.2 | 148 | 147 | Tipo | same family |
| Facecam MK.2 Rev.2 | 215 | 214 | Tipo2 | same family |
| Cam Link | 97 | 98 | — | Realtek UVC extension (libRTICE) |
| Cam Link 4K | 102 | 103 | — | Realtek UVC extension |
| Cam Link 4K MK.2 | 123 | 133 | — | Realtek UVC extension |
| Cam Link 4K Rev.3 | 161 | 162 | — | Realtek UVC extension, HID interface 7 |
| Game Capture 4K X | 156 | 157 | — | capture card, not a webcam |
| Game Capture 4K S | 175 | 174 | — | capture card, HID interface 7 |

Game Capture 4K X also has product id 155, labeled USB 3.2 in that file.
Corsair Voyager internal cameras (vendor `1266`) are listed there and ignored here.

## What Camera Hub actually controls

Observed property and group names in the app binary:

- Exposure: auto, shutter, ISO, metering, compensation, exposure priority.
- White balance: temperature, tint (Pro), auto.
- Focus: auto, metering, touch-to-focus (Pro), presets.
- Frame: zoom, pan, tilt, digital window (Pro).
- Processing: noise reduction, sharpness, anti-flicker, HDR on some models.
- Device: LED mode and blink (Facecam), LED brightness (Pro), USB transfer mode.
- Software only, applied in Camera Hub rather than stored as a webcam control:
  LUT looks (Film Noir, Vivid Boost, Hollywood, True Tone, Coffee Break),
  background replacement, blur, virtual camera.

Firmware update symbols exist (`DoFirmwareUpdate`, bootloader mode). This
plugin does not implement them.

## Facecam image controls are a UVC extension unit

`CFacecamSupport::SetExposureTime` logs
`XU: Write XU_SELECTOR::EXPOSURE_TIME` and says the unit is 50 microseconds.
`CFacecamProSupport::SetExposureTime` logs the same selector name and says
100 microseconds. Both go through a `WriteUVC` call, not a raw HID report.

Selectors recovered from those calls (the value in `ecx` next to the log string):

| Selector name in the binary | Value | Payload |
|---|---:|---|
| `EXPOSURE_METERING` | 8 | 1 byte |
| `NOISE_REDUCTION` | 18 | 1 byte |
| `SERVICE_MODE` | 19 | 1 byte |
| `EXPOSURE_TIME` | 20 | 4-byte int |

The same call sites pass `0x1060000` as another argument. That value is the
same for every one of those writes. It was not recovered as a USB unit id.
Do not treat it as one.

Standard UVC names also appear next to the webcam support class:
`autoExposure`, `exposure`, `autoFocus`, `zoom`, `panTilt`, `viewRegion`,
`backlightCompensation`, `gain`, `antiFlicker`, `hue`, `saturation`,
`sharpness`, `whiteBalance`, `autoWhiteBalance`. On Linux those are the
controls `uvcvideo` usually exposes. The plugin drives those, and only those,
through `v4l2-ctl`.

## Facecam HID is a second channel

`CFacecamSupport` reads and writes HID reports (`ReadHIDWithRetries`,
`WriteHIDAndWaitForResponse`). A failed read logs
`Check the HID spec for updates`. Report ids seen as the tag argument of
read calls:

| Call | Tag byte |
|---|---:|
| `ReadLEDStatus` | `0xA2` |
| `ReadUserProfileFromDevice` | `0xB2` |
| `GetTransferMode` | `0xB7` |
| `GetExposurePriority` | `0xB9` |
| `GetMaxProfilesSupported` | `0xBA` |
| `GetVideoModes` | `0xBC` |
| `GetDMABufferState` | `0xC3` |
| `ReadISPValue` | `0xDD` |

The report body layout is unknown. LED mode, profile save, and USB transfer
mode go through this channel on the original Facecam. They are shown in the
panel as not available until that layout is confirmed against a plugged-in camera.

## Capture cards

`libRTICE_SDK_x64.dylib` and `libRTK_IO_x64.dylib` are Realtek IO libraries.
`CUVCExtensionPort` and `QextUVCPort` are the transport. AT commands in that
SDK cover HDMI, EDID, HDR-to-SDR, and USB speed. That is the Cam Link / Game
Capture path. This plugin detects those product ids and does not send AT commands.

## iPhone over Wi-Fi

Camera Hub browses Bonjour type `_egstreamwrap._tcp`. That is the EpocCam /
Camera Hub phone app, not a USB device. Elgato's own note lists the same
string. A live phone on this network advertised `EpocCam Pro on iPhone` with
TXT keys `SWr`, `I`, `D`, `V`, and `P`, on TCP port 9372.

Connecting to that port gets a binary `Helo` frame. The desktop answers with
`Logi`: the phone's version, a token from `CAtomHandshakeServer::Translate`
(MD5 of an obfuscated key plus the decimal nonce), and capability bit 0.
The phone then sends `Welc`, then `tBas` (its clock). An empty span request
(`sSpQ`) is answered with `tBaN`. Echoing that timebase makes the phone send
`tSyn`; answering those gets a session description (`STyS`) and, after an
empty `MtDK` and an empty `STbK`, a format list (`STbS`).

That list includes H.264 (`m4bt`) at 640×480, 1280×720, 1920×1080, and
3840×2160. The phone then sends an empty `hsWU`. `Welc` carries subgroup 4
(`SrPa` / `0x44000008`), so Camera Hub answers with `mDTs`, not `mCIt`: a
nested `hHas` of the empty MD5 state, one zero `0x44000007`, and an empty
`tTrp`. The phone accepts that and stays up. It sends `hsDn` (its own
`mCIt`, with a `tTrp` of its subscriptions) and waits.

Video comes from a subscription, not a span. Send the `hsWU{mDTs}` reply with
one `tTup` node in `tTrp`: channel = the 640×480 stream UUID from `STbS`,
destination = a random id of ours, and the `hHas` holding the unfinalized MD5
state after those 32 bytes. The phone then sends `swTg` + `aDat` pairs on the
same socket. Each `aDat` is Annex-B H.264 (starts `00 00 00 01 27 64`), 640×480.
Piping them to ffmpeg and writing BGRA to a v4l2loopback node gives live
video. A second span after the reply closes the phone, so the plugin sends
none.

`_rdlink._tcp` also shows up on Apple devices. That is Apple's own service,
not Camera Hub. The plugin ignores it.

## Local app API

The app registers the URL scheme `camerahub://` and a loopback HTTP address
`http://127.0.0.1:%1/`. That server is how the macOS app is driven from outside.
It does not exist on Linux, so the plugin talks to the camera node instead.

## iPhone picture controls: what is and is not driven (2026-11-03)

Passive capture of a live session (no packets sent beyond the working
handshake) shows, after `hsWU`, only mux frames for the 640x480 video channel
(`aUID` + `swTg` + `aDat`, about 53 `aUID` per second). The phone's `hsDn`
lists three destination UUIDs, each twice, and `STbS` is a stream-format table
(video resolutions) with no property fourccs. The `Focu`, `Expo`, `WhBa` and
`zoom` tags exist in the desktop binary, but their set/announce layouts were
not recovered, and the property channels never appear unless subscribed.
So focus, exposure, white balance, zoom and torch on the phone are NOT
driven. The plugin does not guess packets for them. Mirror, flip, brightness,
contrast, saturation and looks are applied locally by ffmpeg.

## iPhone controls: static RE pass for v0.3.0 (2026-12-24)

Source: the same `CameraHub_2.3.0.7295.pkg` (sha256
`15d91783adf197d356515e604167597853bb1cba77fc73d6485b55d49842dcee`, matches
the Homebrew cask), x86_64 slice, Rizin 0.8 + string/xref scripts. 100% offline:
no packet was sent to any phone. Addresses are virtual addresses in the x86_64
slice (base `0x100000000`). This pass did NOT recover any wire layout, so no new
iPhone control is implemented. What it did recover:

### Confirmed (read straight from the binary)

**The property set EpocCam/StreamWrap exposes.** `EGAVSourceStreamWrap`'s
constructor (`func.100bd9d50`, log string `EGAVSourceStreamWrap: Constructed
with usage type`) registers these properties by name (string refs inside that
function):

| Property name | String at | Notes recovered next to the call |
|---|---|---|
| `SWBrightness`, `SWContrast`, `SWSaturation` | `0x10193a213..` | UVC-style properties |
| `SWPTZPan`, `SWPTZTilt`, `SWPTZZoom` | `0x10193a238..` | Pan/Tilt/Zoom. Zoom call carries the ints 100, 400, 301 (roles min/max/default not assigned) |
| `SWSamplingMode`, `SWPlacement` | | |
| `SWTorchMode` | `0x10193a270` | sample type: swapped double, range -1..1 |
| `SWMirrored` | `0x10193a27c` | registered twice (sample types: swapped double -1..1, and a char type) |
| `SWCameraIndex` | `0x10193a287` | swapped double -1..1 |
| `SWQualityLevel` | | swapped double -1..1 |
| `SWSnapLens`, `SWSnapSet0`..`SWSnapSet4` | `0x10193a2a4`.. | lens selection; sets use swapped unsigned8 0..255 |
| `SWCompoundFocus`, `SWAutoFocusSmooth`, `SWAutoFocusRange` | | focus |
| `SWAutoExposureBias`, `SWAutoExposureMaxDuration`, `SWCompoundExposure` | | exposure (ISO key `intf`, duration key) |
| `SWCompoundBalance` | | white balance |
| `SWStabilizationMode`, `SWFieldOfView` | | |

App-side names that map onto them (`EVHAppLogic_WebcamProperty` property ids,
strings at `0x101914e..`): `CameraIndex`, `CameraMirroring`, `TorchMode`,
`Bitrate`, `SnapLens`, plus the shared `WhiteBalance*`, `Exposure*`, `Focus*`.
The UI strings are `StreamWrap Torch Mode`, `StreamWrap Snap Lens`,
`StreamWrap Mirroring`.

**Properties are not plain FourCC messages.** They are `KVC` properties
(`EGAVStreamWrapProperty`, `...UVCProperty`, `...JSON*Property`) whose values
travel as typed samples (`TSampleConverter<TSampleTraits<uint8,0,255>,
TSwappedSampleTraits<...>>`) and, for the JSON-backed ones, a JSON block
(`EGAVStreamWrapProperty::SetJson`). So the old assumption "one tag per
control" was wrong: `Focu`, `Expo` and `WhBa` are not control opcodes.

**What `Focu` / `Expo` / `WhBa` are.** Each appears as an immediate in exactly
three code groups (`Focu` `0x100be781e`, `0x100bee2b6`, `0x100bef06f`,
`0x10104760c`, `0x1010494a5`...; `Expo` `0x100bf3560`...; `WhBa`
`0x100bfef70`...). In `func.100be74d0` the tag is stored as the first dword of
an in-memory object that also holds three sub-blobs and a list of 0xd0-byte
nodes, next to a `mEvt` atom header. That is a type id of an app-side object.
It is not shown to be a field on the wire.

**Stream-info structures** (debug dump functions, strings at `0x100f91a9d`,
`0x100f96b8d`):

- `SWStreamInfoChannel`: Num, Name (string), Flags, ChannelUUID, SourceUUID,
  SourceSpecificID, Metadata.
- `SWStreamInfoVideo`: Image, FrameRate, Track, Flags.
- `SWStreamInfoTable` is what the `STbS` frame carries; its handler is in
  `func.100fe1e10` at `0x100fe35a6` and builds the reply `STbK`.
- `SWStreamInfoProperty` exists as a separate class (wire tag `sIPr`).
  `sIAu`, `sICh`, `sILg`, `sIPr`, `sITa`, `sIVi` are the stream-info node tags.

**Other tags present as comparison constants in the StreamWrap module**
(`0x100f00000`..): `sPrq`, `sPrR`, `uPrP`, `uPrS`, `sPRa`, `sPET`, `sMRq`,
`sMRs`, `sMNt`, `sMFR`, `swMg`, `swAT`, `swDA`, `swDT`, `swNT`, `swST`,
`tNtD`, `tSKy`. Their roles were not recovered.

### Not confirmed (so NOT implemented)

| Control | State |
|---|---|
| zoom (`SWPTZZoom`) | name and numeric constants seen; wire encoding and channel not recovered |
| torch (`SWTorchMode`) | sample type known (double -1..1); how a value is addressed to the phone not recovered |
| lens / camera (`SWSnapLens`, `SWCameraIndex`) | same |
| focus / exposure / white balance (`SWCompound*`) | compound tuple types exist; byte layout not recovered |
| resolution choice in `STbS` | the table lists 4 video streams, but the per-stream layout (where width/height sit next to the ChannelUUID) was not recovered, and only the 640x480 UUID is known from a capture |

The remaining step is dynamic and was out of bounds for this pass (the phone
was in use): dump one `STbS`/`STyS` frame from the already working handshake
(no extra packets) and read the property channels it lists. With that dump the
`SWStreamInfoChannel` field order above can be matched byte by byte.
