# mob_photos — Agent Instructions

You're in **mob_photos**, a Mob plugin for the OS photo/video library. Four entry points: the system picker (`pick/2`) runs out of process and needs no runtime permission on either platform; library enumeration (`list_media/2`) reads MediaStore/PHPhotoLibrary directly and does need the `:media` permission; `thumbnail/2` synchronously writes a downscaled upright JPEG of one image and returns its EXIF metadata (library sources need `:media`, files the app owns don't); `save/3` copies a picture or video into the library and needs only `:media_save` (iOS add-only access; nothing on Android 10+).

**Also read [`~/code/mob/AGENTS.md`](../mob/AGENTS.md)** for the system view — mob's three-repo topology, plugin manifest schema, `Mob.Composite` / `Mob.Sigil`, how to drive a running app from your session, and the cross-cutting pre-empt-failure rules. See [`~/code/mob/MOB_PLUGINS.md`](../mob/MOB_PLUGINS.md) for the manifest schema. This file is mob_photos-specific.

> **Keep this file current.** When you change the picker/enumeration API, add a delivery message shape, or hit a gotcha that would trip the next agent, fix it here in the same commit — not in a follow-up.

## What mob_photos is, in one paragraph

A cross-platform plugin whose public surface is the `MobPhotos` module. `pick/2` opens the OS's own out-of-process picker (`PHPickerViewController` on iOS 14+, `PickMultipleVisualMedia` on Android) — the user chooses individual items and the app only ever sees those items, so no photo-library permission dialog is shown and no usage-description string is needed. `list_media/2` is a different beast: it enumerates the whole library with metadata for an "AI Library Search"-style screen. It queries `MediaStore` via `ContentResolver` on Android (async — a background thread inside the Kotlin bridge posts back to a NIF deliver-thunk) and `PHAsset` on iOS (async — a GCD queue sends the same `{:mob_file_result, "media", "listed", json}` envelope). `thumbnail/2` is synchronous for the caller only: the NIF queues the work on a native worker (Android two-thread pool: `BitmapFactory` + `ExifInterface`; iOS two-wide `NSOperationQueue`: ImageIO, async `PHImageManager` bounded by the remaining timeout for `ph://` ids; both skip a job still queued past its timeout) and the JSON reply comes back as `{:mob_photos_thumbnail, json}` to a throwaway receiver process that `thumbnail/2` waits on; `MobPhotos.decode_thumbnail_result/1` turns it into the public map. Enumeration requires the `:media` permission this plugin owns and registers with core's permission registry.

Delivery message shapes (calling `Mob.Screen` receives these in `handle_info/2`):

| Source            | Message                             | Item shape                                               |
|-------------------|-------------------------------------|----------------------------------------------------------|
| `pick/2` success  | `{:photos, :picked, items}`         | `%{path, type, name, size, width, height}` — see parity notes below |
| `pick/2` dismiss  | `{:photos, :cancelled}`             | —                                                        |
| `list_media/2`    | `{:media, :listed, items}`          | atom-keyed `%{uri, display_name, size, date_added, date_taken, width, height, mime_type, type}`; `size`/`date_taken`/`width`/`height` omitted when unknown |
| `thumbnail/2`     | return value (synchronous)          | `{:ok, %{path, width, height, orig_width, orig_height, mime, size, taken_at, latitude, longitude, altitude, make, model}}` or `{:error, :not_found \| :unsupported \| :permission \| :timeout \| String.t()}` |
| `save/3` success  | `{:photos, :saved, info}`           | `%{path, uri}`; `uri` is `content://…` (Android) or `ph://<localIdentifier>` (iOS) |
| `save/3` failure  | `{:photos, :save_failed, info}`     | `%{path, reason}`; `reason` is `:permission_denied \| :not_found \| :unsupported \| String.t()` |

## What mob_photos is NOT

