# PDF OCR Pipeline to Markdown using Mistral AI

This workflow converts PDFs to Markdown using the Mistral AI OCR API. It extracts text and images, organizes each PDF in its own output folder, and keeps page-level provenance for Obsidian.

You can also find useful the [OCR Extractor Plugin for Obsidian](https://obsidian.md/plugins?id=ocr-extractor), made by jritzi ([GitHub](https://github.com/jritzi/ocr-extractor)). It uses the same Mistral OCR technology.

## Features

- **Batch processing:** Upload multiple PDFs and process them automatically.
- **Text extraction:** Converts scanned PDFs into structured Markdown while preserving document hierarchy.
- **Image extraction:** Saves images in `assets/` and links them in Markdown using Obsidian-compatible `![[assets/image-name]]` format.
- **Page provenance:** Each OCR page keeps `source_pdf`, `source_page`, `pdf_page_url`, and the page image list in frontmatter.
- **Automatic organization:** Each processed PDF gets its own output folder with Markdown, assets, raw PDF, and OCR JSON.
- **OCR response export:** Saves the raw OCR response as JSON.
- **Notebook mode:** Includes a Jupyter notebook for step-by-step OCR processing.

## Self-hosted Local Web App

![alt text](doc/usage.gif)

```sh
pip install -r requirements.txt
python app.py
```

Then open your browser at `http://localhost:5000/`.

### Customizing Page Separators

The app inserts `---` between PDF pages by default. Set the `PAGE_SEPARATOR` environment variable to change this text or leave it empty to merge pages without separators. The web interface also lets you toggle and edit the separator before processing.

## Jupyter Notebook

### Installation

Ensure you have Python 3.9+. Then install dependencies:

```sh
pip install mistralai jupyter python-dotenv
```

### Usage

#### 1. Set Up API Key

Before running the notebook, get your API key from [Mistral's API Key Console](https://console.mistral.ai/api-keys).

Copy `.env.copy` to `.env` and set your key:

```env
MISTRAL_API_KEY=your_api_key_here
```

Or set it manually:

```sh
export MISTRAL_API_KEY='your_api_key_here'  # Linux/macOS
set MISTRAL_API_KEY='your_api_key_here'     # Windows
```

#### 2. Open the Notebook

```sh
jupyter notebook pdf-markdown-ocr.ipynb
```

Or open [pdf-markdown-ocr.ipynb](pdf-markdown-ocr.ipynb) directly in your IDE.

#### 3. Place PDFs in `pdfs_to_process`

Before first use, create a `pdfs_to_process` folder in the project directory and drop your PDFs there.

#### 4. Run the Notebook

Run the notebook cell by cell and verify the output.

#### 5. Output Structure

Each processed PDF gets its own folder inside `ocr_output`, structured like this:

```text
ocr_output/
  MyDocument/
    MyDocument_output.md      # Extracted Markdown with page frontmatter
    ocr_response.json         # Raw OCR response
    raw/
      MyDocument.pdf          # Source PDF used by pdf_page_url
    assets/
      page_001_img_001.png
      page_004_img_001.png
```

Each OCR page is emitted with frontmatter that preserves the link between PDF page, extracted text, and extracted images:

```yaml
---
source_pdf: MyDocument.pdf
source_page: 4
pdf_page_url: raw/MyDocument.pdf#page=4
images:
  - assets/page_004_img_001.png
---
```

#### 6. Move Output to Obsidian Vault

Move the generated Markdown file into your Obsidian vault with the `assets/` and `raw/` folders so page links and image links stay valid.

## How It Works

1. PDFs are uploaded to Mistral AI for OCR processing.
2. The raw OCR response is saved as `ocr_response.json`.
3. The source PDF is copied to `raw/`.
4. Each page is written with frontmatter containing PDF provenance and page images.
5. Images are extracted, saved in `assets/`, and referenced in Markdown using `![[assets/image-name]]`.
