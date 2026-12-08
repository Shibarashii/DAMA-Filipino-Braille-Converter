<a id="readme-top"></a>

![Contributors][contributors-shield]
![Forks][forks-shield]
![Stars][stars-shield]
![Issues][issues-shield]
![License][license-shield]

<div align="center">
    <img src="img/dama-logo.png" alt="Logo" width=150px>
    <h3 align="center"> DAMA - Braille Image-to-Text Converter  </h3>
    <p align="center">
        Turns photos of Filipino/English Grade 1 Braille into plain text!
    </p>
</div>

<details>
    <summary> Table of Contents</summary>
        <ol>
            <li> <a href="#about-dama"> About DAMA </a> </li>
            <li> <a href="#results"> Results </a> </li>
            <li> <a href="#getting-started"> Getting Started </a> 
                <ul> 
                    <li> <a href="#installation-and-setup"> Installation and Setup </a> 
                </ul>
            </li>
            <li> <a href="#usage"> Usage </a> </li>
            <li> <a href="#screenshots"> Screenshots </a> </li>
            <li> <a href="#results"> Results </a> </li>
            <li> <a href="#license"> License </a> </li>
            <li> <a href="#developers"> Developers </a> </li>
        </ol>
</details>

## About DAMA

<div align="center">
    <img src="img/dama-banner.png" alt="Dama banner"/>
</div>

An Optical Character Recognition (OCR) project that detects Filipino/English Grade 1 Braille characters using YOLO and converts them into text with the help of LLMs.

## Results

DAMA's detector is a **YOLOv11s** model, fine-tuned from pretrained weights to find each Braille cell in a photo. The model was trained in a separate repository, **[filipino-braille-detection](https://github.com/Shibarashii/filipino-braille-detection)**, which holds the training and evaluation code. The trained weights are on Hugging Face: **[shibarashii/filipino-braille-detection](https://huggingface.co/shibarashii/filipino-braille-detection)**. This app downloads them in step 2 of [Usage](#usage) (`python -m scripts.download_model`).

### Detection metrics

Scored on the validation split (1,200 images):

| Metric | Score |
|---|---:|
| Precision | **98.45%** |
| Recall | **98.01%** |
| mAP@50 | **99.29%** |
| mAP@75 | 98.79% |
| mAP@50-95 | **87.17%** |

- **All 67 classes** score at least 81% mAP@50-95, and 53 of them score 85% or higher.
- **Hardest:** the digits `0`, `9`, `8` and `2`. In Grade 1 Braille, the digits reuse the cells of the letters a to j after a number sign.
- **Easiest:** `ENYE` (Ñ).

<table>
  <tr>
    <td><img src="https://huggingface.co/shibarashii/filipino-braille-detection/resolve/main/braille_detection_yolov11s/val/BoxPR_curve.png" alt="Precision-recall curve across all 67 classes"></td>
    <td><img src="https://huggingface.co/shibarashii/filipino-braille-detection/resolve/main/braille_detection_yolov11s/val/BoxF1_curve.png" alt="F1 score against confidence threshold"></td>
  </tr>
</table>

### Dataset and training

