# Object Detection + Audio Narration using Hugging Face

An AI web app that detects objects in an uploaded image, describes what it sees in plain language, and reads that description out loud — making image content more accessible for users with visual impairments.

![Object detection example](Object_detection.png)

## Description

This app uses [`facebook/detr-resnet-50`](https://huggingface.co/facebook/detr-resnet-50) (DETR — End-to-End Object Detection with Transformers) to find and label objects in an image, and [`kakao-enterprise/vits-ljs`](https://huggingface.co/kakao-enterprise/vits-ljs) to convert the resulting description into spoken audio. Everything is wrapped in a simple, shareable [Gradio](https://gradio.app) interface.

## Pipeline

![Pipeline diagram](pipeline.PNG)

1. **Upload** an image through the Gradio UI
2. **Detect objects** with `facebook/detr-resnet-50`
3. **Draw & summarize** — bounding boxes are rendered on the image and the detections are turned into a natural-language sentence
4. **Speak it** — the sentence is converted to audio with `kakao-enterprise/vits-ljs`

## Features

- Upload an image and get AI-detected objects with bounding boxes and confidence scores
- Automatic plain-language description of what's in the image
- Audio narration of that description, for accessibility
- Simple, responsive web interface built with Gradio
- Runs locally or can be shared with a temporary public link

## Technologies Used

- **Language:** Python 3.9+
- **Object Detection:** `facebook/detr-resnet-50` (Hugging Face Transformers)
- **Text-to-Speech:** `kakao-enterprise/vits-ljs` (Hugging Face Transformers)
- **Web Interface:** Gradio
- **Core Libraries:** `torch`, `transformers`, `gradio`, `timm`, `inflect`, `phonemizer`, `Pillow`

## Installation and Setup

1. **Clone the repository**

   ```
   git clone https://github.com/<your-username>/Object_detection_using_HF.git
   cd Object_detection_using_HF
   ```

2. **Create a virtual environment (optional but recommended)**

   ```
   python -m venv venv
   source venv/bin/activate   # On Windows: venv\Scripts\activate
   ```

3. **Install the required packages**

   ```
   pip install -r requirements.txt
   ```

4. **Install eSpeak** (a system package used by `phonemizer` for phoneme-based text processing)

   ```
   sudo apt-get update && sudo apt-get install espeak
   ```

   On Mac: `brew install espeak`. On Windows: use WSL, or skip this step if you don't need phoneme-based extras.

Both models (`facebook/detr-resnet-50` and `kakao-enterprise/vits-ljs`) download automatically the first time the app runs.

## Usage

1. Run the application:

   ```
   python object_detection.py
   ```

2. Open a web browser and navigate to `http://127.0.0.1:7860`.
3. Upload an image through the input panel — try `images.jpg` or `Cats&Lions.JPG` from this repo.
4. View the labeled image, read the generated description, and press play to hear it narrated.

## Configuration

You can adjust the following in `object_detection.py`:

- `server_name` — the IP address the app runs on (default: `127.0.0.1`)
- `server_port` — the port number (default: `7860`)
- `debug` — debug mode for development (default: `True`)
- `share=True` in `demo.launch()` — creates a temporary public link for sharing

## Repository Structure

```
Object_detection_using_HF/
├── object_detection.py      # Runnable Gradio app
├── helper.py                 # Shared utility functions
├── requirements.txt           # Pinned dependencies
├── README.md                  # This file
├── Object_detection.ipynb    # Exploratory notebook walkthrough
├── images.jpg                  # Sample test image (object detection demo)
├── Cats&Lions.JPG              # Sample test image (class reference)
├── Object_detection.png       # Demo screenshot
└── pipeline.PNG                # Pipeline diagram
```

## Contributing

Contributions are welcome. Please follow these steps:

1. Fork the repository.
2. Create a new branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## License

This project is licensed under the MIT License — see the `LICENSE.md` file for details.

## Acknowledgments

- [Facebook AI](https://huggingface.co/facebook) for the DETR object-detection model
- [Kakao Enterprise](https://huggingface.co/kakao-enterprise) for the VITS text-to-speech model
- [Hugging Face](https://huggingface.co) for the Transformers library and model hub
- [Gradio](https://gradio.app) for the easy-to-use interface framework

## Disclaimer

This tool is designed to assist with generating descriptions and audio narration from images. Always review the generated content for accuracy and appropriateness before relying on it.