* **Not [mob_camera](https://hexdocs.pm/mob_camera).** That's direct camera access — photo/video capture, live preview, ML frame streaming — and it owns the `:camera` runtime permission. mob_photos never touches the camera. If you need "let the user take a new photo," you want mob_camera.
* **Not [mob_video](https://hexdocs.pm/mob_video).** That's on-device video processing (clip/probe/thumbnail/extract-audio) over a file the app already has. mob_photos hands you a `path` (picker) or a `content://` URI (enumeration) and stops there.
* **Not [mob_scanner](https://hexdocs.pm/mob_scanner).** That's a full-screen QR/barcode scanner. Different surface, different framework, different permission (camera, not photo library).

## Anatomy of the plugin

* `lib/mob_photos.ex` — `MobPhotos` public API: `pick/2`, `list_media/2`, `list_media_opts/1`, `thumbnail/2`, `save/3`. The moduledoc is canonical for delivery message shapes + platform-parity notes; keep it and this file in agreement.
* `lib/mob_photos.ex` also exposes `list_media_opts/1` as a **pure** function so tests can pin defaults + JSON serialisation without going through the NIF. Do not fold it back into `list_media/2`. Same for the undocumented `thumbnail_request/2` (option validation + source classification), `decode_thumbnail_result/1` (native JSON reply → public map, incl. `taken_at` precedence and the (0, 0) GPS = absent rule), `save_request/2` (extension → type/MIME, album/name validation) and `decode_save_result/2`. `save/3` hands the native side a throwaway receiver (it monitors the caller) that turns the raw `{:mob_photos_saved, json}` into the public message, so a Mob.Screen never sees the raw tuple.
* `lib/mob_photos/self_test.ex`: `MobPhotos.SelfTest` (`Mob.Plugin.SelfTest`, manifest `selftest:`). Asks `photo_thumbnail/2` for a missing file and a missing library item (`ph://…` / `content://media/…`) through the undocumented `MobPhotos.thumbnail_reply/3`, which is thumbnail/2 with the NIF module as an argument and the raw native JSON as the result, so unit tests can pass a stub and the test can read the iOS `"authorization"` field that `thumbnail/2` drops. Both must answer `:not_found`. An unauthorized library is a skip, not a failure. Never call the picker or `media_list/1` from it: one opens UI, the other needs `:media`. Its moduledoc says what each answer proves on each platform.
* `src/mob_photos_nif.erl` — Erlang NIF stub. `photos_pick/2`, `media_list/1`, `photo_thumbnail/2` and `photo_save/2` (the last two: receiver pid, JSON request; return at once). `on_load` tolerates a missing native lib (host dev build) — the stubs raise `nif_not_loaded` until the real one links.
* `priv/mob_plugin.exs` — plugin manifest. Declares the ObjC + Zig NIF pair, the `:media` permission capability (iOS handler `mob_photos_request_permission`) and `:media_save` (iOS handler `mob_photos_request_save_permission`), Android `READ_MEDIA_*` + `READ_EXTERNAL_STORAGE` + `ACCESS_MEDIA_LOCATION` + `WRITE_EXTERNAL_STORAGE` (API 28 saves), iOS `PhotosUI` + `Photos` + `ImageIO` + `UniformTypeIdentifiers` frameworks, and the `NSPhotoLibraryUsageDescription` / `NSPhotoLibraryAddUsageDescription` placeholder strings.
* `priv/native/ios/mob_photos_nif.m` — Objective-C NIF. `PHPickerViewController`, the `PHPhotoLibrary` authorization flows that back `:media` (read-write) and `:media_save` (add-only), `PHAsset` enumeration, the ImageIO / `PHImageManager` thumbnail path, and `photo_save` (`PHAssetCreationRequest` with the file and its `originalFilename`, reply `{mob_photos_saved, Json}` to the receiver).
* `priv/native/jni/mob_photos_nif.zig` — Zig NIF exposing `photos_pick` + `media_list` + `photo_thumbnail` + `photo_save` (the last two: byte[] JSON request queued on a bridge thread, reply via `nativeDeliverThumbnail` / `nativeDeliverSaved`) to BEAM; picks and listings deliver via the generic `{:mob_file_result, "media" | "photos", sub, json}` path core decodes into atom-keyed maps.
* `priv/native/android/MobPhotosBridge.kt` — Kotlin bridge (`io.mob.photos.MobPhotosBridge`). Implements `MobPermissionProvider` mapping `"media"` → `READ_MEDIA_IMAGES/VIDEO` (+ pre-33 `READ_EXTERNAL_STORAGE`, + 29+ `ACCESS_MEDIA_LOCATION` when the merged manifest declares it — core denies a capability if any listed permission is denied) and `"media_save"` → nothing on 29+ (granted without a dialog), `WRITE_EXTERNAL_STORAGE` on 28; launches the picker, runs the `MediaStore` query off a background `Thread {}` so the BEAM scheduler thread isn't blocked, runs `photo_thumbnail` decodes on a two-thread pool, replying through `nativeDeliverThumbnail`, and `photo_save` on a single save thread (29+: pending MediaStore row under `RELATIVE_PATH`, deleted on failure; 28: the shared directory plus the media scanner). A decode that has started is not cancelled: two `content://` opens hung on a cloud provider would hold both workers.
* `lib/mob_photos/fake.ex`: `MobPhotos.Fake`, the host stand-in for `:mob_photos_nif` (`config :mob_photos, nif: MobPhotos.Fake`). Saves copy into `library_dir/0` and answer through the same receiver path as the device; `set_save_answer/1` scripts a refusal; pick answers cancelled, listing `[]`, `thumbnail/2` `{:error, :unsupported}`. Keep its answers in the shapes the device sends.
* `test/mob_photos_test.exs` — pins manifest shape, NIF stub agreement, `list_media_opts/1` serialisation, `thumbnail_request/2` / `decode_thumbnail_result/1` behaviour, and source-level assertions on the JNI zig + Kotlin bridge + iOS `.m` (JNI/ObjC can't run under `mix test`). `test/mob_photos/save_test.exs` runs `save/3` end to end against `MobPhotos.Fake` and pins `save_request/2` / `decode_save_result/2`.
* There is no `decisions/` directory here yet — if you need one for a non-obvious tradeoff, follow the mob core convention.

## Cross-repo work

**mob (framework):** delivery paths are shared. The picker uses `{:photos, :picked | :cancelled, ...}` and enumeration piggybacks on the generic `{:mob_file_result, event, sub, json}` decoder that core owns — same code path the picker's `path` copy rides. If you change the delivery envelope here, coordinate with mob core. `:media` is a plugin-owned capability that registers via core's permission registry (`mob_register_permission_handler` on iOS, `MobPermissionProvider` on Android) — same pattern as mob_camera's `:camera`.

**mob_new templates:** the media-read Android permissions used to live in the `mob_new` `AndroidManifest.xml` template. They've moved into this plugin's manifest so the permission lives with the code that owns it. If you add or drop entries from `android.permissions`, check `mob_new` isn't still shipping a stale duplicate.

## Testing

Elixir suite (fast, no device needed):

```bash
mix deps.get
mix test
```

The suite pins the manifest via `MobDev.Plugin.{Manifest, Validator}`, the NIF stub's exports + arities, and source-level assertions on the native files (the JNI/ObjC never actually link under `mix test`, so the tests grep for the key symbols and delivery strings — that's the strongest signal `mix test` can give you here).

**Native paths need a device.** The picker (ObjC + zig + Kotlin) isn't exercised by `mix test`. Real verification is `mix mob.deploy --native` of a host app (typically `mob_plugin_demo`) onto Kevin's Moto G Power 5G 2024 or iPhone SE, then driving the picker via `mix mob.connect` and asserting the message reached the screen's `handle_info`. Simulators are OK for smoke but the Photo Picker sometimes behaves differently than a real device (especially older Android's OEM fallback pickers).

## The pre-empt-failure rules that matter here

1. **The picker needs no permission — enumeration does.** Do not add a permission prompt around `pick/2` "for symmetry." It runs out of process; Apple and Google both designed it so the app can't see anything the user didn't hand it. Prompting is wrong and it teaches users to click through dialogs.
2. **iOS and Android picker items are not the same shape.** `type` is an atom on iOS and a **string** on Android (inherited from core; do not "normalise" it silently). Both carry `path`, `name`, `size`; images carry upright `width`/`height` read from the copy's header. Android videos report `width`/`height` `0`, iOS videos omit them. Docs must show both shapes.
3. **Enumeration items never carry JSON `null`.** Both platforms deliver through core's generic JSON decoder, which turns `null` into the atom `:null`, so unknown `size`/`date_taken`/`width`/`height` are left out of the item instead. MediaStore `WIDTH`/`HEIGHT` are pre-rotation; the bridge swaps them by `ORIENTATION`. Android's photo picker zeroes GPS in the copies it hands out — `thumbnail/2` of a picked file has no location by design.

3a. **`thumbnail/2` must stay off every BEAM scheduler, dirty ones included.** Mob boots the VM with a single dirty-IO scheduler (`-SDio 1`), so a decode or an iCloud download there would stall all file I/O in the app. The NIF only queues the work; keep it that way. The iOS `ph://` request is asynchronous and cancelled at the request's `timeout_ms`; never make it synchronous (uncancellable) or run it on the main queue.
4. **`NSPhotoLibraryUsageDescription` is a deliberate friction gate.** The plugin ships a placeholder string that Apple's App Store review rejects on purpose (same as mob_camera). Host apps must replace it in their `Info.plist`. Do not "fix" the placeholder to a plausible-looking string — that would let apps ship without thinking about it.
5. **Enumeration must not block the BEAM scheduler.** The Kotlin `MediaStore` query runs on `Thread {}` and calls `nativeDeliverMediaListed` when done. If you touch the bridge, keep that async boundary — a large library synchronously queried on a NIF thread would freeze the scheduler. `list_media/2`'s `limit:` option defaults to `200`; `0` or negative means "no limit" and the whole result comes back in one message — warn callers off unbounded queries.
6. **The `types:` option is currently ignored by both native sides.** `pick(socket, types: [:image])` will still show videos. Core shipped it that way and the plugin preserves the behaviour; if you wire it up, do both platforms in the same commit and update the moduledoc.
7. **The published package is signed** (shared mob first-party Ed25519 key, regenerated in CI on every release). Do not commit `priv/mob_plugin.pub` changes casually — the CI job cross-checks that `MOB_PLUGIN_SIGN_KEY` matches the committed public key before publish.
8. **Saving asks only to add.** `save/3` uses `PHAccessLevelAddOnly` on iOS and needs nothing on Android 29+ (an app may insert its own MediaStore items). Don't widen it to read-write to support iOS albums: that would show the "access your whole library" dialog to someone who only wanted to save one picture. `NSPhotoLibraryAddUsageDescription` is a placeholder for the same reason as rule 4. Android's insert stays `IS_PENDING` until the bytes are copied and is deleted on failure, so the gallery never shows a half-written file; the copy runs on the bridge's single save thread, never a BEAM scheduler.

## Pre-commit checklist

Same gate as mob core:

```bash
mix test
mix format
mix credo --strict       # includes ExSlop + jump_credo_checks
```

Native changes (`.m` / `.zig` / `.kt`) aren't exercised by `mix test` — they need a `mix mob.deploy --native` of a host app (e.g. `mob_plugin_demo`) and a device check before committing (see Testing).

Pre-push hook (`.githooks/pre-push`, activate via `git config core.hooksPath .githooks`) runs `mix format --check-formatted`, `mix credo --strict`, and `mix compile --warnings-as-errors` on every push, plus the full test suite when `mix.exs` changes (release preflight).

## Release flow

Bump `@version` in `mix.exs` on master and `.github/workflows/release.yml` handles tag / GitHub Release / Hex publish, each step idempotent. Signed release: CI regenerates an Ed25519 signature against the committed `priv/mob_plugin.pub` on every publish — generated apps trust the shared mob first-party key so the plugin clears the signature gate without `acknowledge_unsafe_plugins`. Do NOT bump versions without explicit permission. See [`~/code/mob/RELEASE.md`](../mob/RELEASE.md) for the full trigger model.

## Observing a running app (Insider)

When a problem shows up only while the plugin runs inside an app (a reply that never arrives, a crash in a callback, a process that stalls or a mailbox that grows), observe the host app's dev node with [Insider](https://hexdocs.pm/insider) instead of guessing from the code:

1. Install the CLI once: `mix escript.install hex insider_lab`, and put Mix's escripts directory on `PATH`.
2. In the host app (e.g. `~/code/mob_plugin_demo`), deploy a dev build with `mix mob.deploy`. Its `config/config.exs` needs `if config_env() == :dev, do: config(:insider, :environment, :development)`: Insider only observes development nodes, and Mix doesn't run on a device. On Android, run `mix mob.connect --no-iex` first.
3. In the host app, `mix mob.insider` (mob_dev 0.7.37 or later) prints the node, the cookie file and the commands. The loop: `capabilities --load`, `start --component logger`, `mark`, exercise the plugin on the device, `digest --since-mark --human`, `stop`.

iOS simulators and Android devices only: a physical iPhone's node isn't on this Mac's loopback, and `insider-lab` refuses it. Release builds (`mix mob.release`) are refused too. Full walkthrough: [Observing a running app with Insider](https://hexdocs.pm/mob/agentic_coding.html#observing-a-running-app-with-insider).