- **Dataset:** [Grade 1 Braille on Roboflow](https://universe.roboflow.com/thesis-vglk4/grade1-0t4ax/dataset/3) (version 3, CC BY 4.0), with 10,807 images: 8,544 train, 1,200 validation and 1,063 test.
- **Classes (67):**
  - the digits 0 to 9;
  - the letters A to Z and a to z;
  - Ñ and ñ;
  - the capital and number indicators;
  - dot 4.
- **Training:**
  - image size 640, batch size 16, initial learning rate 0.005;
  - up to 150 epochs with early stopping, which stopped after 132;
  - horizontal flip is off, since a mirrored Braille cell is a different character.

### From detections to text

Detected cells are grouped into lines and words, then converted to text. The text is then corrected:
1. Filipino and English spell checking.
2. **Llama 3.3 70B through the Groq API**, which fixes words the detector got wrong. A local model through Ollama can be used instead.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

This is an example of how you may give instructions on setting up your project locally. To get a local copy up and running follow these simple example steps.

### Prerequisities

- Python 3.11 or higher
- [Groq API Key](https://console.groq.com/keys)

### Installation and Setup

1. Clone the repository

   ```bash
   git clone https://github.com/khat001/DAMA-Filipino-Braille-Converter
   cd DAMA-Filipino-Braille-Converter
   ```

2. Setup python virtual environment

   ```bash
   python -m venv .venv
   ```

3. Activate virtual environment

   ```bash
   source .venv/bin/activate  # Linux
   .venv/Scripts/activate # Windows
   ```

4. Install requirements

   ```bash
   pip install -r requirement.txt
   ```

5. Create a .env file and insert your GROQ API
   ```
   GROQ_API = "gsk_1234567"
   ```

## Usage

This section shows how to use the actual app.

1. Go to `braille_app`

   ```bash
   cd braille_app
   ```

2. Download the required models

   ```bash
   python -m scripts.download_model
   ```

3. Run the app and click the `http` server
   ```bash
   flask run
   ```

**It should now take you to the home page.**

![Home Page][screenshot-index]

<p align="center"> Screenshot of Home Page</p>

## Screenshots

<h3 align="center"> Sample Detection and Conversion </h3>

![Screenshot of Detection][screenshot-sample-detection]

<h3 align="center"> History Records </h3>

![Screenshot of History Records][screenshot-history]

## Results

DAMA's detector is a **YOLOv11s** model, fine-tuned from pretrained weights to find each Braille cell in a photo. The model was trained in a separate repository, **[filipino-braille-detection](https://github.com/Shibarashii/filipino-braille-detection)**, which holds the training and evaluation code. The trained weights are on Hugging Face: **[shibarashii/filipino-braille-detection](https://huggingface.co/shibarashii/filipino-braille-detection)**. This app downloads them in step 2 of [Usage](#usage) (`python -m scripts.download_model`).

### Detection metrics

Scored on the validation split (1,200 images):

| Metric | Score |
|---|---:|
| Precision | **98.45%** |
| Recall | **98.01%** |
| mAP@50 | **99.29%** |
| mAP@75 | 98.79% |
| mAP@50-95 | **87.17%** |

- **All 67 classes** score at least 81% mAP@50-95, and 53 of them score 85% or higher.
- **Hardest:** the digits `0`, `9`, `8` and `2`. In Grade 1 Braille, the digits reuse the cells of the letters a to j after a number sign.
- **Easiest:** `ENYE` (Ñ).

<table>
  <tr>
    <td><img src="https://huggingface.co/shibarashii/filipino-braille-detection/resolve/main/braille_detection_yolov11s/val/BoxPR_curve.png" alt="Precision-recall curve across all 67 classes"></td>
    <td><img src="https://huggingface.co/shibarashii/filipino-braille-detection/resolve/main/braille_detection_yolov11s/val/BoxF1_curve.png" alt="F1 score against confidence threshold"></td>
  </tr>
</table>

### Dataset and training

- **Dataset:** [Grade 1 Braille on Roboflow](https://universe.roboflow.com/thesis-vglk4/grade1-0t4ax/dataset/3) (version 3, CC BY 4.0), with 10,807 images: 8,544 train, 1,200 validation and 1,063 test.
- **Classes (67):**
  - the digits 0 to 9;
  - the letters A to Z and a to z;
  - Ñ and ñ;
  - the capital and number indicators;
  - dot 4.
- **Training:**
  - image size 640, batch size 16, initial learning rate 0.005;
  - up to 150 epochs with early stopping, which stopped after 132;
  - horizontal flip is off, since a mirrored Braille cell is a different character.

### From detections to text

Detected cells are grouped into lines and words, then converted to text. The text is then corrected:
1. Filipino and English spell checking.
2. **Llama 3.3 70B through the Groq API**, which fixes words the detector got wrong. A local model through Ollama can be used instead.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under MIT License. See `LICENSE` for more information.

## Developers

<a href="https://github.com/khat001/DAMA-Filipino-Braille-Converter/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=khat001/DAMA-Filipino-Braille-Converter" alt="contrib.rocks image" />
</a>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[screenshot-index]: img/screenshot-index.png
[screenshot-sample-detection]: img/screenshot-sample-detection.png
[screenshot-history]: img/screenshot-history.png
[contributors-shield]: https://img.shields.io/github/contributors/khat001/DAMA-Filipino-Braille-Converter?style=for-the-badge&color
[forks-shield]: https://img.shields.io/github/forks/khat001/DAMA-Filipino-Braille-Converter?style=for-the-badge
[stars-shield]: https://img.shields.io/github/stars/khat001/DAMA-Filipino-Braille-Converter?style=for-the-badge
[issues-shield]: https://img.shields.io/github/issues/khat001/DAMA-Filipino-Braille-Converter?style=for-the-badge
[license-shield]: https://img.shields.io/github/license/khat001/DAMA-Filipino-Braille-Converter?style=for-the-badge
