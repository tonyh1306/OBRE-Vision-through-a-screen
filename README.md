<div align="center">

# OBRE

**Object recognition for blind and visually-impaired people**

An Android app that identifies what's around you and says it out loud. No login required.

[Features](#features) • [Installation](#installation--setup) • [Usage](#usage) • [Limitations](#known-limitations)

<table>
  <tr>
    <th width="33%">Live detection</th>
    <th width="33%">Image upload</th>
    <th width="33%">Description</th>
  </tr>
  <tr valign="top">
    <td><img src="docs/images/live-video-detection.png" alt="Live video detection with a bounding box around a cat and the caption This is a cat"></td>
    <td><img src="docs/images/image-upload.png" alt="Image upload screen showing a photo of sheep and its generated description"></td>
    <td><img src="docs/images/description-result.png" alt="Result screen showing the text description of the sheep photo"></td>
  </tr>
</table>

</div>

## Features

- **Live object detection:** YOLOv12 (OpenCV DNN) on the CameraX feed, with bounding boxes for 80+ COCO object classes
- **Spoken feedback:** text-to-speech announces what is detected
- **Image analysis:** pick a gallery photo to detect objects, with optional Gemini descriptions (API key required)
- **Accessible UI:** screen reader compatible
- **Text recognition (in progress):** framework with a mock implementation; real OCR not yet integrated

## Architecture

The app follows MVC:

- **Controller:** `MainActivity` coordinates the UI and model
- **Model:** `MediaSource`, `MediaAlgo`, `TextRecognizer`
- **View:** fragment-based screens (home, video stream, image upload, results) and a detection overlay

An earlier command-line prototype lives in [`/intellij`](intellij).

## Installation & Setup

### Prerequisites

- Android Studio (2023.1 or later)
- Android SDK 36 (compileSdk)
- Minimum SDK: Android 12 (API 32)
- Java 11 or later
- OpenCV 4.12.0 Android SDK (included as module)

### Clone & Build

1. **Clone the repository**

   ```bash
   git clone <repository-url>
   cd team-c
   ```

2. **Configure Android Environment**
   - Open the project in Android Studio
   - Let Gradle sync automatically (or sync manually via `File > Sync Now`)
   - Ensure OpenCV module is correctly linked (`:opencv`)

3. **Set up API Keys** (Gemini integration)
   - Create a `local.properties` file in the project root:

     ```
     GOOGLE_API_KEY=<your-gemini-api-key>
     ```

4. **Build the App**

   ```bash
   ./gradlew :app:assembleDebug
   ```

5. **Run on Device or Emulator**
   - Connect an Android device (API 32+) or launch an emulator:
        - **Specifically for an emulator**, it is recommended that the user goes into the Android Device Management Pane. Choose `Edit > Advanced` Settings and choose Webcam0 for Rear Camera and Emulated for Front Camera.
   - Click `Run` in Android Studio

### Required Permissions

The app requests the following permissions (handled in `AndroidManifest.xml`):

- `CAMERA` - Access device camera for real-time video
- `READ_EXTERNAL_STORAGE` - Access device gallery for image upload
- `INTERNET` - API calls for Gemini integration
- `RECORD_AUDIO` - For future audio recording features

## Usage

### Main Features

##### Home Screen

- Launch the app to see the main menu
- Choose between Live Video Detection and Image Upload

##### Live Video Detection

- Point camera at objects to detect them
- Detected objects appear with bounding boxes
- Audio feedback announces detected objects

##### Image Upload

- Select "Upload Image" from the home menu
- Choose an image from device gallery
- Processing time: typically 1-3 seconds on modern devices
- Results displayed with detected objects and optional description via Gemini API

##### Text Recognition

- Select "Recognize Text" mode
- Point camera at text or upload image with text
- Extracted text displayed with audio feedback

## Known Limitations

1. **Text Recognition** - Currently a framework; real OCR integration pending (Tesseract/Google Cloud Vision)

2. **Gemini API Integration** - Optional image description feature requires valid API key

3. **Performance** - Real-time detection optimized for Android 12+ devices with mid-range hardware and above

4. **Model Size** - YOLOv12n ONNX model (~6-8MB); full YOLOv12 variants may require more resources

5. **Camera Constraints** - Best performance in well-lit environments; low-light detection accuracy reduced

## Authors and Acknowledgment

**Authors**: Maya Laidler and Tony Nguyen

**Key Technologies**:

- Android CameraX API for real-time camera integration
- OpenCV 4.12.0 with ONNX runtime for DNN inference
- YOLOv12 ONNX model for object detection
- Google Gemini API for image description
- Android Text-to-Speech API for accessibility

## License

This project is part of CMPU-203 at Vassar College. License details pending.

## Project Status

**Current Phase**: Android Implementation (Iteration 2)

The project has evolved from a CLI prototype to a full Android application with:

- Live video object detection via camera
- Image upload and analysis
- Fragment-based UI with accessibility support
- Text recognition framework (implementation in progress)
- Gemini API integration (optional, requires API key)
- Future: Haptic feedback, voice commands, offline model variants

**Next Steps**: Refine detection accuracy, integrate advanced OCR, enhance accessibility features for visually-impaired users.
