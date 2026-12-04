# AI Object Detection

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/HTML-100%25-orange.svg)](https://developer.mozilla.org/docs/Web/HTML)
[![TensorFlow.js](https://img.shields.io/badge/TensorFlow.js-Enabled-FF6F00.svg)](https://www.tensorflow.org/js)
[![COCO-SSD](https://img.shields.io/badge/COCO-SSD-Object_Detection-4285F4.svg)](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd)

A browser-based object detection demo that uses your webcam to identify objects in real time. The app uses TensorFlow.js and the pre-trained COCO-SSD model entirely in the browser—no backend server is required.

## Features

- Live webcam feed
- Real-time object detection
- Confidence percentages for detected objects
- Green bounding boxes around detected objects
- Simple, single-file HTML implementation

## Running the Project

Because the app requires webcam access, open it on a local web server or HTTPS-enabled website.

### Option 1: Open locally

1. Clone the repository:

   ```bash
   git clone https://github.com/htmlfan123/ai-object-detection.git
   ```

2. Start a local server in the project directory:

   ```bash
   python -m http.server 8000
   ```

3. Visit `http://localhost:8000` in a browser.

4. Allow camera access when prompted.

### Option 2: Deploy as a static website

The project can be hosted on GitHub Pages or any static web hosting service. It has no build step.

## Camera Requirements

- A device with a webcam
- Camera permission enabled in the browser
- HTTPS or `localhost` for secure camera access
- An internet connection for loading TensorFlow.js and the COCO-SSD model

## Browser Support

Use a modern browser with support for:

- `navigator.mediaDevices.getUserMedia`
- Canvas API
- WebGL

## How It Works

1. TensorFlow.js and the COCO-SSD model are loaded from a CDN.
2. The browser requests webcam access.
3. The video stream is processed frame by frame.
4. Detected objects are drawn on a canvas with labels and confidence scores.

## License

This project is licensed under the [MIT License](LICENSE).
