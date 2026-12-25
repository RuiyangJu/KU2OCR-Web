# KU²OCR-Web
Web interface for [**KU²OCR**](https://github.com/RuiyangJu/KU2OCR) (*Efficient OCR for Japanese Historical Books*).
<p align="left">
  <img src="images/web.png" width="640" alt="KU²OCR-Web">
</p>

## Environment Setup
Create and activate the Conda environment, then install the required dependencies:

```bash
conda create -n KU2OCR-Web python=3.10
conda activate KU2OCR-Web
pip install -r requirements.txt
```

## Model Weights
Download the pretrained models from the [**Releases**](https://github.com/RuiyangJu/KU2OCR-Web/releases/tag/models) page and extract them into the `KU2-OCR-Web` directory.

## Usage
Navigate to the project directory and start the web application:

```bash
cd KU2-OCR-Web
./start.sh
```

## Citation
If you find our paper useful in your research, please consider citing:
```
  @article{ju2026ku2ocr,
    title={{KU$^{2}$OCR}: Efficient OCR for Japanese Historical Books},
    author={Ju, Rui-Yang and Kameko, Hirotaka and Hashimoto, Kazuma and Yamashita, Kohei and Mori, Shinsuke},
    journal={arXiv preprint arXiv:2612.39435},
    year={2026}
  }
```
