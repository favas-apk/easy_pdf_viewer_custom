# easy_pdf_viewer_custom

A Flutter plugin for loading, displaying and viewing PDF documents on Android and iOS.

This package is a modified version of the original `easy_pdf_viewer` plugin, with compatibility updates and maintenance improvements.

## Features

- Load PDF documents from assets.
- Load PDF documents from URLs.
- Load PDF documents from local files.
- Load individual PDF pages.
- Display PDFs using the pre-built PDF viewer.
- Android compatibility updates, including compile SDK 36 support.

## Installation

Add the dependency:

```bash
flutter pub add easy_pdf_viewer_custom
```

## Platform Support

### Android
- No additional permissions required.
- Uses the application's cache directory.
- Android compile SDK compatibility updated to 36.

### iOS
- No additional permissions required.

## Usage

### Load PDF

```dart
// Load from assets
PDFDocument doc =
    await PDFDocument.fromAsset('assets/test.pdf');

// Load from URL
PDFDocument doc = await PDFDocument.fromURL(
  'https://www.ecma-international.org/wp-content/uploads/ECMA-262_12th_edition_june_2021.pdf'
);

// Load from file
File file = File('...');
PDFDocument doc = await PDFDocument.fromFile(file);
```

### Load specific pages

```dart
PDFPage pageOne = await doc.get(page: _number);
```

### Pre-built PDF Viewer

```dart
@override
Widget build(BuildContext context) {
  return Scaffold(
    appBar: AppBar(
      title: Text('Example'),
    ),
    body: Center(
      child: _isLoading
          ? Center(child: CircularProgressIndicator())
          : PDFViewer(document: document),
    ),
  );
}
```

## Example

See the `example` directory for a working Flutter application demonstrating PDF viewing.

## Dependencies

This plugin uses the following packages:

- [path_provider](https://pub.dev/packages/path_provider)
- [flutter_cache_manager](https://pub.dev/packages/flutter_cache_manager)
- [numberpicker](https://pub.dev/packages/numberpicker)

## Original Project and Attribution

This package is based on the original `easy_pdf_viewer` project.

Original repository:
https://github.com/kaichii/pdf_viewer

The original source code copyright and BSD 3-Clause license terms are retained. Please see the `LICENSE` file.

This package is independently maintained and is not an official release of the original project.
