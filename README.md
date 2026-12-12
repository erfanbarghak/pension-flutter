# proof-of-life check for Flutter

Confirms a pensioner is alive and present for a periodic review. Written in Dart, targeting Flutter.

The recipient does a short liveness capture, and a pass refreshes the payment schedule.

Biometrics are handled by the FaceOnLive engine; this repo is mostly glue around it.

## Running it

1. Run `flutter pub get`.
2. Check the path to the plugin in `pubspec.yaml`.
3. Run `flutter run` on a phone. The camera doesn't work in the simulator.

## Files

- `lib/main.dart`
- `pubspec.yaml`

## Worth knowing

The gallery lives on the device, so enrolled faces are gone after an uninstall.

## Full pipeline

For the full pipeline there's a reference agent at https://github.com/faceonlive/idv-agent that does document, face and liveness together.

This is example code, not production. Tune the thresholds before shipping.
