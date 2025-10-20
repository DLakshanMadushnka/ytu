# YouTube Slide Extractor

**Description**: Extracts unique presentation slides from YouTube lecture videos using CLIP for semantic detection, deduplication via embeddings, and PDF export with optional OCR.

## Quick Start
1. Clone: `git clone https://github.com/DLakshanMadushnka/ytu.git`
2. Install: `pip install -r requirements.txt`
3. Configure: Edit `config.yaml`.
4. Run: `python extract_slides.py download https://youtu.be/PyoJdMrUMqI && python extract_slides.py process temp_video.mp4`

## Features
- **Detection**: CLIP-based zero-shot classification (threshold: 0.7).
- **Deduplication**: Cosine similarity or DBSCAN clustering.
- **Output**: Timestamped PDF with confidence scores and OCR text.
- **CLI**: Batch support for multiple videos.

## Example
- Input: 1-hour lecture video.
- Output: 40-page PDF (~2-5 min processing on GPU).

## License
MIT
