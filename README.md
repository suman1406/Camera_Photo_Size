# Camera Photo Size

A small Flutter application illustrating camera access and local image-file size inspection.

## Features

- Capture a picture using the device camera via `image_picker`.
- Preview the captured file and display its byte length.
- Show an empty-state message before an image is captured.

## Implementation

`lib/main.dart` contains the Material app, stateful camera screen and capture handler. The app uses Dart's `File` API to read the local file length. `pubspec.yaml` declares Flutter and image_picker.

## Getting started

The project targets Dart >=2.19.2 and <3.0.0. Use a compatible Flutter SDK and a camera-capable emulator or physical device; grant the appropriate camera permissions for the target platform.

```bash
flutter pub get
flutter run
```

Use the floating camera button to capture an image. `flutter analyze` and `flutter test` are available framework checks; the source was reviewed without running the app.

## Known limitations

The initial implementation assumes camera capture returns a file; cancellation and permissions need explicit handling before production usage. It reports raw bytes rather than performing compression or conversion.

## License

[MIT](LICENSE).

## Existing screenshots

![WhatsApp Image 2023-07-10 at 20 52 59](https://github.com/suman1406/Camera_Photo_Size/assets/119001618/90ce4e4a-a76a-4a91-83c3-917224521156)

![WhatsApp Image 2023-07-10 at 20 53 06](https://github.com/suman1406/Camera_Photo_Size/assets/119001618/f57e8926-8d23-4c41-a0ad-bc79ab11c901)
