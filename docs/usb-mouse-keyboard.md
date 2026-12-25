# USB mouse and keyboard input on webOS

This work is isolated on `feature/usb-mouse-keyboard`. It must not change the stable
`main` branch or the published v0.2.0 package until a tested release is explicitly
approved.

## Safety constraints

- USB input support is opt-in and off by default.
- Do not change the streaming pipeline, decoder, network settings, or controller path.
- Do not call `EVIOCGRAB` for a mouse or keyboard in the initial implementation. The
  webOS compositor may continue to process those devices; this is preferable to
  risking loss of system input while validating the app-side reader.
- Keep the existing controller reader and its behavior unchanged.
- Read evdev on a background thread and forward bounded, typed events to the UI thread.
- Release all pressed keys and mouse buttons when focus is lost, the stream ends, or a
  device disconnects.
- If opening a device fails, log the reason and continue with normal SDL input.

## Validation stages

1. Verify device discovery and read access without grabbing devices.
2. Verify relative motion, buttons, wheel, and keyboard key-down/key-up translation.
3. Verify focus loss, disconnect, and shutdown release all held input.
4. Run workspace tests and build the webOS IPK.
5. Test on the target TV before considering a merge or release.

## Known platform limitation

The webOS SDL backend does not provide relative mouse mode. The Magic Remote is an
absolute pointer. A raw USB evdev reader can provide relative deltas to the stream,
but without compositor-level capture it cannot guarantee that the webOS system
pointer will stop moving. Do not claim otherwise in UI or release notes.
